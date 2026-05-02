# Validacao e tratamento de erros

## Validacao
- Valide no limite da aplicacao (entrada).
- Revalide regras criticas no dominio.
- Nunca confie em dados do cliente.

## Camadas de validacao
- Entrada: tipos, formato, campos obrigatorios.
- Dominio: regra de negocio (limites, estados, permissao).
- Persistencia: integridade (unique, fk, not null).

Se cada camada fizer sua parte, erros ficam previsiveis e seguros.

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

## Observabilidade minima
- TraceId por requisicao.
- Log estruturado com rota, userId, statusCode e tempo.
- Alerta para pico de 5xx e erros de autenticacao.

## Anti padroes
- Throw genérico sem code de dominio.
- Vazar stack trace no response.
- Tratar tudo como 500.

## Checklist
- [ ] Nao existem stack traces em resposta publica.
- [ ] Erros de dominio sao previsiveis e testados.
- [ ] Logs possuem contexto para depuracao.
- [ ] Existe tabela de mapeamento erro -> status code.

## Perguntas de revisao
1. Por que 422 pode ser melhor que 400 em regra de negocio?
2. Qual informacao de erro deve ficar so no log interno?
3. Como garantir rastreabilidade de um erro em producao?
