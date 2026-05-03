# Consumo de APIs

## Objetivo
Entender como consumir APIs locais e externas em Node.js, quais metodos HTTP aparecem com mais frequencia e como usar clientes HTTP como fetch e axios de forma clara.

## Conceitos-chave
- Consumir API e enviar requisicoes para outro servico e interpretar a resposta.
- GET, POST, PUT, PATCH e DELETE representam intencoes diferentes na comunicacao HTTP.
- Node.js pode usar clientes HTTP nativos ou bibliotecas para integrar com APIs externas.
- Ler status code, headers e payload e tao importante quanto disparar a requisicao.

## O que significa consumir uma API
Consumir uma API e usar um sistema externo ou local a partir do seu codigo para buscar dados, enviar informacoes ou acionar operacoes.

Na pratica, isso aparece quando sua aplicacao:
- consulta um servico de CEP
- envia dados para gateway de pagamento
- busca informacoes de outro microsservico
- chama a propria API local durante testes ou integracoes

## Requisicao e resposta
Uma requisicao HTTP e um pedido feito pelo cliente para o servidor. A resposta traz o resultado do processamento.

Ao consumir APIs, voce normalmente precisa observar:
- metodo HTTP usado
- URL do endpoint
- headers enviados
- body, quando existir
- status code retornado
- payload da resposta

## Metodos HTTP mais comuns
- `GET`: buscar dados
- `POST`: enviar dados para criacao ou processamento
- `PUT`: atualizar recurso por substituicao
- `PATCH`: atualizar parcialmente
- `DELETE`: remover recurso

Entender esses metodos ajuda a integrar melhor e interpretar a intencao do endpoint antes mesmo de ler toda a documentacao.

## Opcoes comuns no Node.js

### Modulos nativos
Node.js oferece recursos nativos como `http` e `https`. Eles resolvem o basico, mas costumam exigir mais codigo manual.

### Fetch API
O `fetch` se tornou uma forma muito familiar de fazer requisicoes, principalmente para quem ja trabalhou no navegador.

Exemplo simples:

```js
const response = await fetch('https://api.exemplo.com/users');
const data = await response.json();

console.log(response.status);
console.log(data);
```

### Axios
`axios` e muito usado por oferecer API simples, configuracao centralizada e tratamento pratico de request e response.

Exemplo simples:

```js
const axios = require('axios');

const response = await axios.get('https://api.exemplo.com/users');

console.log(response.status);
console.log(response.data);
```

### Outras opcoes
- `node-fetch`
- `got`
- bibliotecas legadas como `request`

O ponto principal nao e decorar todas, e sim entender o fluxo de requisicao, resposta, timeout e tratamento de erro.

## Exemplo com API local
Imagine uma API rodando em `http://localhost:3000` com endpoint `GET /users`.

```js
const response = await fetch('http://localhost:3000/users');

if (!response.ok) {
	throw new Error(`Falha HTTP: ${response.status}`);
}

const users = await response.json();
console.log(users);
```

Esse fluxo ja mostra um ponto importante: receber resposta nao significa sucesso automatico. E preciso ler o status code antes de assumir que a operacao deu certo.

## Exemplo com envio de dados

```js
const response = await fetch('http://localhost:3000/users', {
	method: 'POST',
	headers: {
		'Content-Type': 'application/json'
	},
	body: JSON.stringify({ name: 'Ana', email: 'ana@email.com' })
});

const data = await response.json();
console.log(data);
```

Aqui entram tres cuidados basicos:
- escolher metodo correto
- enviar header coerente com o body
- tratar sucesso e erro com base no status retornado

## Erros e cuidados praticos
- Nao assumir que toda resposta 200 carrega o payload esperado.
- Tratar timeout, indisponibilidade e erro de rede.
- Validar formato do dado recebido antes de usar.
- Evitar espalhar chamadas HTTP sem camada de organizacao quando o projeto cresce.
- Diferenciar erro de transporte, erro HTTP e erro de negocio.

## Quando esse tema importa em entrevista
- Quando voce integra APIs de terceiros.
- Quando o sistema depende de servicos externos para enriquecer dados.
- Quando querem avaliar se voce sabe consumir API alem de apenas construir endpoints.

## Resposta curta para entrevista
Consumir API em Node.js e enviar requisicoes HTTP para outro servico, interpretar status, headers e payload e tratar falhas de rede ou negocio. Ferramentas comuns para isso sao fetch e axios, mas o ponto central e entender o contrato da API e o tratamento de erros.

## Mini exercicio
Considere um endpoint `POST /auth/login`.
1. Qual metodo HTTP voce usaria?
2. Que header e body fariam sentido nesse envio?
3. Como voce diferenciaria credencial invalida de falha de rede?

## Checklist
- [ ] Sei explicar o que significa consumir uma API.
- [ ] Sei escolher entre GET, POST, PUT, PATCH e DELETE em um caso simples.
- [ ] Sei usar fetch ou axios para fazer uma chamada basica.
- [ ] Sei verificar status code antes de confiar no payload.
- [ ] Sei diferenciar erro HTTP, erro de rede e erro de negocio.

## Perguntas de revisao
1. O que uma requisicao HTTP precisa carregar para chamar uma API corretamente?
2. Quando `GET` e `POST` deixam de ser intercambiaveis?
3. Por que o status code sozinho nem sempre basta para interpretar a resposta?
4. Quando fetch e suficiente e quando uma biblioteca como axios pode ajudar?
5. Como voce organizaria chamadas para APIs externas em um projeto maior?