# MySQL e Configuracao Inicial

## Objetivo
Revisar o papel do MySQL em aplicacoes backend, suas caracteristicas principais, motivos de uso no treinamento e uma configuracao inicial com MySQL Server e Workbench.

## Conceitos-chave
- MySQL e um banco de dados relacional mantido pela Oracle.
- Possui edicoes pagas e uma edicao gratuita chamada Community.
- E muito usado em sistemas web, APIs e aplicacoes corporativas.
- Pode ser acessado diretamente com SQL ou por meio de ORMs, como Sequelize.

## O que e MySQL
MySQL e um sistema gerenciador de banco de dados relacional. Ele organiza dados em tabelas, usa SQL como linguagem principal e permite criar estruturas como bancos, tabelas, colunas, indices, relacionamentos e restricoes.

E uma tecnologia popular no backend porque combina maturidade, desempenho, boa documentacao e compatibilidade com varias linguagens e frameworks.

## Caracteristicas importantes
- Versatilidade: pode ser usado em Windows, Linux e macOS.
- Compatibilidade: integra com linguagens como JavaScript, PHP, Python, Java e outras.
- Escalabilidade: atende desde projetos pequenos ate sistemas com grande volume de dados.
- Seguranca: oferece controle de usuarios, permissoes, criptografia e auditoria.
- Codigo aberto: a edicao Community e gratuita para uso e distribuicao.
- Popularidade: e usado em empresas e produtos de grande escala.

## Por que usar neste treinamento
Neste material, o MySQL aparece como base para consolidar SQL e persistencia de dados em APIs backend.

Ele e especialmente util porque:
- Permite praticar comandos SQL reais.
- Ajuda a entender modelagem relacional.
- E comum em vagas backend.
- Integra bem com Node.js.
- Pode ser usado com ORMs como Sequelize, reduzindo repeticao de SQL em operacoes comuns.

## MySQL Server, Workbench e Router
- MySQL Server: servico responsavel por armazenar e gerenciar os dados.
- MySQL Workbench: ferramenta grafica para administrar conexoes, bancos, tabelas, usuarios, consultas e importacoes.
- MySQL Router: middleware para roteamento entre aplicacoes e instancias MySQL. Em estudos iniciais, normalmente nao precisa ser configurado.

## Instalacao no Windows: fluxo recomendado
Durante a instalacao pelo MySQL Installer, mantenha uma configuracao simples para estudo:

1. Instale o MySQL Server e o MySQL Workbench.
2. Mantenha o tipo de configuracao padrao quando estiver apenas estudando localmente.
3. Use a autenticacao forte recomendada pelo instalador.
4. Crie uma senha para o usuario `root` e guarde com cuidado.
5. Mantenha o servico com nome padrao, como `MySQL80`, se fizer sentido para sua versao.
6. Ative a inicializacao do MySQL junto com o sistema, se quiser que o banco fique disponivel automaticamente.
7. Ao final, teste a conexao com o usuario `root` e a senha criada.

## Cuidados com a senha root
O usuario `root` tem permissao ampla sobre o banco. Em ambiente local de estudo ele e comum, mas em projetos reais e importante criar usuarios especificos com permissoes limitadas.

Boas praticas:
- Nao colocar senha diretamente no codigo.
- Usar variaveis de ambiente.
- Nao versionar arquivos `.env` com credenciais reais.
- Criar usuario de aplicacao com permissoes apenas no banco necessario.

## Validando a conexao no Workbench
Depois da instalacao:

1. Abra o MySQL Workbench.
2. Localize a conexao local, geralmente chamada `MySQL80` ou similar.
3. Informe a senha criada durante a instalacao.
4. Confirme se a conexao abre corretamente.
5. Acesse a aba `Schemas` para visualizar os bancos existentes.

## Criando o banco do treinamento
No editor SQL do Workbench, execute:

```sql
CREATE DATABASE treinamento_node;
```

Depois atualize a lista de schemas para visualizar o novo banco.

Uma variacao mais defensiva para evitar erro caso o banco ja exista:

```sql
CREATE DATABASE IF NOT EXISTS treinamento_node;
```

## Conferindo bancos existentes
Use:

```sql
SHOW DATABASES;
```

Para selecionar o banco:

```sql
USE treinamento_node;
```

## Integracao futura com Node.js
Em uma API Node.js, a conexao com MySQL normalmente usa bibliotecas como:
- `mysql2`, para conexao direta.
- `sequelize`, para ORM.
- `knex`, para query builder.

Exemplo de variaveis comuns em `.env`:

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=treinamento_node
DB_USER=root
DB_PASSWORD=sua_senha
```

## Cuidados praticos
- Verifique se o servico MySQL esta em execucao antes de testar a API.
- Confira porta, usuario, senha e nome do banco quando a conexao falhar.
- Evite usar usuario `root` em aplicacoes reais.
- Mantenha scripts SQL importantes versionados no projeto.
- Use migrations quando o projeto crescer.

## Erros comuns
- Esquecer a senha criada na instalacao.
- Criar o banco com nome diferente do configurado na aplicacao.
- Confundir MySQL Server com MySQL Workbench.
- Achar que Workbench e o banco; ele e apenas uma ferramenta grafica.
- Configurar credenciais diretamente no codigo.

## Resposta curta para entrevista
MySQL e um banco de dados relacional muito usado em aplicacoes backend. Ele armazena dados em tabelas, usa SQL e pode ser integrado a APIs Node.js diretamente por bibliotecas como `mysql2` ou por ORMs como Sequelize.

## Mini exercicio
No Workbench, crie o banco `treinamento_node`, selecione esse banco e execute `SHOW DATABASES`. Depois explique:
1. Qual a diferenca entre MySQL Server e Workbench?
2. Por que a senha do banco nao deve ficar no codigo?
3. Quando usar SQL direto e quando considerar um ORM?

## Checklist
- [ ] Sei explicar o que e MySQL.
- [ ] Sei diferenciar MySQL Server de MySQL Workbench.
- [ ] Sei criar um banco com `CREATE DATABASE`.
- [ ] Sei explicar por que usar variaveis de ambiente para credenciais.
- [ ] Sei citar como MySQL pode se integrar com Node.js.

## Perguntas de revisao
1. Por que MySQL e comum em projetos backend?
2. Quais caracteristicas tornam o MySQL uma boa escolha para estudo?
3. Para que serve o Workbench?
4. O que significa criar um schema ou banco de dados?
5. Como uma API Node.js pode se conectar ao MySQL?
