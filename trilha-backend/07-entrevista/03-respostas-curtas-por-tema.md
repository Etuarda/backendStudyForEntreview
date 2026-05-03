# Respostas Curtas por Tema

## Fundamentos

### O que e Node.js?
Node.js e um runtime JavaScript baseado no V8, muito usado no backend para APIs e servicos orientados a I/O.

### O que e Express?
Express e um framework web para Node.js que simplifica rotas, middlewares e tratamento HTTP.

### O que e CORS?
CORS e um mecanismo do navegador que controla chamadas entre origens diferentes. Em APIs Node.js, ele costuma ser configurado com middleware especifico.

### Como sua API recebe upload?
Em Express, o caso comum e usar middleware como multer para processar `multipart/form-data`, validar arquivo e definir destino de armazenamento.

### O que significa consumir uma API?
Consumir API e enviar requisicoes HTTP para outro servico, interpretar status, headers e payload e tratar erro de rede ou negocio.

### O que e Sequelize?
Sequelize e um ORM do ecossistema Node.js que permite trabalhar com bancos relacionais por meio de modelos, associacoes, validacoes e migrations.

### O que um ORM resolve?
Ele reduz repeticao de SQL em CRUD comum e ajuda com modelos e relacionamentos, mas nao elimina a necessidade de entender SQL, indice e modelagem.

### O que e teste unitario?
Teste unitario valida uma parte pequena e isolada do sistema, normalmente funcao ou regra de negocio, com execucao rapida e previsivel.

## Arquitetura

### Quando usar MVC?
Quando o sistema ainda e simples ou o prazo pede entrega rapida com separacao basica de responsabilidades.

### Quando usar Clean Architecture?
Quando o dominio e mais complexo e voce precisa proteger regra de negocio de framework, banco e detalhes externos.

### Quando usar microsservicos?
Quando existe separacao real de dominio, necessidade de escala independente e maturidade operacional para sustentar distribuicao.

## Backend na pratica

### O que e JWT?
JWT e um token assinado que carrega claims para autenticacao e autorizacao. Ele garante integridade, nao criptografia por padrao.

### Diferenca entre access token e refresh token?
Access token tem vida curta e vai nas chamadas da API; refresh token dura mais e serve para emitir novo access token com controle mais forte.

### Quando usar 422 em vez de 400?
422 quando o request esta bem formado, mas viola regra de negocio; 400 quando o problema e de sintaxe, formato ou estrutura invalida.

### O que caracteriza breaking change?
Mudanca que quebra cliente existente, como remover campo, alterar contrato obrigatorio ou mudar semantica de forma incompatível.

## Qualidade e seguranca

### O que priorizar em testes?
Fluxos criticos e regras de negocio com maior risco de impacto em receita, disponibilidade ou seguranca.

### Diferenca entre autenticacao e autorizacao?
Autenticacao valida quem e o usuario; autorizacao valida o que esse usuario pode fazer.

### Quais riscos voce prioriza em API?
Authz fraca, exposicao de dados, injection, segredo comprometido e ausencia de rate limit ou observabilidade minima.

### Por que erro detalhado demais e perigoso?
Porque pode vazar estrutura interna, stack trace, nome de tabela, segredo ou pista util para exploracao.

### O que nao pode faltar em operacao de backend?
Logs estruturados, metricas de latencia e erro, runbook, plano de rollback e monitoramento dos fluxos criticos.

## Regra pratica para resposta
- Comece pelo conceito em uma frase.
- Traga um exemplo rapido.
- Feche com trade-off ou cuidado de producao.