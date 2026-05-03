# Fundamentos de Express

## Objetivo
Revisar o Express como framework web para Node.js, entendendo suas caracteristicas, funcionalidades principais e seu papel na construcao de APIs.

## Conceitos-chave
- Express e um dos frameworks web mais populares do ecossistema Node.js.
- Ele simplifica a criacao de rotas, middlewares e APIs HTTP.
- E flexivel: pode ser usado em APIs backend e tambem em aplicacoes que renderizam paginas no servidor.
- Express nao inclui tudo por padrao; muitas funcionalidades sao adicionadas com bibliotecas complementares.

## O que e Express
Express e um framework web para Node.js usado para construir aplicacoes HTTP. Ele fornece uma camada simples para definir rotas, receber requisicoes, enviar respostas, organizar middlewares e estruturar APIs.

Na pratica, o Express ajuda a transformar o runtime Node.js em uma aplicacao web organizada. Sem ele, seria necessario lidar manualmente com detalhes de roteamento e manipulacao de requisicoes usando apenas os modulos nativos do Node.

## Caracteristicas importantes
- Simplicidade: estrutura enxuta para criar APIs rapidamente.
- Flexibilidade: pode atender APIs, paginas renderizadas no servidor e aplicacoes hibridas.
- Ecossistema complementar: integra facilmente bibliotecas como `cors`, `express-rate-limit`, `express-validator`, upload de arquivos e motores de template.
- Baixa opiniao arquitetural: permite organizar o projeto em MVC, camadas, controllers, services ou outra abordagem.
- Gratuito e amplamente adotado.

## Funcionalidades principais

### Roteamento
Express facilita a definicao de endpoints para diferentes metodos HTTP:
- `GET`: buscar dados.
- `POST`: criar recursos.
- `PUT` ou `PATCH`: atualizar recursos.
- `DELETE`: remover recursos.

Exemplo simples:

```js
app.get('/usuarios', (req, res) => {
  res.json([{ id: 1, nome: 'Ana' }]);
});
```

### Middleware
Middleware e uma funcao executada durante o processamento de uma requisicao. Ela pode validar dados, autenticar usuarios, registrar logs, tratar erros ou preparar informacoes antes da rota final.

Exemplos de uso:
- Autenticacao.
- Logging.
- Tratamento de CORS.
- Limitacao de requisicoes.
- Validacao de entrada.
- Tratamento centralizado de erros.

### Templates
Express pode ser integrado a motores de template como EJS, Handlebars e Pug. Isso permite renderizar paginas HTML no servidor usando dados vindos da aplicacao.

Em APIs modernas, a resposta mais comum e JSON, mas entender templates ajuda a reconhecer que Express tambem pode servir paginas web tradicionais.

### Sessao e cookies
Express pode trabalhar com cookies e sessoes por meio de middlewares. Esses recursos aparecem em sistemas que precisam manter estado de autenticacao, preferencias de usuario ou controle de acesso.

### Arquivos estaticos
Express consegue servir arquivos como imagens, CSS e JavaScript usando middleware de arquivos estaticos.

Exemplo:

```js
app.use(express.static('public'));
```

### Integracao com banco de dados
Express nao acessa bancos de dados sozinho. Ele e integrado a bibliotecas e ORMs, como:
- Sequelize, para bancos relacionais como MySQL e PostgreSQL.
- Knex.js, para query builder SQL.
- Mongoose, para MongoDB.

Essa separacao e importante: Express cuida da camada HTTP, enquanto a biblioteca de banco cuida da persistencia.

## Dependencias comuns no Express
- `cors`: configura acesso entre origens diferentes.
- `express-rate-limit`: limita volume de requisicoes.
- `express-validator`: valida entradas da API.
- `multer`: processa upload de arquivos.
- `helmet`: adiciona cabecalhos de seguranca.
- `dotenv`: carrega variaveis de ambiente.

## Estrutura comum de uma API Express
- `server.js` ou `app.js`: inicializacao da aplicacao.
- `routes/`: definicao das rotas.
- `controllers/`: recebe requisicoes e coordena respostas.
- `services/`: regras de negocio.
- `models/`: modelos ou entidades ligadas ao banco.
- `middlewares/`: autenticacao, validacao, logs e erros.
- `config/`: configuracoes de banco, ambiente e bibliotecas.

## Cuidados praticos
- Nao colocar toda regra de negocio dentro das rotas.
- Usar tratamento centralizado de erros.
- Validar dados de entrada antes de processar.
- Separar responsabilidades entre rotas, controllers, services e acesso a dados.
- Proteger endpoints sensiveis com autenticacao e autorizacao.
- Configurar CORS conscientemente, evitando liberar tudo sem necessidade.

## Erros comuns
- Confundir Express com Node.js.
- Criar endpoints sem semantica HTTP clara.
- Retornar sempre status `200`, mesmo em erros.
- Repetir validacoes e tratamentos em varias rotas.
- Misturar conexao com banco, regra de negocio e resposta HTTP no mesmo arquivo.

## Resposta curta para entrevista
Express e um framework web para Node.js que facilita a criacao de APIs e aplicacoes HTTP. Ele fornece roteamento, suporte a middlewares, tratamento de requisicoes e respostas, alem de integracao simples com bibliotecas de validacao, seguranca, templates, sessoes e bancos de dados.

## Mini exercicio
Crie uma API Express com tres rotas:
1. `GET /health`, retornando status da aplicacao.
2. `GET /usuarios`, retornando uma lista.
3. `POST /usuarios`, validando se o nome foi enviado.

Depois explique onde voce colocaria rotas, controllers e middlewares.

## Checklist
- [ ] Sei explicar o que e Express.
- [ ] Sei diferenciar Node.js de Express.
- [ ] Sei criar uma rota simples.
- [ ] Sei explicar o que e middleware.
- [ ] Sei citar bibliotecas comuns usadas com Express.
- [ ] Sei descrever uma estrutura basica de API.

## Perguntas de revisao
1. Qual problema o Express resolve em uma aplicacao Node.js?
2. O que e uma rota?
3. O que e middleware e por que ele e util?
4. Por que Express nao acessa banco de dados diretamente?
5. Quais cuidados voce tomaria ao criar uma API Express para producao?
