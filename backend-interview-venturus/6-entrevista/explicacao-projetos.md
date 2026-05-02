# Explicacao dos projetos

## Roteiro para apresentar qualquer projeto
1. Problema de negocio.
2. Contexto tecnico inicial.
3. Decisao arquitetural e por que.
4. Dificuldades e trade-offs.
5. Resultado medido.

## Microsservicos operadora
Objetivo: praticar comunicacao entre servicos, resiliencia e observabilidade.

Pontos para destacar em entrevista:
- Decisao de fronteiras de dominio.
- Estrategias de retry/timeout/circuit breaker.
- Monitoramento e rastreabilidade.

Metricas que voce pode mencionar:
- Reducao de indisponibilidade em falhas de dependencia.
- Tempo medio para detectar incidente (MTTD).
- Tempo medio para recuperar incidente (MTTR).

## MVC API
Objetivo: consolidar fundamentos de API REST, validacao e persistencia.

Pontos para destacar em entrevista:
- Separacao clara de camadas.
- Tratamento consistente de erros.
- Testes de controller e servico.

Metricas que voce pode mencionar:
- Tempo para implementar endpoint novo.
- Taxa de regressao apos deploy.
- Reducao de bugs por padronizacao de erro.

## Arvore de decisao
Objetivo: demonstrar raciocinio tecnico para escolher arquitetura e trade-offs.

Pontos para destacar em entrevista:
- Criterios de escolha.
- Impacto de cada decisao.
- Como evoluir de monolito para algo mais distribuido.

Metricas que voce pode mencionar:
- Tempo de onboarding tecnico do time.
- Custo operacional antes/depois da decisao.
- Quantidade de incidentes por acoplamento.

## Armadilhas para evitar na apresentacao
- Focar so em tecnologia e esquecer problema de negocio.
- Dizer apenas "deu certo" sem metricas.
- Nao comentar riscos e limitacoes da propria solucao.
