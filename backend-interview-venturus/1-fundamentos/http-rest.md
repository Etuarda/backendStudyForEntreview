# HTTP e REST

## Conceitos-chave
- HTTP e um protocolo stateless de requisicao e resposta.
- REST e um estilo arquitetural para recursos e operacoes.
- URI identifica recursos; metodos HTTP representam intencao.

## Ciclo request-response (visao pratica)
1. Cliente envia request (metodo, URL, headers, body).
2. Servidor valida entrada e autenticacao.
3. Servidor executa regra de negocio.
4. Servidor responde com status code + payload.

Se esse fluxo estiver consistente em toda API, clientes conseguem integrar com menos erro.

## Metodos principais
- GET: leitura sem efeito colateral.
- POST: criacao de recurso.
- PUT: substituicao completa.
- PATCH: atualizacao parcial.
- DELETE: remocao.

## Status codes essenciais
- 2xx: sucesso (200, 201, 204).
- 4xx: erro do cliente (400, 401, 403, 404, 409, 422).
- 5xx: erro do servidor (500, 502, 503).

## Semantica importante para entrevista
- 200: sucesso com corpo de resposta.
- 201: recurso criado (ideal com Location).
- 204: sucesso sem corpo.
- 400: request mal formado (sintaxe/formato).
- 422: request bem formado, mas invalido para regra de negocio.
- 409: conflito de estado (duplicidade, versao concorrente).

## Boas praticas
- Use recursos no plural (ex: /users).
- Garanta idempotencia em PUT e DELETE.
- Retorne erros com formato consistente.
- Evite vazar detalhes internos em mensagens.

## Anti padroes comuns
- URLs com verbo: /createUser, /deleteOrder.
- Misturar padroes de resposta entre endpoints.
- Retornar 200 para qualquer erro de negocio.
- Expor stack trace em ambiente publico.

## Exemplo de erro padronizado
```json
{
	"code": "USER_EMAIL_ALREADY_EXISTS",
	"message": "Email ja cadastrado",
	"details": {
		"field": "email"
	},
	"traceId": "f5e3a9c7"
}
```

## Mini exercicio
Defina os endpoints de um recurso orders e escolha status codes para:
1. Criar pedido com sucesso.
2. Pedido nao encontrado.
3. Atualizacao com versao desatualizada.

## Checklist
- [ ] Sei diferenciar PUT e PATCH.
- [ ] Sei escolher status code adequado.
- [ ] Sei definir uma rota REST sem verbos na URL.
- [ ] Sei explicar quando retornar 409 vs 422.

## Perguntas de revisao
1. Quando usar 400 vs 422?
2. O que torna uma operacao idempotente?
3. Por que REST nao e igual a HTTP puro?
4. Quando um endpoint deve responder 204?
