# Resumo - Modulo 01 Fundamentos

## Essencia do modulo
- HTTP define comunicacao request-response.
- REST organiza recursos, metodos e semantica.
- Node escala bem em I/O-bound por causa do event loop.
- SQL sustenta integridade, consulta eficiente e consistencia.

## O que lembrar para entrevista
- Idempotencia: repetir sem alterar estado final apos primeira execucao.
- 400 vs 422: formato invalido vs regra de negocio invalida.
- 409: conflito de estado (duplicidade, concorrencia).
- CPU-bound bloqueia loop: use worker thread/fila.
- Indice acelera leitura e pode piorar escrita.

## Erros comuns
- Usar status code incorreto por falta de padrao.
- Bloquear event loop com processamento pesado.
- Ignorar plano de execucao SQL.

## Pitch de 30 segundos
"Em fundamentos eu foco em semantica HTTP correta, consistencia de contrato REST, entendimento de concorrencia no Node via event loop e SQL orientado a integridade e performance. Isso evita erros de API, gargalos e regressao em producao."

## Perguntas rapidas
1. Quando retornar 204?
2. Qual diferenca entre I/O-bound e CPU-bound?
3. Quando LEFT JOIN e melhor que INNER JOIN?
