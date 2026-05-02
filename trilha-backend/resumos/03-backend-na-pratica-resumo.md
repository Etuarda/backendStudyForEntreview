# Resumo - Modulo 03 Backend na pratica

## Essencia do modulo
- API precisa ser previsivel e consistente.
- Validacao e erros devem ter padrao unico.
- JWT exige fluxo seguro (access curto + refresh controlado).
- Versionamento evita quebra de clientes.

## Pilares praticos
- Contrato: OpenAPI e padrao de resposta.
- Erros: code, message, details, traceId.
- JWT: HTTPS, expiracao curta, rotacao e revogacao.
- Versionamento: convivencia de versoes + deprecacao comunicada.

## Erros comuns
- Salvar token em local inseguro sem avaliar risco.
- Retornar 500 para erro de negocio.
- Fazer breaking change sem janela de migracao.

## Pitch de 30 segundos
"Na pratica eu padronizo design de API, tratamento de erro e autenticacao JWT com foco em seguranca e operacao. Para evolucao, uso versionamento com estrategia de deprecacao para nao quebrar clientes."

## Perguntas rapidas
1. Diferenca entre access e refresh token?
2. Quando usar 422 em vez de 400?
3. O que caracteriza breaking change?
