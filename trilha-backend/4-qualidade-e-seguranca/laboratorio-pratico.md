# Laboratorio pratico - Modulo 04

## Objetivo
Aplicar qualidade e seguranca em cenarios de API similares aos que aparecem em projeto real e entrevista.

## Cenario 1 - Falha de autorizacao (BOLA)
Contexto:
- Endpoint GET /orders/{id} permite visualizar pedidos de outros usuarios.

Tarefa:
1. Identificar vulnerabilidade.
2. Definir correcao tecnica.
3. Definir teste que evita regressao.

Resultado esperado:
- Verificacao de ownership por recurso.
- Resposta 403 para acesso nao autorizado.
- Teste automatizado cobrindo caso malicioso.

## Cenario 2 - Regressao apos deploy
Contexto:
- Release quebrou cancelamento de pedido.

Tarefa:
1. Definir o primeiro conjunto de sinais para investigar.
2. Definir rollback ou hotfix.
3. Definir teste de regressao obrigatorio.

Resultado esperado:
- Timeline curta de incidente.
- Acao de mitigacao em poucos minutos.
- Caso de regressao adicionado na pipeline.

## Cenario 3 - Endpoints sem rate limit
Contexto:
- Endpoint de login sofre tentativa massiva.

Tarefa:
1. Definir controles imediatos.
2. Definir monitoramento e alertas.
3. Definir politica de bloqueio e desbloqueio.

Resultado esperado:
- Rate limit por IP e por identidade.
- Alertas para anomalia de 401/429.
- Procedimento operacional documentado.

## Entregavel do laboratorio
- Documento curto com:
  - problema
  - causa raiz
  - acao de contencao
  - acao corretiva
  - teste de regressao
  - prevencao
