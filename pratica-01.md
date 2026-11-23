# Prática 01 - Etapa 1

## Atividade 1: Navegação, Inspeção e Deploy Atômico

**1) Qual é a diferença entre a saída de um comando ls comum e o comando ls -la? Que tipo de arquivos a flag -a tornou visíveis?**

O comando ls mostra o conteúdo do diretorio pra uma visualização mais rápida, colocando tudo numa linha simples. Já o `ls -la` junta o `-l` que vai mostrar os arquivos em uma lista vertical com detalhes como permissões, dono e tamanho junto de `-a` que significa all, e mostra todos os arquivos  incluindo arquivos ocultos do sistema que não são mostrados por padrão.

**2)  que o comando ln -s realizou? Por que a criação de links simbólicos para apontar para a versão ativa de uma aplicação (current-api) é uma prática padrão na indústria para atualizações e deploys atômicos (zero downtime)?**

O comando `ln -s backend/api current-api` criou um link simbólico, basicamente um atalho. Então, todo o acesso o que chegar a pasta `current-api` será redirecionado a pasta `backend/api`.
Essa prática é o padrão na indústria para garantir "Zero Downtime (deploy atômico)", porque neste caso, não é necessário recriar e sobrescrever os arquivos da pasta que está no ar. O dev cria uma pasta nova, consegue testar tudo nela, e quando está pronto, somente atualiza o link simbólico para apontar para a nova pasta. Isso é instantâneo e não interrompe o acesso dos usuários. Se algo der errado, é só ar um rollback, apontar o link de volta para a versão antiga.

## Atividade 2: Limpeza de Resíduos e Governança

**1) Remoção de arquivos .tmp:**
Usei o comando `find` para buscar e visualizar os arquivos em toda a árvore de diretórios. O primeiro comando serviu para listar com segurança o que seria apagado. O segundo comando usou a flag `-delete` para remover.
Comandos:
- `find . -name "*.tmp"` (listar)
- `find . -name "*.tmp" -delete` (remover)

**2) Cópia do arquivo de ambiente:**
Usei o comando `cp` para copiar o conteúdo do template para o arquivo de configuração real, que fica oculto na pasta backend.
Comando: `cp config/env.template backend/.env`

**3) Configuração do .gitignore:**
Criei o arquivo `.gitignore` na raiz do projeto e usei o `echo` com o operador `>>` para adicionar as regras que impedem o versionamento de lixo temporário, logs e dados sensíveis.
Comandos:
- `echo "*.tmp" >> .gitignore`
- `echo "logs/*.log" >> .gitignore`
- `echo "backend/.env" >> .gitignore`

## Atividade 3: Filtros de Tempo e Tamanho no Find

**1) Comando para listar arquivos modificados nos últimos 7 dias em logs/:**
`find logs/ -type f -mtime -7`

**2) Diferença entre -mtime -7 e -mtime +7:**
No comando `find`, o sinal de menos significa "menos de" e o sinal de mais significa "mais de". Ou seja, `-mtime -7` busca arquivos modificados há menos de 7 dias e o `-mtime +7` busca arquivos modificados há mais de 7 dias.

**3) Como filtrar arquivos com mais de 10 megabytes:**
É preciso apenas adicionar a flag `-size` com o valor `+10M`, nesse caso o sinal de mais também indica "maior que" e o M indica megabytes. O comando ficaria: `find logs/ -type f -size +10M`.

## Atividade 4: Experimentação com Inteligência Artificial

**Conceito:**
O comando `stat` mostra os metadados (permissões, tamanho, datas de acesso), lendo o inode do sistema de arquivos. O comando `file` analisa o conteúdo lendo os primeiros bytes do arquivo (magic numbers/assinaturas binárias). É por isso que o `file` consegue identificar se é uma imagem JPEG ou script, independente da extensão.

**Teste Prático:**
Rodei `file backend/api/server.js` e o sistema identificou como "JavaScript source, ASCII text". 
Rodei `stat backend/api/server.js` e ele mostrou os dados de tamanho, permissões de acesso e os horários de modificação.
