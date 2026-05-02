# Design de API

## Principios
- Consistencia de naming e contratos.
- Simplicidade no payload.
- Evolucao sem quebrar clientes.

## Visao didatica
Bom design de API reduz retrabalho em cliente, acelera integracao e diminui bugs por ambiguidade.
Uma API previsivel e tao importante quanto uma API rapida.

## Boas praticas
- Use padrao para paginação, filtro e ordenacao.
- Defina formato unico de erro.
- Documente com OpenAPI.
- Pense em idempotencia e concorrencia.

## Convencoes recomendadas
- Recursos no plural: /users, /orders.
- Consistencia de campos: createdAt, updatedAt.
- Paginacao clara: page, pageSize, total.
- Filtros nomeados: status=PAID, createdFrom=2026-05-01.

## Concorrencia e idempotencia
- Use chave de idempotencia em operacoes sensiveis (pagamento, criacao critica).
- Em updates concorrentes, considere ETag/If-Match ou versao de registro.

## Exemplo de convencoes
- GET /users
- GET /users/{id}
- POST /users
- PATCH /users/{id}
- DELETE /users/{id}

## Exemplo de resposta paginada
```json
{
	"items": [{ "id": "u_1", "name": "Ana" }],
	"page": 1,
	"pageSize": 20,
	"total": 134
}
```

## Erros comuns
- Endpoint com comportamento diferente para mesmos parametros.
- Falta de padrao de erro entre equipes.
- Contrato nao versionado/documentado.

## Mini exercicio
Modele os endpoints de orders com:
1. listagem paginada
2. criacao
3. cancelamento
4. consulta por id

## Checklist
- [ ] API tem padrao unico para respostas.
- [ ] Contrato esta documentado e versionado.
- [ ] Casos de erro estao mapeados.
- [ ] Estrategia de idempotencia definida para operacoes criticas.

## Perguntas de revisao
1. Qual o impacto de uma API inconsistente para o time cliente?
2. Quando usar chave de idempotencia?
3. Por que OpenAPI acelera manutencao?
