# Node.js Event Loop

## Conceitos-chave
- Node.js executa JavaScript em thread unica para codigo de aplicacao.
- Operacoes de I/O sao delegadas ao sistema e retornam via callbacks/promises.
- Event Loop coordena filas e fases de execucao.
- Call Stack controla a ordem de execucao das funcoes sincronas.
- Microtasks tem prioridade maior do que macrotasks no fluxo assincrono.

## Intuicao simples
Node escala bem quando passa mais tempo esperando I/O (rede, disco, banco) do que calculando CPU pesado.
Se voce bloqueia o loop, todas as requisicoes atrasam.

## Call Stack
Call Stack e a pilha de chamadas usada pelo JavaScript para controlar a execucao de funcoes sincronas.

Regra pratica:
- quando uma funcao e chamada, ela entra no topo da pilha
- quando termina, sai da pilha
- a pilha segue LIFO: a ultima chamada e a primeira a sair

Isso explica por que uma funcao interna precisa terminar antes de a funcao anterior continuar.

## Relacao entre Call Stack e Event Loop
O Event Loop observa constantemente se a Call Stack esta livre para receber novas tarefas assincronas.

Fluxo simplificado:
1. codigo sincrono entra e sai da Call Stack
2. operacoes assincronas seguem para mecanismos externos e filas
3. quando a pilha fica livre, o Event Loop injeta callbacks prontos para execucao

Sem essa relacao, nao existiria coordenacao entre execucao sincrona e retorno de operacoes assincronas.

## Fases importantes
- Timers
- Pending callbacks
- Poll
- Check
- Close callbacks

## Fases do Event Loop
- `Timers`: callbacks agendados com `setTimeout` e `setInterval`.
- `Pending callbacks`: callbacks pendentes de certas operacoes do sistema.
- `Idle/Prepare`: fase interna do Node.js.
- `Poll`: espera e processa callbacks de I/O.
- `Check`: executa callbacks de `setImmediate()`.
- `Close callbacks`: executa eventos de fechamento, como socket encerrado.

## Ordem pratica para lembrar
- setTimeout/setInterval entram em Timers.
- I/O geralmente volta em Poll.
- setImmediate roda em Check.

## Microtasks
- Promise callbacks e process.nextTick rodam antes da proxima fase.
- Uso excessivo de microtasks pode atrasar I/O.

## Microtasks vs Macrotasks
- `Microtasks`: `Promise.then`, `catch`, `finally` e `process.nextTick`.
- `Macrotasks`: `setTimeout`, `setInterval`, I/O e `setImmediate`.

Regra de prioridade:
1. codigo sincrono
2. microtasks
3. macrotasks
4. repeticao do ciclo

Esse ponto importa porque muitos bugs de ordem de execucao aparecem justamente quando o time nao percebe que microtasks drenam antes da proxima fase do loop.

## Ligacao com programacao assincrona
- `await` pausa a execucao da funcao atual, nao a thread inteira do processo.
- Promises organizam continuacoes de fluxo sem bloquear o Event Loop.
- Entender Event Loop ajuda a diagnosticar por que certo codigo assincrono ainda pode causar latencia.

## nextTick vs Promise (regra rapida)
- process.nextTick tem prioridade muito alta.
- Uso em loop pode "fomear" o event loop.
- Prefira Promises/async-await para fluxo comum.

## Exemplo mental de ordem de execucao
Se um trecho dispara:
- `console.log` sincrono
- `Promise.resolve().then(...)`
- `setTimeout(..., 0)`

A ordem esperada tende a ser:
1. codigo sincrono
2. callback da Promise
3. callback do timer

Isso acontece porque a microtask da Promise roda antes da proxima macrotask.

## Boas praticas
- Evite bloquear o loop com CPU pesado.
- Use filas, workers ou processamento assicrono para cargas intensivas.
- Monitore latencia do event loop em producao.

## Sinais de gargalo
- p95/p99 de latencia sobe sem aumento proporcional de erro de dependencia.
- CPU do processo sobe e throughput cai.
- Timeouts aumentam mesmo com banco saudavel.

## Como reduzir bloqueio
- Quebre processamento pesado em lotes pequenos.
- Use Worker Threads para tarefas CPU-bound.
- Envie tarefas demoradas para fila (ex: BullMQ, RabbitMQ).

## Mini exercicio
Classifique cada caso como I/O-bound ou CPU-bound:
1. Upload de arquivo para S3.
2. Calcular hash de milhares de arquivos localmente.
3. Consulta em banco com rede lenta.

## Checklist
- [ ] Consigo explicar por que Node escala bem em I/O bound.
- [ ] Sei identificar gargalo CPU bound.
- [ ] Sei explicar a relacao entre Call Stack e Event Loop.
- [ ] Sei diferenciar microtask e macrotask.
- [ ] Sei quando usar worker threads.
- [ ] Sei diferenciar setImmediate e setTimeout(0).

## Perguntas de revisao
1. Qual a diferenca entre callback queue e microtask queue?
2. Por que process.nextTick exige cuidado?
3. Como reduzir bloqueio do loop em APIs de alto trafego?
4. Em qual tipo de carga Node tende a ter mais dificuldade?
5. Qual o papel da Call Stack no fluxo de execucao?
