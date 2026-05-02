# Node.js Event Loop

## Conceitos-chave
- Node.js executa JavaScript em thread unica para codigo de aplicacao.
- Operacoes de I/O sao delegadas ao sistema e retornam via callbacks/promises.
- Event Loop coordena filas e fases de execucao.

## Intuicao simples
Node escala bem quando passa mais tempo esperando I/O (rede, disco, banco) do que calculando CPU pesado.
Se voce bloqueia o loop, todas as requisicoes atrasam.

## Fases importantes
- Timers
- Pending callbacks
- Poll
- Check
- Close callbacks

## Ordem pratica para lembrar
- setTimeout/setInterval entram em Timers.
- I/O geralmente volta em Poll.
- setImmediate roda em Check.

## Microtasks
- Promise callbacks e process.nextTick rodam antes da proxima fase.
- Uso excessivo de microtasks pode atrasar I/O.

## nextTick vs Promise (regra rapida)
- process.nextTick tem prioridade muito alta.
- Uso em loop pode "fomear" o event loop.
- Prefira Promises/async-await para fluxo comum.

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
- [ ] Sei quando usar worker threads.
- [ ] Sei diferenciar setImmediate e setTimeout(0).

## Perguntas de revisao
1. Qual a diferenca entre callback queue e microtask queue?
2. Por que process.nextTick exige cuidado?
3. Como reduzir bloqueio do loop em APIs de alto trafego?
4. Em qual tipo de carga Node tende a ter mais dificuldade?
