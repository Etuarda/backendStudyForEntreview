# Revisao de Node.js

## Objetivo
Revisar o papel do Node.js no backend, seu contexto historico, suas principais caracteristicas e o uso de gerenciadores de pacotes como npm e Yarn.

## Conceitos-chave
- Node.js e um ambiente de execucao JavaScript baseado no motor V8 do Google Chrome.
- Ele permite executar JavaScript fora do navegador, especialmente em servidores, APIs, automacoes e aplicacoes em tempo real.
- Seu ecossistema e sustentado por pacotes instalados e gerenciados principalmente pelo npm.
- Node.js e runtime, nao framework. Frameworks como Express rodam sobre ele.

## O que e Node.js
Node.js e um ambiente de execucao para JavaScript. Na pratica, ele tornou possivel usar JavaScript no backend para construir servidores web, APIs, scripts de automacao, ferramentas de linha de comando e servicos que trabalham com muitas operacoes de entrada e saida.

Ele e baseado no V8, o motor JavaScript criado pelo Google Chrome. Essa base ajudou o Node.js a ganhar espaco por combinar boa performance, linguagem popular e um modelo de desenvolvimento simples para aplicacoes web modernas.

## Contexto historico
- Foi criado por Ryan Dahl em 2009.
- A motivacao original estava ligada a melhorar a experiencia de aplicacoes que dependem de muitas operacoes assincronas, como uploads e comunicacao com servidores.
- O Node.js se popularizou por facilitar aplicacoes orientadas a I/O, APIs HTTP e sistemas com muitas conexoes simultaneas.
- A adocao cresceu junto com o ecossistema de bibliotecas distribuidas via npm.

## Caracteristicas importantes
- Multiplataforma: pode ser usado em Windows, Linux e macOS.
- Linguagem acessivel: usa JavaScript, uma linguagem comum no front-end e no back-end.
- Ecossistema amplo: possui milhares de pacotes para acelerar a construcao de projetos.
- Comunidade forte: ha muita documentacao, exemplos, tutoriais, foruns e ferramentas.
- Flexibilidade: pode apoiar projetos web, APIs, automacoes, CLIs e aplicacoes em tempo real.

## NPM e Yarn
Projetos Node.js normalmente usam dependencias externas. Dependencias sao pacotes de software que fornecem bibliotecas, frameworks, utilitarios ou codigos prontos para resolver uma parte especifica do problema.

### npm
`npm`, ou Node Package Manager, e o gerenciador de pacotes nativo do Node.js. Com ele voce instala, atualiza, remove e registra dependencias usadas pelo projeto.

Arquivos e pastas importantes:
- `package.json`: declara metadados do projeto, scripts, dependencias e versoes.
- `package-lock.json`: registra uma arvore de dependencias mais previsivel para instalacoes futuras.
- `node_modules/`: armazena localmente os pacotes instalados.

### Yarn
Yarn e outro gerenciador de dependencias para projetos JavaScript. Ele surgiu para melhorar pontos como velocidade de instalacao, verificacao de integridade dos pacotes e previsibilidade entre versoes. Hoje o npm evoluiu bastante, mas Yarn ainda aparece em muitos projetos.

## Estrutura minima de um projeto Node
- `package.json`: descreve o projeto e seus scripts.
- `src/`: concentra o codigo da aplicacao.
- `.env`: guarda configuracoes locais e sensiveis, como portas e credenciais.
- `node_modules/`: dependencias instaladas localmente.
- `README.md`: explica como instalar, executar e testar o projeto.

## Quando Node.js faz sentido
- APIs REST e servicos HTTP.
- Sistemas com muitas chamadas de rede, arquivos ou banco de dados.
- Aplicacoes em tempo real, como chat, notificacoes e dashboards.
- Ferramentas internas, automacoes e CLIs.

## Cuidados praticos
- Avalie manutencao, seguranca e popularidade antes de instalar dependencias.
- Diferencie dependencias de producao e desenvolvimento.
- Nao versionar `node_modules/`; versionar `package.json` e o arquivo de lock.
- Padronize a versao do Node.js usada pelo time.
- Evite tratar Node.js como solucao universal: tarefas pesadas de CPU podem exigir outra estrategia.

## Erros comuns
- Dizer que Node.js e uma linguagem de programacao.
- Confundir runtime, framework e biblioteca.
- Criar projeto sem entender o papel de `package.json`.
- Instalar pacotes sem avaliar necessidade real.
- Misturar dependencias, configuracoes e codigo de aplicacao sem organizacao.

## Resposta curta para entrevista
Node.js e um runtime JavaScript baseado no V8 que permite executar JavaScript fora do navegador. Ele e muito usado no backend para construir APIs e servicos orientados a I/O, aproveitando um ecossistema grande de pacotes gerenciados por ferramentas como npm e Yarn.

## Mini exercicio
Crie um projeto vazio com `npm init`, adicione um script `dev` e explique:
1. Qual a funcao do `package.json`?
2. O que fica em `node_modules`?
3. Quando vale usar uma dependencia externa em vez de codigo proprio?

## Checklist
- [ ] Sei explicar o que e Node.js em uma resposta curta.
- [ ] Sei diferenciar runtime, framework e biblioteca.
- [ ] Sei descrever o papel de npm, Yarn, `package.json` e `node_modules`.
- [ ] Sei citar ao menos dois cenarios comuns de uso de Node.js.
- [ ] Sei apontar cuidados ao escolher dependencias.

## Perguntas de revisao
1. Por que Node.js se tornou popular no backend?
2. Qual a diferenca entre npm e Yarn?
3. O que acontece quando uma dependencia e instalada no projeto?
4. Em que tipo de sistema Node.js costuma entregar mais valor?
5. Por que `package.json` e importante para uma aplicacao Node.js?
