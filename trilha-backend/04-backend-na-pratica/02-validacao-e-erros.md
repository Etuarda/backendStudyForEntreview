# Validacao e tratamento de erros

## Validacao
- Valide no limite da aplicacao (entrada).
- Revalide regras criticas no dominio.
- Nunca confie em dados do cliente.

## Por que validacao importa
- Evita que informacoes invalidas ou inesperadas entrem no sistema.
- Previne erro que pode quebrar a aplicacao em ponto mais caro do fluxo.
- Aumenta integridade e confiabilidade dos dados persistidos.
- Reduz superficie para abuso, manipulacao de request e ataques simples.

## O que e erro de validacao
Erro de validacao acontece quando o dado recebido nao atende ao formato, tipo, intervalo ou obrigatoriedade esperada.

Exemplos comuns:
- email invalido
- campo obrigatorio ausente
- numero fora de faixa
- payload com tipo diferente do esperado

## Camadas de validacao
- Entrada: tipos, formato, campos obrigatorios.
- Dominio: regra de negocio (limites, estados, permissao).
- Persistencia: integridade (unique, fk, not null).

Se cada camada fizer sua parte, erros ficam previsiveis e seguros.

## Bibliotecas comuns em Node.js
- `zod`: esquema enxuto e forte integracao com TypeScript.
- `joi`: muito usado para validar objetos com schema claro.
- `express-validator`: integrado ao fluxo de middlewares do Express.

## Exemplo com Joi
Fluxo simples:
1. definir schema do objeto valido
2. executar a validacao
3. retornar erro claro se o payload nao atender ao schema

Exemplo:

```js
const Joi = require('joi');

const userSchema = Joi.object({
	name: Joi.string().min(3).required(),
	email: Joi.string().email().required(),
	age: Joi.number().integer().min(0).max(120)
});

function validateUser(payload) {
	return userSchema.validate(payload, { abortEarly: false });
}
```

## Erros
- 400: formato invalido.
- 401/403: autenticacao/autorizacao.
- 404: recurso nao encontrado.
- 409: conflito de estado.
- 422: regra de negocio invalida.
- 500: erro inesperado.

## Taxonomia recomendada de erro
- VALIDATION_ERROR
- UNAUTHORIZED
- FORBIDDEN
- RESOURCE_NOT_FOUND
- CONFLICT
- BUSINESS_RULE_VIOLATION
- INTERNAL_ERROR

## Estrutura sugerida de erro
- code
- message
- details
- traceId

## Exemplo
```json
{
	"code": "BUSINESS_RULE_VIOLATION",
	"message": "Pedido ja foi cancelado",
	"details": {
		"orderId": "ord_123"
	},
	"traceId": "a8f2c10d"
}
```

## Fluxo de tratamento
1. Validar entrada no controller/middleware.
2. Executar regra no use case/servico.
3. Mapear excecoes de dominio para status code correto.
4. Logar erro com contexto tecnico.
5. Retornar mensagem segura para cliente.

## Impacto em seguranca
Validacao tambem ajuda a reduzir risco tecnico, porque barra dados fora do esperado antes de chegarem em SQL, HTML renderizado ou regras sensiveis.

Exemplos de reducao de risco:
- SQL injection por entrada malformada
- XSS via conteudo inseguro
- manipulacao de request com campos adulterados

## Boas praticas
- Sempre validar antes de usar ou persistir o dado.
- Retornar mensagem objetiva e chave de erro clara.
- Escolher biblioteca coerente com o estilo do projeto.
- Nao confiar apenas na validacao do frontend.
- Separar erro de validacao de erro inesperado de servidor.

## Observabilidade minima
- TraceId por requisicao.
- Log estruturado com rota, userId, statusCode e tempo.
- Alerta para pico de 5xx e erros de autenticacao.

## Anti padroes
- Throw genérico sem code de dominio.
- Vazar stack trace no response.
- Tratar tudo como 500.
- Validar apenas no frontend e assumir que backend esta protegido.
- Parar na primeira falha sem clareza quando varias entradas invalidas podem ser reportadas juntas.

## Checklist
- [ ] Nao existem stack traces em resposta publica.
- [ ] Erros de dominio sao previsiveis e testados.
- [ ] Logs possuem contexto para depuracao.
- [ ] Existe tabela de mapeamento erro -> status code.
- [ ] Existe validacao explicita para payload, params ou query quando necessario.

## Perguntas de revisao
1. Por que 422 pode ser melhor que 400 em regra de negocio?
2. Qual informacao de erro deve ficar so no log interno?
3. Como garantir rastreabilidade de um erro em producao?
4. Como validacao ajuda tambem na seguranca da API?
