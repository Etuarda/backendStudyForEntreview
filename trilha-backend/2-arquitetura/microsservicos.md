# Microsservicos

## Quando faz sentido
- Dominios com fronteiras bem definidas.
- Escala e deploy independente por servico.
- Times autonomos por contexto.

## Pre-requisitos antes de adotar
- CI/CD confiavel por servico.
- Observabilidade minima (logs centralizados, metricas, tracing).
- Padrao de contratos (API ou eventos) com governanca.
- Time preparado para operacao distribuida.

## Desafios
- Complexidade operacional maior.
- Observabilidade distribuida.
- Consistencia eventual e transacoes distribuidas.

## Desafios que aparecem cedo
- Latencia de rede entre servicos.
- Falhas parciais (um servico cai e outro continua).
- Debug mais dificil em fluxos distribuidos.
- Custos maiores de infraestrutura e plataforma.

## Boas praticas
- Comece por modular monolith quando possivel.
- Defina ownership por servico.
- Use contratos claros (HTTP ou eventos).
- Monitore latencia, erro e throughput.

## Estrategias de resiliencia
- Timeout em chamadas externas.
- Retry com backoff exponencial.
- Circuit breaker para evitar cascata de falhas.
- Idempotencia em consumidores de eventos.

## Estrategia de dados
- Cada servico dona do proprio banco (evitar banco compartilhado).
- Integracao por eventos para sincronizar dados.
- Aceitar consistencia eventual quando necessario.

## Quando NAO usar
- Produto ainda validando market fit.
- Equipe pequena e sem maturidade operacional.
- Dominio sem fronteiras claras.

## Mini exercicio
Escolha um sistema de pedidos e defina 3 servicos:
- Responsabilidade de cada um.
- Evento ou API para comunicacao.
- Principal risco operacional esperado.

## Checklist
- [ ] Cada servico tem responsabilidade clara.
- [ ] Existe estrategia de resiliencia (retry, timeout, circuit breaker).
- [ ] Contratos versionados e documentados.
- [ ] Existe monitoramento para detectar falhas de dependencia.

## Perguntas de revisao
1. Qual o principal custo escondido de microsservicos?
2. Por que banco compartilhado entre servicos e problema?
3. Em que momento um modular monolith deve evoluir para microsservicos?
