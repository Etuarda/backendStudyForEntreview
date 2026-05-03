# Perguntas Tecnicas

## Fundamentos

### O que e idempotencia em API?
Resposta curta: Operacao que pode ser repetida sem mudar o resultado final apos a primeira execucao.

Resposta expandida:
Isso importa em retry de rede e resiliencia. PUT e DELETE costumam ser candidatos naturais, desde que a implementacao mantenha o mesmo estado final em repeticoes.

### Quando usar 409?
Resposta curta: Quando ha conflito de estado, como duplicidade ou concorrencia.

Resposta expandida:
Exemplo comum e tentar criar usuario com email ja existente ou atualizar recurso usando versao desatualizada.

### Como Node lida com alta concorrencia?
Resposta curta: Event loop + I/O assincrono, sem uma thread por conexao.

Resposta expandida:
Node tende a performar melhor em carga I/O-bound. Em cenarios CPU-bound, o ideal e usar worker thread, fila ou outra estrategia de isolamento.

## Arquitetura

### Como voce decide entre MVC e Clean Architecture?
Resposta curta: Pelo nivel de complexidade do dominio e pela necessidade de isolar regra de negocio.

Resposta expandida:
MVC acelera entrega em contexto simples. Clean ganha valor quando regra de negocio precisa resistir a troca de framework, banco ou integracao externa.

### Quando microsservicos fazem sentido?
Resposta curta: Quando ha dominio separado, escala independente e maturidade operacional.

Resposta expandida:
Sem observabilidade, CI/CD maduro e ownership claro, microsservicos aumentam complexidade antes de resolver problema real.

## Backend na pratica

### Como estruturar tratamento de erros em API?
Resposta curta: Com formato unico de erro, status coerente e log interno com detalhe tecnico.

Resposta expandida:
Eu costumo separar erro de validacao, negocio, autenticacao/autorizacao e falha interna. Para o cliente, envio mensagem clara e padronizada; para o log, guardo detalhe tecnico e traceId.

### Como voce explica JWT com seguranca?
Resposta curta: Token assinado para auth, com access curto, refresh controlado e nada sensivel no payload.

Resposta expandida:
JWT ajuda em arquitetura stateless, mas exige HTTPS, expiracao curta, segredo fora do codigo, validacao de claims e estrategia de revogacao quando aplicavel.

## Qualidade e seguranca

### Como definir estrategia de testes?
Resposta curta: Por risco, cobrindo primeiro fluxos criticos e regras centrais.

Resposta expandida:
Fluxos como login, pagamento, permissao e cancelamento merecem mais profundidade de testes do que campos auxiliares ou ordenacao secundaria.

### Como priorizar riscos de seguranca nos primeiros 30 dias?
Resposta curta: Comeco por authz, exposicao de dados, injection e segredo comprometido.

Resposta expandida:
Primeiro coloco controles minimos como ownership check, validacao de entrada, DTO de saida, rate limit, rotacao de segredo e alerta para 401, 403, 429 e 5xx.

### O que nao pode faltar em um runbook?
Resposta curta: Como detectar, conter, validar impacto, recuperar e comunicar.

Resposta expandida:
O runbook precisa dizer como checar saude, quais metricas e logs olhar, quando fazer rollback, quem acionar e como registrar o incidente.

## Como responder melhor
- Use contexto, decisao, trade-off e impacto.
- Nao pare na definicao; mostre criterio.
- Sempre que puder, cite um exemplo de producao ou projeto.