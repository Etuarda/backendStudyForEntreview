# Resumo - Modulo 03 Backend na pratica

## Essencia do modulo
- API precisa ser previsivel e consistente.
- Validacao e erros devem ter padrao unico.
- Validacao forte reduz inconsistencias e ajuda na seguranca da API.
- WebSocket habilita comunicacao em tempo real quando request-response nao basta.
- JWT exige fluxo seguro (access curto + refresh controlado).
- JWT e token assinado, nao formato para guardar dados sensiveis.
- Versionamento evita quebra de clientes.

## Pilares praticos
- Contrato: OpenAPI e padrao de resposta.
- Erros: code, message, details, traceId.
- Validacao: schema claro, erro objetivo e revalidacao de regra critica.
- Tempo real: usar WebSocket quando evento precisa chegar sem polling agressivo.
- JWT: HTTPS, expiracao curta, rotacao e revogacao.
- JWT: payload pequeno, claims objetivas e segredo fora do codigo.
- Versionamento: convivencia de versoes + deprecacao comunicada.

## Erros comuns
- Validar so no frontend.
- Escolher WebSocket para problema que poderia ser resolvido com HTTP simples.
- Salvar token em local inseguro sem avaliar risco.
- Colocar informacao sensivel no payload do JWT.
- Retornar 500 para erro de negocio.
- Fazer breaking change sem janela de migracao.

## Pitch de 30 segundos
"Na pratica eu padronizo design de API, validacao de entrada, tratamento de erro e autenticacao JWT com foco em robustez e seguranca. Quando o problema exige atualizacao em tempo real, avalio WebSocket com criterio de custo operacional. Para evolucao, uso versionamento com estrategia de deprecacao para nao quebrar clientes."

## Perguntas rapidas
1. Quando usar 422 em vez de 400?
2. Como validacao ajuda tambem na seguranca?
3. Quando WebSocket vale mais do que polling?
4. Diferenca entre access e refresh token?
5. O que caracteriza breaking change?
