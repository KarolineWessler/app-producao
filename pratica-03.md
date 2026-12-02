# Prática - Etapa 3

## Atividade 1: Execução em Background e Encerramento Gracioso 

**1) O que os operadores & e > logs/api.log 2>&1 realizaram na linha de execução da aplicação?**

O & colocou o servidor Python em execução em background. Isso significa que o processo continua rodando, mas o terminal não fica bloqueado esperando ele terminar

O trecho > logs/api.log 2>&1 fez dois redirecionamentos:

- > logs/api.log: enviou a saída padrão do servidor para o arquivo logs/api.log, sobrescrevendo o conteúdo anterior.

- 2>&1: enviou a saída de erro para o mesmo destino da saída padrão, ou seja, também para logs/api.log.

Com isso, tanto mensagens normais quanto mensagens de erro do servidor ficam registradas no mesmo arquivo de log.

**2) O que a variável especial $! capturou para ser salva dentro de pids/api.pid?**

A variável especial $! capturou o PID do último processo que o shell iniciou em background, 4088 
No caso, ela guardou o PID do processo python3 -m http.server 8080. Depois, echo $! > pids/api.pid salvou esse PID no arquivo pids/api.pid

**3)Qual é a diferença técnica essencial entre o sinal SIGTERM (kill -15) e o sinal SIGKILL (kill -9)? Por que na administração de servidores web é uma péssima prática iniciar o encerramento de serviços diretamente com kill -9?**

SIGTERM (kill -15) é um pedido de encerramento educado. O processo pode capturar esse sinal e executar uma rotina de encerramento gracioso, parar de aceitar novas conexões, finalizar requisições em andamento, fechar conexões com banco de dados, gravar buffers em disco, remover arquivos temporários etc. Se o processo não tratar o sinal, o comportamento padrão é terminar.
já o SIGKILL (kill -9) é um encerramento forçado pelo kernel. O processo não pode capturar, bloquear ou ignorar esse sinal. Ele é morto imediatamente, sem chance de executar qualquer limpeza.

kill -9 é péssima prática em servidores web porque o processo é interrompido de forma abrupta. Isso pode causar perda de dados, corrupção de arquivos, transações incompletas no banco, conexões órfãs que só serão limpas por timeout e erros para os clientes. Além disso, o encerramento abrupto dificulta o diagnóstico, porque não há registro adequado do que aconteceu.


## Atividade 2: Desafio Prático — Diagnóstico de Hardware e Portas de Rede


1. Auditoria de Memória RAM — free -h e free -m

A VM possui 3,3 GiB de RAM total (3379 MB) e 3,8 GiB de swap.
- usada: 1,3 GiB (1312 MB) memória em uso por processos ativos;
- livre: 665 MiB RAM ociosa;
- compart.: 49 MiB  memória compartilhada (métrica legada, geralmente ignorada);
- buff/cache: 1,6 GiB (1673 MB) cache de páginas e buffers do kernel, recuperável sob demanda;
- disponível: 2,0 GiB (2067 MB) estimativa de RAM utilizável por novos processos sem recorrer a swap;
- swap usada: 0 B nenhum sinal de pressão de memória.

Interpretação: o valor de livre (665 MiB) pode parecer baixo, mas isso é normal no Linux pois o sistema aproveita a RAM ociosa para cache de disco, e essa memória é liberada automaticamente quando necessário. A métrica que realmente importa para avaliar “folga” é disponível , que está em 2,0 GiB, cenário saudável para produção.

2. Auditoria de Armazenamento — df -h 

df -h / mostrou a partição raiz /dev/sda2 com 36 GB totais, 11 GB usados, 24 GB disponíveis e 31% de uso. Há folga confortável.

3. Auditoria de Portas Ocupadas

A API foi reiniciada em background com python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &, gerando o PID 4788, salvo em pids/api.pid via echo $! > pids/api.pid.

sudo ss -tlnp | grep :8080 retornou:
LISTEN 0 5 0.0.0.0:8080 0.0.0.0:* users:(("python3",pid=4788,fd=3))
confirmando que o processo python3, PID 4788, está em estado LISTEN na porta 8080.

sudo lsof -i :8080 corroborou:
python3 4788 karoline-wessler 3u IPv4 35286 0t0 TCP *:http-alt (LISTEN)
— mesmo PID, mesmo processo, mesma porta (8080 = http-alt).

O encerramento foi feito com kill -15 $(cat pids/api.pid); o shell registrou [1]+ Terminado, confirmando encerramento gracioso. Após sleep 1, o comando sudo ss -tlnp | grep :8080 não retornou nada, comprovando que a porta foi liberada.

## Atividade 3: Métricas de Memória no Top/Htop

**1)Qual é a diferença conceitual entre as colunas VIRT (Virtual Image), RES (Resident Size) e SHR (Shared Memory)?**

VIRT (Virtual Image / Virtual Memory Size): é o espaço total de endereçamento virtual que o processo pode acessar. Inclui memória física residente (RES), páginas alocadas mas ainda não “tocadas”, bibliotecas compartilhadas mapeadas, arquivos mapeados em memória (mmap), memória compartilhada (SHR) e páginas que podem estar no swap. Por isso, o VIRT costuma ser muito maior que o consumo real de RAM e não deve ser usado para avaliar se um processo está “pesado”.

RES (Resident Size / RSS): é a quantidade de memória física (RAM) que o processo está efetivamente ocupando naquele instante. Inclui as páginas residentes do processo e a parcela residente da memória compartilhada (SHR). Não inclui páginas que foram para o swap nem páginas virtuais ainda não acessadas. É a métrica que corresponde à coluna %MEM do top/htop.

SHR (Shared Memory): indica quanto do VIRT corresponde a memória que pode ser compartilhada com outros processos — tipicamente bibliotecas compartilhadas e segmentos de memória compartilhada (IPC, tmpfs). O SHR não significa que toda essa memória está fisicamente na RAM; apenas as partes efetivamente usadas entram no RES. Para estimar a memória privada de um processo, usa-se aproximadamente RES − SHR.

**2)Ao monitorar um processo web em execução (Node.js ou Python), qual dessas três métricas reflete com maior precisão a quantidade real de memória física que o processo está ocupando na máquina?**

RES. É a única das três que mede páginas fisicamente residentes em RAM. O VIRT é enganoso para processos web modernos, pois Node.js e Python (especialmente com bibliotecas nativas) alocam grandes espaços virtuais que nunca são totalmente “tocados”. O SHR é apenas uma subdivisão do VIRT (e parcialmente do RES), não uma medida de consumo total. Portanto, para avaliar o consumo real de RAM de um processo web, a coluna a observar é RES

## Atividade 4: Experimentação com Inteligência Artificial

O kill -9 envia SIGKILL, que o processo não pode capturar. O kernel remove o processo na hora, sem executar limpeza. Com isso, sockets TCP podem ser fechados pelo kernel e conexões já estabelecidas podem permanecer em TIME_WAIT.
Conexões de banco ficam órfãs porque o servidor de banco não percebe imediatamente que o cliente morreu. Até detectar via RST, TCP keepalive, tcp_user_timeout ou timeout de idle, ele pode manter sessão, locks, transações e cursores alocados.

Para graceful shutdown com SIGTERM, a aplicação deve parar de aceitar novas conexões, deixar requisições em andamento terminarem, fechar pools/conexões de banco e outros recursos, ser idempotente contra sinais repetidos e ter um timeout de segurança para forçar a saída.
Em Node.js: tratar SIGTERM, chamar server.close(), depois pool.end(), usar flag de controle e setTimeout(...).unref() para forçar saída se travar. Em Python: o handler de sinal deve apenas marcar um evento/flag; a limpeza pesada ocorre no fluxo principal ou no lifespan, com server.close(), wait_closed() e fechamento explícito de banco/Redis. O SIGTERM é o sinal adequado para Docker/Kubernetes; SIGKILL deve ser último recurso.

