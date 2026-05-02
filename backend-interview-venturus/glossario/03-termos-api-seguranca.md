# Glossario - API e seguranca

## JWT
JSON Web Token. Token assinado que carrega claims para autenticacao/autorizacao.

## Claim
Informacao dentro do token (sub, exp, iat, aud, iss etc).

## Access token
Token de vida curta usado nas chamadas da API.

## Refresh token
Token de vida longa usado para renovar access token.

## Bearer token
Tipo de autenticacao em que quem possui o token consegue acessar o recurso.

## AuthN
Autenticacao. Validar quem e o usuario.

## AuthZ
Autorizacao. Validar o que o usuario pode fazer.

## OAuth2
Framework de autorizacao amplamente usado para delegacao de acesso.

## OpenID Connect
Camada de identidade sobre OAuth2.

## HTTPS
HTTP com criptografia TLS para proteger trafego.

## CORS
Politica de compartilhamento de recursos entre origens no navegador.

## OWASP API Top 10
Lista dos riscos de seguranca mais comuns em APIs.

## BOLA
Broken Object Level Authorization. Acesso indevido a recurso de outro usuario.

## SQL injection
Ataque que injeta comandos SQL maliciosos por entrada nao tratada.

## Rate limit
Limite de chamadas por periodo para proteger a API.

## WAF
Firewall de aplicacao web com regras de protecao de trafego.

## Secret
Credencial sensivel (chave, token, senha) que nao deve ir para o codigo.

## Rotacao de segredo
Troca periodica de credenciais para reduzir impacto de vazamento.

## Revogacao de token
Invalidar token antes da expiracao natural.

## Principle of least privilege
Conceder apenas o minimo acesso necessario para cada identidade.
