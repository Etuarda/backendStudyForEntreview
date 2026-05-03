# Glossario - API e seguranca

## JWT
JSON Web Token. Token assinado que carrega claims para autenticacao/autorizacao.

## Claim
Informacao dentro do token (sub, exp, iat, aud, iss etc).

## Payload
Parte do JWT que carrega as claims do token.

## Signature
Assinatura que protege a integridade do JWT e ajuda a validar autenticidade.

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

## RBAC
Role-Based Access Control. Permissao baseada em papel ou perfil.

## ABAC
Attribute-Based Access Control. Permissao baseada em atributos do usuario, recurso ou contexto.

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

## Sanitizacao de entrada
Tratamento de dados recebidos para reduzir risco de injecao, formato invalido e conteudo malicioso.

## Joi
Biblioteca popular para validacao de objetos por schema em Node.js.

## Zod
Biblioteca de validacao com API enxuta e boa integracao com TypeScript.

## Express-validator
Conjunto de middlewares para validar request no ecossistema Express.

## XSS
Cross-Site Scripting. Ataque em que conteudo malicioso e interpretado no navegador.

## CSP
Content Security Policy. Conjunto de regras enviado por cabecalho HTTP para reduzir risco de XSS.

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

## WebSocket
Protocolo de comunicacao bidirecional em tempo real com conexao persistente.

## Socket.IO
Biblioteca comum do ecossistema Node.js para implementar comunicacao em tempo real baseada em eventos.

## Polling
Estrategia em que o cliente consulta o servidor repetidamente para descobrir se houve mudanca.
