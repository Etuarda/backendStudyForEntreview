# Seguranca em APIs

## Objetivo
Entender por que seguranca e parte central de uma API backend, quais falhas aparecem com mais frequencia e quais praticas simples elevam o nivel de protecao em projetos Node.js.

## Conceitos-chave
- Seguranca em API protege identidade, dados e operacoes sensiveis.
- Autenticacao e autorizacao mal implementadas costumam gerar incidente serio.
- Validacao de entrada, configuracao segura e tratamento de erro fazem parte da defesa basica.
- JWT, CORS, logging e dependencias de terceiros exigem criterio, nao configuracao automatica sem revisao.

## Por que seguranca importa
APIs concentram regras de negocio, dados de usuario e operacoes criticas. Quando um controle de seguranca falha, o impacto costuma atingir confidencialidade, integridade e disponibilidade.

Em Node.js, a velocidade de desenvolvimento e o ecossistema amplo ajudam muito, mas tambem aumentam o risco de subir servico com configuracao incompleta, dependencia insegura ou validacao fraca.

## Falhas comuns em APIs
- Falta de autenticacao e autorizacao adequadas.
- Injecao de codigo por entrada nao validada.
- Exposicao de dados sensiveis em responses, logs ou tokens.
- Controle de acesso fraco a endpoints e recursos.
- CORS configurado sem restricao real.
- Excesso de privilegios para contas e servicos.
- Endpoints sensiveis expostos sem protecao suficiente.

## O que endurece uma API na pratica

### Autenticacao
Verifica a identidade de quem esta acessando a API. JWT, sessao e OAuth sao mecanismos possiveis, mas todos exigem expiracao, segredo bem guardado e transporte por HTTPS.

### Autorizacao
Depois de autenticar, a API ainda precisa validar o que cada usuario pode fazer. Nao basta saber quem e o usuario; e preciso validar ownership, papel e contexto do recurso.

### Validacao e sanitizacao de entrada
Toda entrada deve ser tratada como nao confiavel. Validar formato, tamanho, campos obrigatorios e listas permitidas reduz risco de injection, quebra de regra e processamento inseguro.

### Mensagens de erro seguras
Cliente precisa receber erro util, mas nao detalhes internos como stack trace, nome de tabela, segredo, token ou estrutura de infraestrutura. Quanto mais detalhe interno escapar, mais material um atacante ganha para explorar.

### Logging seguro
Log serve para auditoria e diagnostico, nao para vazar credencial. Senha, token, cookie, chave de API e dado pessoal sensivel devem ser mascarados ou omitidos.

### Dependencias de terceiros
Biblioteca externa acelera entrega, mas adiciona superficie de risco. Avalie manutencao, volume de uso, historico de vulnerabilidade e necessidade real antes de instalar.

## JWT dentro da estrategia de seguranca
JWT e util para autenticar chamadas e carregar claims de autorizacao, mas ele nao resolve seguranca sozinho.

Pontos essenciais:
- token assinado nao significa dado criptografado
- payload nao deve carregar informacao sensivel
- expiracao curta reduz impacto de vazamento
- refresh token exige revogacao e rotacao bem definidas

## CORS e headers de seguranca
CORS mal configurado pode ampliar exposicao entre origens no navegador. Alem disso, headers como CSP ajudam a reduzir risco de XSS quando ha interface web no ecossistema.

Regra pratica:
- liberar apenas origens necessarias
- revisar metodos e headers permitidos
- nao tratar CORS como substituto de autenticacao

## Testes de seguranca e revisao continua
Controle de seguranca nao e configurado uma vez e esquecido depois. Testes, revisao de dependencia, rota de incidente e monitoração de 401, 403, 429 e 5xx precisam entrar na rotina.

## Erros comuns
- Confiar apenas em JWT e esquecer autorizacao por recurso.
- Retornar erro detalhado demais em producao.
- Registrar token ou senha em log.
- Liberar qualquer origem por pressa.
- Baixar dependencia sem avaliar risco e manutencao.
- Dar privilegio amplo a conta comum ou servico interno.

## Quando esse tema importa em entrevista
- Quando querem avaliar maturidade para producao.
- Quando a vaga envolve API com autenticacao e dados sensiveis.
- Quando o time quer saber se voce pensa em seguranca alem de "funciona".

## Resposta curta para entrevista
Seguranca em API combina autenticacao, autorizacao, validacao de entrada, tratamento de erro, logging seguro e configuracao consciente de dependencias e cabecalhos. Em Node.js, o erro comum e focar so em colocar JWT e esquecer controles como ownership, sanitizacao e protecao de dados sensiveis.

## Mini exercicio
Revise mentalmente uma rota `DELETE /users/:id` e responda:
1. Como voce validaria autenticacao e autorizacao?
2. Que dados nao deveriam aparecer em logs e respostas de erro?
3. Quais validacoes de entrada e monitoramentos colocaria nesse fluxo?

## Checklist
- [ ] Sei diferenciar autenticacao de autorizacao.
- [ ] Sei citar falhas comuns de seguranca em API.
- [ ] Sei explicar por que validar e sanitizar entrada.
- [ ] Sei justificar por que erro detalhado e log inseguro viram risco.
- [ ] Sei apontar limites do JWT dentro da seguranca da API.

## Perguntas de revisao
1. Por que autenticacao sem autorizacao ainda deixa a API exposta?
2. O que torna uma mensagem de erro insegura?
3. Como dependencias de terceiros entram no risco de seguranca?
4. Por que JWT nao deve carregar dado sensivel?
5. Qual a relacao entre CORS, navegador e superficie de ataque?