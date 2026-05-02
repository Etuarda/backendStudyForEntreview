# Riscos comuns em API

## Principais riscos
- Falta de autenticacao/autorizacao robusta.
- SQL injection e input mal validado.
- Exposicao de dados sensiveis.
- Rate limit ausente.
- Logs sem mascaramento de dados.

## Riscos adicionais frequentes
- Broken object level authorization (BOLA).
- Excessive data exposure em responses.
- Falta de expiracao/rotacao de tokens.
- Configuracao insegura de CORS.

## Mitigacoes
- Validacao e sanitizacao de entrada.
- Queries parametrizadas.
- Princpio do menor privilegio.
- Rate limiting e WAF quando necessario.
- Segredos em cofre seguro e rotacao.

## Mapa rapido de risco -> controle
- BOLA -> validacao de ownership por recurso.
- Excessive data exposure -> DTO de resposta com allowlist de campos.
- SQL injection -> prepared statements + validacao de entrada.
- Token comprometido -> expiracao curta + revogacao + rotacao.
- Brute force -> rate limit + lockout progressivo + captcha quando aplicavel.

## Controles minimos por camada
- Aplicacao: authn/authz, validacao, limitacao de taxa.
- Dados: criptografia em repouso e backups.
- Infra: TLS, firewall, segregacao de rede.
- Operacao: rotacao de segredo e auditoria.

## Observabilidade de seguranca
- TraceId por requisicao.
- Alertas de picos de erro 401/403/429.
- Auditoria de acoes sensiveis.

## Exemplo de incidentes que podem ocorrer
- Endpoint permite consultar recurso de outro usuario por ID sequencial.
- Campo interno (isAdmin) exposto e aceito via body sem filtro.
- Secret de JWT commitado em repositorio.

## Resposta a incidente (roteiro minimo)
1. Conter: bloquear vetor de ataque (rota, chave, token, IP).
2. Avaliar impacto: quais dados, quantos usuarios, periodo.
3. Corrigir causa raiz: patch e teste de regressao.
4. Comunicar: time, seguranca, stakeholders.
5. Prevenir recorrencia: monitoramento, controles e revisao de processo.

## Mini exercicio
Revise um endpoint GET /users/{id} e responda:
1. Como evitar BOLA?
2. Quais campos nao devem ser retornados?
3. Quais logs devem ser emitidos em acesso negado?

## Checklist
- [ ] OWASP API Top 10 revisado.
- [ ] Segredos fora do codigo.
- [ ] Politicas de acesso revisadas periodicamente.
- [ ] Existe resposta a incidente para vazamento de token/chave.
- [ ] Existe dono responsavel por cada controle de seguranca.

## Perguntas de revisao
1. Qual diferenca entre autenticacao e autorizacao?
2. Por que BOLA e tao comum em APIs?
3. Como limitar impacto de segredo comprometido?
4. Quais os primeiros passos nas primeiras 2 horas de incidente?
