# Projetos e Impacto

## Estrutura para apresentar qualquer projeto
1. Problema de negocio.
2. Contexto tecnico inicial.
3. Decisao principal e por que.
4. Trade-offs e riscos.
5. Resultado medido.

## MVC API

### Como apresentar
- Eu usei MVC para acelerar entrega sem perder organizacao.
- Mantive separacao clara entre rota, controller, service e acesso a dados.
- Padronizei erro e validacao para reduzir inconsistencias.

### O que destacar
- Contrato previsivel.
- Tratamento consistente de erros.
- Testes de controller e servico.

### Metricas que voce pode citar
- Tempo para implementar endpoint novo.
- Queda de bug por padronizacao de erro.
- Reducao de regressao apos incluir testes.

## Arvore de decisao arquitetural

### Como apresentar
- O objetivo foi mostrar criterio tecnico, nao apenas escolher tecnologia.
- Comparei MVC, Clean e microsservicos com base em dominio, custo operacional e maturidade do time.
- Usei trade-off como parte da resposta, nao como detalhe final.

### O que destacar
- Criterio de escolha.
- Impacto da decisao.
- Como evoluir de uma abordagem para outra.

### Metricas que voce pode citar
- Tempo de onboarding tecnico.
- Custo operacional antes e depois.
- Incidentes gerados por acoplamento ou falta de padrao.

## Microsservicos operadora

### Como apresentar
- O foco foi praticar comunicacao entre servicos, resiliencia e observabilidade.
- As decisoes mais importantes envolveram timeout, retry, rastreabilidade e fronteira de dominio.
- O valor da arquitetura apareceu mais na operacao do que no diagrama.

### O que destacar
- Fronteira de dominio.
- Retry, timeout e circuit breaker.
- Observabilidade e ownership.

### Metricas que voce pode citar
- Tempo medio para detectar incidente.
- Tempo medio para recuperar incidente.
- Reducao de indisponibilidade em falha de dependencia.

## Erros que enfraquecem sua apresentacao
- Falar so de stack e esquecer problema de negocio.
- Nao citar o seu papel individual.
- Nao mostrar limitacao da solucao.
- Dizer apenas que "deu certo" sem numero.

## Formula curta de resposta
- Contexto: qual dor existia.
- Decisao: o que voce escolheu.
- Trade-off: o que ganhou e o que custou.
- Resultado: qual numero mudou.