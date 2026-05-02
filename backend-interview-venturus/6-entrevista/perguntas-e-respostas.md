# Perguntas e respostas de entrevista

## Fundamentos
1. O que e idempotencia em API?
Resposta curta: Operacao que pode ser repetida sem mudar o resultado final apos primeira execucao.

Resposta expandida:
Em API, idempotencia reduz risco em retry de rede. PUT e DELETE sao naturalmente candidatos, desde que implementacao mantenha mesmo estado final para repeticoes.

2. Quando usar 409?
Resposta curta: Quando ha conflito de estado, como concorrencia ou duplicidade.

Resposta expandida:
Exemplo comum e tentativa de criar usuario com email unico ja existente ou atualizar recurso com versao antiga.

3. Como Node lida com alta concorrencia?
Resposta curta: Event loop + I/O assincrono, evitando bloqueio por thread por conexao.

Resposta expandida:
Node performa melhor em cargas I/O-bound; para CPU-bound, o ideal e usar workers ou fila assicrona.

## Arquitetura
4. Quando usar microsservicos?
Resposta curta: Quando ha dominio separado, necessidade de escala independente e maturidade operacional.

Resposta expandida:
Sem observabilidade, CI/CD e ownership por servico, microsservicos aumentam risco em vez de reduzir.

5. Qual vantagem da Clean Architecture?
Resposta curta: Isolamento de regras de negocio e alta testabilidade.

Resposta expandida:
Ela reduz acoplamento com framework e banco, permitindo evoluir infraestrutura sem quebrar regra central.

## Qualidade
6. O que priorizar em testes?
Resposta curta: Fluxos criticos e regras de negocio de maior risco.

Resposta expandida:
Priorize cenarios que, se quebrarem, causam impacto em receita, disponibilidade ou seguranca.

## Perguntas extras para treinar
7. Como voce decide entre MVC e Clean Architecture?
8. Como voce estrutura tratamento de erros em API?
9. Qual incidente tecnico voce resolveu recentemente e como mediu resultado?

## Dica de comunicacao em entrevista
- Responda em 3 blocos: contexto, decisao tecnica e impacto.
- Cite trade-offs, nao apenas vantagens.
- Sempre que possivel, inclua numero de resultado (latencia, erro, custo, tempo).
