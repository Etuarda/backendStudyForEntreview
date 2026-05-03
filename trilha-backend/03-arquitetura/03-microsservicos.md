# Microsservicos

## Visao geral
Microsservicos dividem o sistema em servicos pequenos e independentes, cada um com responsabilidade clara, possibilidade de deploy separado e evolucao propria.

## Escalabilidade e contexto
Uma das motivacoes mais fortes para microsservicos e escalar partes diferentes do sistema sem replicar tudo do mesmo jeito.

Problemas que costumam aparecer em aplicacoes mal projetadas ou pouco escalaveis:
- lentidao com aumento de usuarios
- consumo excessivo de recursos
- manutencao cada vez mais cara
- dificuldade de evoluir partes isoladas do sistema

## Scale up vs Scale out
- `Scale up` (vertical): adicionar mais CPU e memoria ao mesmo servidor.
- `Scale out` (horizontal): adicionar novas instancias e distribuir carga.

Regra pratica:
- vertical e mais simples para comecar
- horizontal cresce melhor, mas exige balanceamento, observabilidade e disciplina operacional

Aplicacoes modernas costumam combinar as duas abordagens.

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

## Filas como apoio arquitetural
Fila e um mecanismo para armazenar tarefas e processa-las depois, de forma assincrona. Ela ajuda quando a API nao precisa devolver o resultado final imediatamente.

Casos comuns:
- envio de email
- processamento de upload ou midia
- integracao com servico externo demorado
- processamento de evento de negocio

Beneficios praticos:
- evita bloquear a API principal
- distribui carga entre workers
- permite escalar consumidores conforme a demanda

Trade-off:
- adiciona complexidade de operacao, monitoramento e tratamento de falha de processamento

## Boas praticas
- Comece por modular monolith quando possivel.
- Defina ownership por servico.
- Use contratos claros (HTTP ou eventos).
- Monitore latencia, erro e throughput.
- Identifique fluxos que podem sair do request-response e ir para fila.

## Estrategias de resiliencia
- Timeout em chamadas externas.
- Retry com backoff exponencial.
- Circuit breaker para evitar cascata de falhas.
- Idempotencia em consumidores de eventos.

## Estrategia de dados
- Cada servico dona do proprio banco (evitar banco compartilhado).
- Integracao por eventos para sincronizar dados.
- Aceitar consistencia eventual quando necessario.

## Arquitetura orientada a eventos
Em arquitetura orientada a eventos, um servico publica eventos e outros servicos reagem a eles sem depender de chamada sincrona direta.

Exemplo simples:
- servico de pedidos publica `pedido_criado`
- servico de pagamento consome e processa cobranca
- servico de estoque consome e atualiza disponibilidade

Vantagens:
- menor acoplamento entre servicos
- expansao mais facil de novos consumidores
- melhor distribuicao de responsabilidades assincronas

Custos:
- fluxo fica menos visivel do que em HTTP direto
- debugging e rastreamento exigem mais observabilidade
- consistencia eventual precisa ser aceita e explicada

## Comunicacao sincrona vs assincrona
- HTTP entre servicos: mais simples de entender, mas aumenta acoplamento temporal.
- Eventos e mensageria: reduzem acoplamento direto, mas aumentam complexidade de rastreamento e garantia de processamento.

Nao existe escolha universal. O criterio deve ser necessidade de resposta imediata, tolerancia a atraso, volume e custo operacional.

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
- [ ] Existe criterio para decidir o que vai por HTTP e o que vai por fila/evento.

## Perguntas de revisao
1. Qual o principal custo escondido de microsservicos?
2. Por que banco compartilhado entre servicos e problema?
3. Em que momento um modular monolith deve evoluir para microsservicos?
4. Quando fila ajuda mais do que processamento inline na API?
5. Qual o ganho e o custo de adotar arquitetura orientada a eventos?
