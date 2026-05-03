# CORS

## Objetivo
Entender o que e CORS, por que o navegador bloqueia certas requisicoes entre origens diferentes e como configurar isso de forma segura em APIs Node.js.

## Conceitos-chave
- CORS significa Cross-Origin Resource Sharing.
- Ele e um mecanismo de seguranca aplicado principalmente por navegadores.
- O navegador compara a origem da pagina com a origem do recurso requisitado.
- O servidor precisa responder com cabecalhos adequados para liberar o acesso entre origens.

## O que e CORS
CORS e a politica que controla quando uma aplicacao web pode acessar recursos hospedados em outra origem. Origem aqui normalmente envolve combinacao de protocolo, dominio e porta.

Exemplo pratico:
- Frontend em `http://localhost:5500`
- API em `http://localhost:3000`

Mesmo rodando na mesma maquina, essas origens sao diferentes por causa da porta. Nesse caso, o navegador pode bloquear a chamada se a API nao autorizar explicitamente esse acesso.

## Como ocorre
Quando o navegador faz uma requisicao para outra origem, ele envia o cabecalho `Origin` informando de onde a chamada saiu.

O servidor pode responder com cabecalhos como:
- `Access-Control-Allow-Origin`
- `Access-Control-Allow-Methods`
- `Access-Control-Allow-Headers`

Se a resposta nao autorizar a origem, o navegador bloqueia o uso do recurso pela pagina, mesmo que o servidor tenha tecnicamente respondido.

## Por que CORS e necessario
Sem esse controle, uma pagina aberta no navegador poderia tentar acessar APIs e recursos de outros dominos livremente em nome do usuario. Isso aumentaria o risco de abuso, exposicao de dados e chamadas indevidas a sistemas autenticados.

CORS existe para limitar esse acesso e obrigar o servidor a declarar explicitamente quais origens sao permitidas.

## Onde o problema aparece mais
- Frontend e backend rodando em portas diferentes no ambiente local.
- Aplicacoes SPA consumindo APIs externas.
- Painel administrativo hospedado em um dominio e API em outro.
- Integracoes browser-to-API em ambiente de homologacao e producao.

## CORS no Express
Em APIs Node.js com Express, o caso mais comum e usar o middleware `cors`.

Exemplo simples:

```js
const express = require('express');
const cors = require('cors');

const app = express();

app.use(cors({
	origin: 'http://localhost:5500'
}));

app.get('/api/dados', (req, res) => {
	res.json({ mensagem: 'CORS liberado com sucesso' });
});
```

## Exemplo pratico de teste
Imagine um HTML no navegador fazendo:

```js
fetch('http://localhost:3000/api/dados')
	.then(response => response.json())
	.then(data => console.log(data))
	.catch(error => console.error(error));
```

Sem configuracao adequada, o navegador pode bloquear a leitura da resposta. Com CORS configurado corretamente na API, a chamada passa a funcionar.

## Cuidados praticos
- Nao liberar `origin: '*'` sem entender a exposicao do endpoint.
- Restringir origens em ambientes reais sempre que possivel.
- Revisar metodos e headers permitidos.
- Lembrar que CORS e defesa do navegador, nao substitui autenticacao e autorizacao.
- Evitar tratar erro de CORS como se fosse apenas erro de rede sem investigar cabecalhos.

## Erros comuns
- Achar que CORS e erro do Express, quando o bloqueio e do navegador.
- Confundir falha de CORS com API fora do ar.
- Liberar todas as origens em producao por conveniencia.
- Esquecer que Postman e backend-to-backend nao seguem a mesma politica do navegador.
- Tentar resolver CORS apenas no frontend sem configurar a API.

## Resposta curta para entrevista
CORS e um mecanismo de seguranca do navegador que controla requisicoes entre origens diferentes. Para permitir acesso cross-origin, o servidor precisa responder com cabecalhos apropriados, como `Access-Control-Allow-Origin`, e em Express isso geralmente e feito com o middleware `cors`.

## Mini exercicio
Considere um frontend em `http://localhost:5500` e uma API em `http://localhost:3000`.
1. Por que o navegador pode bloquear a chamada?
2. Qual cabecalho o navegador envia para identificar a origem?
3. Como voce configuraria o Express para liberar apenas essa origem?

## Checklist
- [ ] Sei explicar o que significa origem em CORS.
- [ ] Sei dizer por que o navegador bloqueia chamadas cross-origin.
- [ ] Sei configurar CORS basico em Express.
- [ ] Sei explicar por que `origin: '*'` exige cuidado.
- [ ] Sei diferenciar problema de CORS de indisponibilidade da API.

## Perguntas de revisao
1. O que faz duas requisicoes serem consideradas de origens diferentes?
2. Qual o papel do cabecalho `Origin`?
3. Quando o servidor precisa responder com `Access-Control-Allow-Origin`?
4. Por que CORS nao substitui autenticacao?
5. Qual o risco de liberar qualquer origem em producao?