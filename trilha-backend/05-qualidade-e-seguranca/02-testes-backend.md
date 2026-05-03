# Testes de backend

## Piramide (visao pratica)
- Muitos testes unitarios.
- Quantidade moderada de integracao.
- Poucos end-to-end focados em fluxos criticos.

## Objetivo real dos testes
Nao e buscar 100% de cobertura, e sim reduzir risco de regressao em pontos que causam maior impacto de negocio.

## O que testar
- Regras de negocio (unitario).
- Integracao com DB/filas/cache.
- Contrato da API e cenarios de erro.

## Distribuicao recomendada
- Unitario: regras puras e validacoes.
- Integracao: repositorios, migrations, filas, cache.
- E2E: login, compra/pagamento, cancelamento, autorizacao.

## Estrategia por risco (priorizacao)
- Alto risco: pagamento, autenticacao, permissao, cancelamento com efeito financeiro.
- Medio risco: filtros de listagem, ordenacao, paginação.
- Baixo risco: campos auxiliares, ordenacoes secundarias.

Regra simples:
- Quanto maior o impacto, maior o nivel de cobertura e profundidade de cenarios.

## Boas praticas
- Testes deterministas e rapidos.
- Dados de teste isolados.
- Execute em CI com gate de qualidade.

## Anti padroes comuns
- Teste que depende de horario real sem controle.
- Teste intermitente (flaky) ignorado por muito tempo.
- E2E demais e unitario de menos.

## Estrategia de regressao
- Todo bug critico corrigido gera teste de regressao.
- Erros de dominio mapeados em cenarios de falha.
- Pipeline bloqueia merge quando fluxo critico quebra.

## Qualidade da suite
- Tempo de execucao previsivel.
- Falhas reproduziveis local e CI.
- Dados de teste isolados por caso.
- Dependencias externas simuladas quando necessario.

## Exemplo de matriz de testes por endpoint
- POST /auth/login: unitario + integracao + E2E.
- POST /orders: unitario + integracao + E2E.
- GET /orders: unitario + integracao.
- GET /health: smoke test.

## Mini exercicio
Para endpoint POST /orders, defina 2 testes unitarios, 2 de integracao e 1 E2E.

## Checklist
- [ ] Casos felizes e casos de falha cobertos.
- [ ] Testes de regressao para bugs corrigidos.
- [ ] Cobertura focada em risco, nao so percentual.
- [ ] Pipeline CI falha quando fluxo critico quebra.

## Perguntas de revisao
1. Qual risco de depender apenas de E2E?
2. Quando um teste deve ser unitario ou de integracao?
3. Como tratar teste flaky sem mascarar problema?
4. Como decidir o que entra no "gate" obrigatorio da CI?
