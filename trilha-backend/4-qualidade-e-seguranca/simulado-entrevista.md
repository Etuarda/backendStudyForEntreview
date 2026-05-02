# Simulado de entrevista - Modulo 04

## Como usar
- Responda em 2 a 3 minutos por pergunta.
- Estruture em contexto -> decisao -> impacto.
- Sempre cite pelo menos um trade-off.

## Perguntas tecnicas
1. Como voce define estrategia de testes para uma API de pedidos?
2. Quais riscos de seguranca voce prioriza nos primeiros 30 dias de um projeto?
3. Como decidir entre rollback e hotfix em incidente de producao?
4. Como voce comprova que uma melhoria de qualidade funcionou?
5. O que nao pode faltar em um runbook de backend?

## Resposta modelo curta (exemplo)
Pergunta: Como priorizar riscos de seguranca?
- Eu comeco por riscos de alto impacto e alta probabilidade: authz, exposicao de dados e segredo comprometido.
- Implemento controles minimos (ownership check, DTO de saida, rotacao de segredo, rate limit).
- Defino metricas e alertas para detectar abuso rapidamente.
- Trade-off: mais controles podem aumentar complexidade inicial, mas reduzem risco de incidente grave.

## Checklist de avaliacao
- [ ] Explicou criterio de priorizacao.
- [ ] Citou mecanismo tecnico concreto.
- [ ] Apresentou impacto mensuravel.
- [ ] Indicou ao menos um trade-off.
