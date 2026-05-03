# Glossario - Fundamentos

## HTTP
Protocolo de comunicacao entre cliente e servidor baseado em requisicao e resposta.

## REST
Estilo arquitetural para modelar recursos, operacoes e contratos de API.

## Endpoint
URL de um recurso ou acao da API.

## URI
Identificador de recurso. Exemplo: /users/123.

## Stateless
Cada request carrega o contexto necessario sem depender de estado de sessao no servidor.

## Idempotencia
Repetir a mesma operacao gera o mesmo estado final.

## Status code
Codigo HTTP que indica resultado da operacao (200, 404, 500 etc).

## Header
Metadados da requisicao ou resposta.

## Payload
Corpo de dados trafegado em request ou response.

## JSON
Formato de troca de dados muito comum em APIs.

## Upload
Envio de arquivo do cliente para o servidor por uma requisicao HTTP.

## multipart/form-data
Formato de envio HTTP usado para trafegar arquivos e campos de formulario na mesma requisicao.

## Multer
Middleware popular do Express para tratar upload de arquivos.

## CORS
Mecanismo de seguranca do navegador que controla requisicoes entre origens diferentes.

## Origin
Cabecalho HTTP que informa a origem de onde a requisicao do navegador foi iniciada.

## Access-Control-Allow-Origin
Cabecalho de resposta usado pelo servidor para informar quais origens podem acessar o recurso.

## Cliente HTTP
Biblioteca ou recurso usado para enviar requisicoes a uma API e interpretar a resposta.

## Fetch API
Interface para realizar requisicoes HTTP de forma programatica.

## Axios
Biblioteca popular no ecossistema JavaScript para consumo de APIs HTTP.

## ORM
Object-Relational Mapping. Tecnica que mapeia tabelas do banco para objetos da aplicacao.

## Sequelize
ORM popular do ecossistema Node.js usado para trabalhar com bancos relacionais por meio de modelos JavaScript.

## Model
Representacao de uma tabela do banco dentro da aplicacao.

## Association
Relacionamento entre modelos, como um-para-um, um-para-muitos e muitos-para-muitos.

## Migration
Historico versionado de alteracoes na estrutura do banco de dados.

## Hook
Gatilho executado antes ou depois de operacoes do modelo, como criar, atualizar ou remover registro.

## Event Loop
Mecanismo do Node.js que coordena execucao assicrona.

## Call Stack
Pilha de chamadas que controla a ordem de execucao das funcoes sincronas no JavaScript.

## I/O-bound
Carga limitada por rede, disco ou banco.

## CPU-bound
Carga limitada por processamento pesado de CPU.

## Microtask queue
Fila de tarefas de alta prioridade como callbacks de Promise.

## Macrotask
Tarefa de prioridade normal no ciclo do Event Loop, como timer, I/O ou setImmediate.

## Callback queue
Fila de callbacks processada pelo event loop em fases especificas.

## setImmediate
Funcao do Node.js cujo callback costuma rodar na fase Check do Event Loop.

## Programacao assincrona
Estilo de execucao usado para lidar com operacoes que demoram sem bloquear o fluxo inteiro da aplicacao.

## Promise
Objeto que representa o resultado futuro de uma operacao assincrona.

## async/await
Sintaxe que simplifica o consumo de promises e deixa o fluxo mais legivel.

## Promise.all
Metodo que executa varias promises em paralelo e resolve quando todas terminam ou rejeita se uma falhar.

## Teste unitario
Teste automatizado que valida uma unidade pequena e isolada do sistema, como uma funcao ou metodo.

## Jest
Framework de testes muito usado em projetos JavaScript e Node.js por sua simplicidade e configuracao enxuta.

## SQL
Linguagem para consulta e manipulacao de bancos relacionais.

## JOIN
Operacao para combinar dados de duas ou mais tabelas.

## Index
Estrutura que acelera leitura no banco, com custo adicional de escrita.

## Transacao
Grupo de operacoes no banco que deve concluir por completo ou falhar por completo.

## ACID
Conjunto de garantias de transacao: atomicidade, consistencia, isolamento e durabilidade.
