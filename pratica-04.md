# Prática - Etapa 

## Atividade 1: Execução e Diagnóstico HTTP com Shell Scripting

**1) O significado das principais informações retornadas pelo cabeçalho HTTP do curl -I (código de status HTTP, tipo de conteúdo MIME e servidor)**

O curl -I envia uma requisição do tipo HEAD, que pede ao servidor apenas os cabeçalhos da resposta, sem o corpo do recurso. É útil justamente para diagnosticar se um endpoint está no ar, sem gastar banda baixando conteúdo.

As três informações centrais retornadas são:

Código de status HTTP (HTTP/1.0 200 OK): é o
veredito numérico do servidor sobre o pedido. A classe do código indica a natureza do resultado: 2xx = sucesso (200 significa que o recurso existe e
foi encontrado), 3xx = redirecionamento, 4xx = erro do cliente (404 = recurso inexistente, 403 = acesso negado), 5xx = erro do servidor. Na prática, esse código é o que permite automatizar health checks, basta olhar o número para saber se o serviço respondeu corretamente.

Tipo de conteúdo MIME (Content-type: text/javascript): informa ao cliente como interpretar o corpo da resposta.
Sem esse cabeçalho, o navegador teria que "adivinhar" o formato, e essa adivinhação é uma fonte clássica de vulnerabilidades (MIME sniffing), por isso ele é importante também do ponto de vista de segurança.

Servidor (Server: SimpleHTTP/0.6 Python/3.14.4): identifica o software e a versão que atendeu a requisição. 

**2)Para que serve o arquivo ~/.bashrc e por que é necessário executar o comando source ~/.bashrc para que os novos aliases tenham efeito imediato na sessão atual**

O ~/.bashrc é o arquivo de configuração lido pelo Bash toda vez que uma sessão interativa não-login é aberta (o caso de abrir um terminal comum).
Nele ficam aliases, variáveis de ambiente, funções e customizações do usuário. A leitura acontece uma única vez, na inicialização do shell.

Como o arquivo só é interpretado no arranque, editá-lo com o shell járodando não tem efeito imediato — a sessão atual não relê o arquivo sozinha. O source ~/.bashrc (equivalente a . ~/.bashrc) força o Bash a reler e executar o arquivo no processo de shell atual, fazendo com que o export APP_API_URL e o alias check-api passem a valer na hora, sem precisar fechar e reabrir o terminal. Sem o source, o check-api daria command not found e a variável apareceria vazia.

## Atividade 2: Desafio Prático — Governança Criptográfica SSH

1. Geração de Chaves Ed25519

```bash
ssh-keygen -t ed25519 -C "deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""
```

2. Hardening de permissões

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app
chmod 644 ~/.ssh/id_ed25519_app.pub
chmod 600 ~/.ssh/authorized_keys
```

3. Autorização de acesso

```bash
cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
```

4. Auditoria

```bash
ls -la ~/.ssh
cat ~/.ssh/authorized_keys
```

**Fundamentação teórica das permissões octais**

Como já sabemos, o modelo de permissões Unix é composto por três trios (dono / grupo / outros), cada um somando r=4, w=2, x=1. A escolha defensiva é negar por padrão (princípio do menor privilégio) e liberar só o estritamente necessário.

A pasta ~/.ssh recebeu permissão 700 (dono rwx, grupo ---, outros ---). O dono precisa de rwx para alcançar os arquivos dentro dela. Já o grupo e os outros ficam sem nada porque o serviço sshd, que precisa ler as chaves, roda como root e portanto não depende dessas permissões — ninguém além do dono tem motivo para entrar ali.

A chave privada id_ed25519_app recebeu 600 (dono rw-, grupo ---, outros ---). O dono precisa de rw — ler para usá-la e escrever para uma futura rotação, mas nada mais. E o OpenSSH é intransigente, então se grupo ou outros tiverem qualquer acesso, o cliente se recusa a usar a chave com o erro "Permissions are too open".

A chave pública id_ed25519_app.pub recebeu 644 (dono rw-, grupo r--, outros r--). A chave pública, por definição, não é segredo — ela existe para ser distribuída: vai para o authorized_keys de servidores, para o GitHub, para o cadastro no CI/CD.Todos podem ler (o que é o propósito dela), só o dono pode escrever (evitar que terceiros substituam a chave pública por outra e sequestrem a identidade).

O arquivo authorized_keys recebeu 600 (dono rw-, grupo ---, outros ---). Este arquivo contém a lista de chaves públicas autorizadas a entrar na máquina. Se grupo ou outros puderem gravar nele, um atacante simplesmente adiciona a própria chave pública à lista e ganha acesso persistente, sem precisar de senha nenhuma. Por isso só o dono lê e escreve. O sshd, com a diretiva StrictModes yes (que é o padrão), rejeita o arquivo se ele estiver gravável por grupo ou outros, então 600 também é o valor que mantém o serviço funcional e seguro ao mesmo tempo.


## Atividade 3: [Pesquisa Autônoma] Hardening do Daemon OpenSSH

##1)Quais são e o que fazem as 3 diretivas de segurança fundamentais recomendadas para proteger servidores expostos à internet (PasswordAuthentication no, PermitRootLogin no e PubkeyAuthentication yes)?**

- PasswordAuthentication no:

Desabilita completamente a autenticação por senha, forçando o uso de chaves públicas (ou outro método forte). Com isso, mesmo que um atacante descubra ou adivinhe a senha de um usuário, ela não serve para nada, o servidor simplesmente não aceita esse método. É a diretiva que elimina a classe inteira de ataques de força bruta e dicionário contra senhas, porque retira do servidor a superfície onde esses ataques atuam.

- PermitRootLogin no:

Proíbe que o usuário root faça login remoto via SSH. O root é o alvo número um de qualquer atacante, porque existe em toda máquina Linux e tem poder total. Bloquear o login direto de roo obriga o atacante a descobrir primeiro um usuário comum válido e depois escalar privilégio localmente, duas barreiras em vez de uma. A boa prática é entrar com um usuário comum e escalar com `sudo` (ou `su -`) quando necessário, o que ainda deixa rastro auditável de quem fez o quê.

- PubkeyAuthentication yes:

Habilita a autenticação por par de chaves (privada no cliente, pública no `authorized_keys` do servidor). É o método que substitui a senha de forma segura: a chave privada nunca trafega pela rede, e o servidor só verifica uma assinatura criptográfica. Chaves Ed25519 têm ~256 bits de segurança efetiva, o que torna inviável o ataque por força bruta, muito diferente de uma senha humana de 8 caracteres.

**2)Por que manter a autenticação tradicional por login e senha aberta na porta 22 torna o servidor vulnerável a ataques automatizados de força bruta e dicionário?**

Pois a porta 22 é varrida de forma contínua e automatizada por bots espalhados pela internet, e um servidor recém exposto começa a receber tentativas de login em questão de minutos. Não se trata de um ataque direcionado a uma vítima específica, mas de um esforço massivo contra todo endereço IP público que tenha o serviço SSH acessível. Ferramentas como Hydra, Medusa e Ncrack testam listas de senhas comuns como "123456", "admin", "senha", "qwerty", nomes próprios e datas em altíssima velocidade, e contra uma senha humana típica a taxa de sucesso é alta justamente porque as pessoas escolhem senhas previsíveis. O SSH, por padrão, não possui um mecanismo robusto de limitação de tentativas ou bloqueio após N falhas, o custo de tentar é baixo. 

## Atividade 4: Experimentação com Inteligência Artificial

O cliente OpenSSH verifica as permissões da chave privada antes de usá-la e aborta com `Permissions are too open` quando o arquivo está legível ou gravável por grupo ou por outros. A fundamentação é que a chave privada é um segredo absoluto, e se o arquivo já esteve acessível a terceiros, ainda que por um instante, o cliente não tem como saber quem o leu ou copiou, e presume comprometimento. Em vez de arriscar autenticar com uma chave possivelmente vazada, o OpenSSH falha de forma segura (*fail-closed*) e obriga o usuário a corrigir a permissão com `chmod 600`, forçando uma ação consciente. 

Essa regra é uma aplicação direta do princípio do menor privilégio, que determina que cada sujeito deve ter o mínimo de acesso necessário para cumprir sua função. Aplicado ao arquivo da chave privada, o princípio se traduz em: apenas o dono precisa ler e escrever, grupo e outros não têm função legítima sobre ela, portanto não devem ter acesso algum.
