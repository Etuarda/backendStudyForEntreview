# Resumo - Modulo 04 Qualidade e seguranca

## Essencia do modulo
- Qualidade e reduzir risco de regressao.
- Seguranca e reduzir probabilidade e impacto de incidente.
- Operacao e detectar e recuperar rapido.

## O que lembrar para entrevista
- Testes por risco: fluxos criticos recebem mais cobertura.
- Riscos comuns: BOLA, exposicao de dados, injection, token comprometido.
- Controles minimos: authz por recurso, validacao, rate limit, rotacao de segredo.
- Operacao: logs estruturados, metricas p95/p99, runbook e rollback.

## Erros comuns
- Cobertura alta sem foco em fluxo critico.
- Ignorar monitoramento de 401/403/429/5xx.
- Nao ter plano de resposta a incidente.

## Pitch de 30 segundos
"Eu trato qualidade e seguranca como parte do produto. Defino testes por risco, implemento controles de API orientados ao OWASP e garanto operacao com observabilidade e plano de incidente para reduzir MTTR."

## Perguntas rapidas
1. Qual a diferenca entre autenticacao e autorizacao?
2. Qual o primeiro passo nas primeiras horas de incidente?
3. Por que p95 importa mais que media em API?
