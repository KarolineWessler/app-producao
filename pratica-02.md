# Prática — Etapa 2

## Atividade 1: Hardening de Permissões e Análise Crítica

**1) O que significa a máscara octal 600 em termos de permissões de leitura, escrita e execução para o dono, grupo e outros?**

Significa que só o dono do arquivo pode ler e escrever. Já grupo e demais usuários do sistema não têm nenhum acesso

**2) Por que o arquivo backend/.env exige estritamente essa restrição (600) em um servidor real?**

Porque o .env guarda os segredos da aplicação, como senha do banco, chave de API, tokens JWT, credenciais... então o 600 aplica o privilégio de leitura e escrita apenas ao usuário dono

**3) Por que conceder permissão chmod 777 em diretórios de aplicação web é considerado uma falha crítica de segurança pela comunidade de infraestrutura?**

Porque ele concede permissões de leitura, escrita e execução a quaisquer grupos e usuários. Então, em um diretório servido pelo servidor web, isso permite que qualquer usuário ou processo local crie, altere e apague arquivos. Também permite sobrescrever arquivos legítimos, plantar .htaccess malicioso e manter persistência.

## Atividade 2: Edição de Configurações no Terminal 

Abri o arquivo com o comando nano backend/.env.
Naveguei com as setas do teclado até a linha PORT= e alterei o valor para PORT=8080.
Desci até o final do arquivo, dei um Enter para criar uma nova linha e digitei MAX_REQUEST_LIMIT=100.
Salvei com Ctrl + O e confirmei o nome do arquivo com Enter.
Saí do editor com Ctrl + X.
Validei o resultado com cat backend/.env, confirmando que as duas diretivas estavam gravadas corretamente.

## Atividade 3: Mineração Forense de Logs

**1) Identificação de Ataque de Força Bruta: Qual endereço IP realizou o maior número de tentativas de login com erro (código HTTP 401) no endpoint /api/v1/login, e quantas tentativas foram registradas?**

Comando utilizado:

```bash
grep "/api/v1/login" logs/access.log | awk '$8 == 401 {print $1}' | sort | uniq -c | sort -rn | head -n 1
```
e o resultado foi: 10 192.168.1.15
 
Ou seja, o IP 192.168.1.15 realizou 10 tentativas de login com erro (HTTP 401) no endpoint /api/v1/login.

Função de cada bloco:

- grep "/api/v1/login": filtra apenas as linhas do endpoint de login.
- awk '$8 == 401 {print $1}': mantém somente requisições com status 401 e imprime o IP.
- sort: ordena os IPs, pré-requisito para o uniq agrupar corretamente.
- uniq -c: conta quantas vezes cada IP aparece consecutivamente.
- sort -rn: reordena pela contagem em ordem decrescente e numérica.
- head -n 1: exibe apenas o IP com maior número de tentativas.

**2) Identificação de Falhas Críticas: Quantas requisições no total receberam código HTTP 500 (Internal Server Error) no arquivo de log?**

comando utilizado:

```bash
awk '$8 == 500 {count++} END {print count+0}' logs/access.log
```

e o resultado obtido foi: 4

Ou seja, o arquivo registra 4 requisições que resultaram em HTTP 500 (Internal Server Error).

Função de cada bloco:

- awk '$8 == 500 {count++}': percorre o arquivo e incrementa o contador apenas quando o status ($8) é 500.
- END {print count+0}: ao final imprime o total (o +0 garante 0 caso nenhuma linha corresponda).

**3) Geração de Relatório: Exporte a lista consolidada e ordenada de IPs suspeitos que geraram erros (4xx ou 5xx) para o arquivo logs/relatorio-incidentes.txt.**

Comando utilizado:

```bash
awk '$8 ~ /^[45][0-9][0-9]$/ {print $1}' logs/access.log | sort -u > logs/relatorio-incidentes.txt
```

que gerou os seguintes ips:
10.0.0.45
10.0.0.99
172.16.0.8
192.168.1.15

Função de cada bloco:

- awk '$8 ~ /^[45][0-9][0-9]$/ {print $1}': seleciona linhas cujo status ($8) casa com a expressão regular ^[45][0-9][0-9]$ (qualquer código de 400 a 599) e imprime o IP ($1).
- sort -u: ordena e remove IPs duplicados.
- > logs/relatorio-incidentes.txt: redireciona a saída para o arquivo de relatório

## Atividade 4: Edição em Lote com `sed` 

**1) Como você utilizaria o comando sed com a flag -i para alterar diretamente a linha PORT=8080 para PORT=3000 no arquivo backend/.env sem precisar abrir um editor interativo?**

Comando utilizando o sed -i:

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

Função de cada parte:
-i: edição in-place: o arquivo original é sobrescrito, sem saída para a tela.
s/antigo/novo/ → substituição do padrão.
^PORT=8080$ → as âncoras ^ (início) e $ (fim) garantem que somente a linha exata PORT=8080 seja substituída, evitando casar PORT=80800 ou linhas comentadas.

**2) Por que o uso de sed em pipelines de automação (CI/CD) é preferível à edição manual em editores visuais?**

porque o sed (Stream Editor) não utiliza edição manual, justamente não precisa de interação humana abrindo um arquivo para alterar algo. No caso de containers e runners de CI/CD não possuem editor visual. Isso se torna mais rápido, é idempotente, processa linha a linha então ocorre em milissegundos, aplica a mesma regra de alteração em todas as execuções e fica salvo no histórico o comando.


## Atividade 5: Experimentação com Inteligência Artificial

**"No Linux Ubuntu, por que a permissão chmod 777 em diretórios de upload de um servidor web representa uma vulnerabilidade crítica de execução remota de código? Qual é a configuração correta de usuário, grupo e permissões octais para mitigar esse risco em aplicações web?"**

Chmod 777 em upload é crítico porque permite que qualquer usuário/processo grave e execute arquivos no diretório. Um atacante pode enviar um web shell e executá-lo via URL, obtendo RCE com os privilégios do servidor web (www-data).

Configuração correta no Ubuntu:
- Dono/grupo: www-data:www-data
- Diretório de upload: 750 (rwxr-x---)
- Arquivos enviados: 640 (rw-r-----)
- Defesa extra: desabilitar execução de scripts no diretório de upload no Apache/Nginx.

Nunca se deve usar 777 em uploads. É preferivel www-data:www-data, diretório 750, arquivos 640 e bloqueie execução de scripts nessa pasta. Isso mantém o upload gravável pelo servidor sem transformá-lo em vetor de execução remota de código.
