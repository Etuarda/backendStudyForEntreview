# Boas praticas gerais de backend

## Codigo
- Clareza primeiro, depois otimizacao.
- Funcoes pequenas e coesas.
- Tratamento de erro explicito.

## Projeto e manutencao
- Padrao de pastas previsivel.
- Padrao de nomenclatura consistente.
- Dependencias atualizadas com rotina definida.
- Comentarios apenas quando agregam contexto de decisao.

## Operacao
- Logs estruturados.
- Metricas de latencia, erro e throughput.
- Health checks e readiness.

## SLO e observabilidade
- Defina SLI/SLO para latencia e disponibilidade.
- Monitore p95/p99 alem da media.
- Tenha dashboard por dominio de negocio.

## Entrega
- CI/CD com testes e analise estatica.
- Revisao de codigo com foco em risco.
- Deploy gradual (canary/blue-green quando possivel).

## Boas praticas de PR
- PR pequena com contexto claro.
- Descricao com risco e plano de rollback.
- Evidencia de testes executados.

## Definition of Done (backend)
- Contrato atualizado (OpenAPI ou equivalente).
- Testes unitarios e integracao cobrindo caminho feliz e falhas.
- Logs e metricas para novo fluxo.
- Analise de seguranca basica aplicada.
- Plano de rollback validado.

## Runbook minimo de operacao
- Como validar saude do servico.
- Como identificar degradacao (latencia/erro).
- Como executar rollback.
- Quem acionar em incidente critico.

## Mini exercicio
Monte uma Definition of Done para endpoint novo incluindo qualidade, seguranca e operacao.

## Checklist
- [ ] Definicao de pronto inclui testes e observabilidade.
- [ ] PRs pequenas e objetivas.
- [ ] Playbook de incidentes documentado.
- [ ] Existe plano de rollback para mudancas criticas.

## Perguntas de revisao
1. Por que p95 e mais util que media em APIs?
2. O que nao pode faltar na descricao de um PR de backend?
3. Qual a diferenca entre health check e readiness?
4. O que precisa existir antes de um deploy critico em producao?
