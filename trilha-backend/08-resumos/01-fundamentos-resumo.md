# Resumo - Modulo 01 Fundamentos

## Essencia do modulo
- Node.js executa JavaScript no backend sobre o motor V8.
- npm e Yarn gerenciam dependencias, scripts e ecossistema do projeto.
- Express organiza APIs com rotas, middlewares e tratamento HTTP.
- Upload de arquivos em Express costuma usar middleware como `multer`.
- MySQL fornece persistencia relacional e pode ser usado com SQL direto ou ORM.
- ORM mapeia tabelas relacionais para objetos da aplicacao e reduz SQL repetitivo em fluxos comuns.
- Sequelize e um ORM popular no Node.js para MySQL, PostgreSQL, MariaDB, SQLite e MSSQL.
- CORS controla acesso entre frontend e API quando a chamada sai de outra origem.
- Consumir API no Node.js envolve montar requisicao, interpretar resposta e tratar falha de rede, status e payload.
- HTTP define comunicacao request-response.
- REST organiza recursos, metodos e semantica.
- Node escala bem em I/O-bound por causa do event loop.
- Call Stack controla execucao sincrona; Event Loop coordena retorno de tarefas assincronas.
- Programacao assincrona organiza operacoes demoradas com promises, async/await e coordenacao paralela.
- SQL sustenta integridade, consulta eficiente e consistencia.
- Testes unitarios validam comportamento isolado e Jest e uma porta de entrada simples em Node.js.

## O que lembrar para entrevista
- Node.js e runtime; Express e framework.
- `package.json` declara dependencias, scripts e metadados do projeto.
- Middleware executa etapas intermediarias como autenticacao, log, CORS, validacao e tratamento de erros.
- Upload geralmente chega como `multipart/form-data`, nao como JSON simples.
- Workbench e ferramenta grafica; MySQL Server e o banco em execucao.
- Credenciais de banco devem ficar em variaveis de ambiente, nao no codigo.
- ORM acelera CRUD, validacao e relacionamentos, mas nao elimina a necessidade de entender SQL e modelagem.
- Sequelize trabalha com modelos, associacoes, validacoes, hooks e migrations.
- CORS e aplicado pelo navegador; Postman nao costuma reproduzir o mesmo bloqueio.
- `fetch` e `axios` sao meios comuns para chamar APIs externas ou locais no Node.js.
- Status HTTP e corpo da resposta precisam ser avaliados juntos ao consumir API.
- Idempotencia: repetir sem alterar estado final apos primeira execucao.
- 400 vs 422: formato invalido vs regra de negocio invalida.
- 409: conflito de estado (duplicidade, concorrencia).
- CPU-bound bloqueia loop: use worker thread/fila.
- Microtasks rodam antes de macrotasks; isso afeta a ordem real de execucao.
- `await` pausa a funcao atual, nao bloqueia o processo inteiro.
- `Promise.all` paraleliza e falha rapido se qualquer promise rejeitar.
- Indice acelera leitura e pode piorar escrita.
- Teste unitario bom isola comportamento e roda rapido.
- Jest costuma exigir pouca configuracao para comecar com `npm test`.

## Erros comuns
- Confundir Node.js com linguagem ou framework.
- Instalar dependencias sem avaliar manutencao e seguranca.
- Colocar regra de negocio inteira dentro de rotas Express.
- Aceitar upload sem validar tamanho, tipo e destino.
- Confundir MySQL Workbench com MySQL Server.
- Usar usuario `root` e senha fixa no codigo da aplicacao.
- Liberar qualquer origem por pressa sem avaliar exposicao.
- Achar que ORM substitui conhecimento de SQL, indice e plano de execucao.
- Criar modelos e relacionamentos sem cuidar de migration e estrutura real do banco.
- Assumir que toda resposta HTTP bem formada significa sucesso de negocio.
- Usar status code incorreto por falta de padrao.
- Bloquear event loop com processamento pesado.
- Ignorar a prioridade de microtasks ao raciocinar sobre ordem de execucao.
- Misturar `then`, callback e `await` sem criterio.
- Ignorar plano de execucao SQL.
- Chamar de teste unitario algo que depende de metade do sistema.

## Pitch de 30 segundos
"Em fundamentos eu reviso Node.js como runtime, Express como base para APIs, MySQL como persistencia relacional, semantica HTTP correta, consistencia de contrato REST, concorrencia no Node via event loop e SQL orientado a integridade e performance. Isso evita erros de API, gargalos e regressao em producao."

## Perguntas rapidas
1. Qual a diferenca entre Node.js e Express?
2. Para que serve o `package.json`?
3. O que e middleware?
4. Como uma API recebe upload de arquivo?
5. Qual a diferenca entre MySQL Server e Workbench?
6. O que e CORS e por que ele aparece no navegador?
7. O que um ORM resolve e qual trade-off ele traz?
8. Quando Sequelize ajuda mais do que SQL manual em um CRUD simples?
9. O que muda entre consumir uma API local e uma API externa?
10. Quando retornar 204?
11. Qual diferenca entre I/O-bound e CPU-bound?
12. Qual a relacao entre Call Stack e Event Loop?
13. Quando vale usar `Promise.all`?
14. O que torna um teste realmente unitario?
15. Quando LEFT JOIN e melhor que INNER JOIN?
