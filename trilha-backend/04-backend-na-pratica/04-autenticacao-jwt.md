# Autenticacao com JWT

## O que e JWT
JWT (JSON Web Token) e um formato de token para transportar informacoes (claims) entre cliente e servidor.

Pontos importantes:
- JWT foi padronizado pela IETF na RFC 7519.
- O token e assinado para garantir integridade (nao foi alterado).
- JWT nao e criptografia por padrao; o conteudo pode ser lido se alguem capturar o token.
- Por isso, dados sensiveis nao devem ir no payload.

## Estrutura do token
Um JWT tem 3 partes separadas por ponto:
- Header: algoritmo e tipo do token.
- Payload: claims (dados como sub, role, exp).
- Signature: assinatura para validar autenticidade.

Formato:
header.payload.signature

## Claims mais comuns
- sub: identificador do usuario.
- exp: data de expiracao.
- iat: data de emissao.
- iss: emissor do token.
- aud: publico esperado do token.
- jti: identificador unico do token (util para revogacao).

## Cuidados com payload
- Nao colocar senha, CPF, dados bancarios ou segredo operacional dentro do token.
- Payload de JWT e codificado para transporte, nao criptografado por padrao.
- Preferir claims pequenas e objetivas para reduzir exposicao e facilitar validacao.

## Access token vs Refresh token
### Access token
- Vida curta (exemplo: 5 a 15 minutos).
- Vai em cada requisicao autenticada.
- Se vazar, o impacto e limitado pelo tempo curto.

### Refresh token
- Vida longa (exemplo: dias ou semanas).
- Usado apenas para obter novo access token.
- Exige controle forte de revogacao e rotacao.

## Fluxo didatico de autenticacao
1. Cliente envia credenciais para endpoint de login.
2. Servidor valida usuario e senha.
3. Servidor emite:
	- access token curto
	- refresh token longo
4. Cliente chama APIs protegidas com:
	- Authorization: Bearer <access_token>
5. Quando access token expira, cliente chama endpoint de refresh.
6. Servidor valida refresh token e retorna novo par de tokens (rotacao recomendada).
7. No logout, refresh token e invalidado.

## Onde guardar tokens
### Backend
- Secret/chave privada em cofre seguro (vault, secret manager).
- Nunca versionar secret no codigo.

### Cliente
- Access token: manter em memoria quando possivel.
- Refresh token: preferir cookie HttpOnly + Secure + SameSite.

Observacao:
- Armazenar token em localStorage aumenta risco em ataques XSS.

## Boas praticas de seguranca
- Use HTTPS sempre.
- Defina expiracao curta para access token.
- Implemente rotacao de refresh token.
- Revogue tokens comprometidos (lista de bloqueio por jti ou versao de sessao).
- Valide assinatura, exp, iss e aud.
- Evite algoritmo none e force algoritmos permitidos.
- Nao inclua senha, CPF, email sensivel ou dados bancarios no payload.

## Erros comuns em entrevistas e projetos
- Confundir assinatura com criptografia.
- Criar access token com expiracao muito longa.
- Nao invalidar refresh token apos uso.
- Nao ter estrategia de logout no servidor.
- Retornar mensagens de erro que vazam detalhes internos.

## Exemplo de resposta de login
```json
{
  "accessToken": "<jwt_curto>",
  "refreshToken": "<jwt_longo>",
  "tokenType": "Bearer",
  "expiresIn": 900
}
```

## Checklist
- [ ] Tokens possuem exp, iat e issuer/audience quando aplicavel.
- [ ] Access token tem expiracao curta.
- [ ] Rotacao de refresh token implementada.
- [ ] Politica de logout e revogacao definida.
- [ ] Segredos armazenados fora do codigo.
- [ ] Endpoint de refresh possui limite de tentativa e monitoramento.

## Perguntas de revisao
1. Por que JWT nao deve carregar dados sensiveis?
2. Qual diferenca de papel entre access token e refresh token?
3. Por que rotacao de refresh token reduz risco?
4. Como implementar logout seguro em arquitetura stateless?
