# Versionamento de API

## Quando versionar
- Breaking changes de contrato.
- Mudancas de comportamento que quebram clientes.

## O que e breaking change
- Remover campo esperado pelo cliente.
- Alterar tipo de campo (ex: number para string).
- Mudar semantica de status code.
- Exigir novo campo obrigatorio sem compatibilidade.

## Estrategias
- URL: /v1/users (mais simples e explicita).
- Header: Accept com media type versionado.

## Como escolher estrategia
- URL versionada: melhor para clareza e onboarding.
- Header versionado: mais flexivel, mas mais dificil de operar e debugar.

## Boas praticas
- Evite quebrar sem necessidade.
- Mantenha periodo de convivencia entre versoes.
- Comunique deprecacao com prazo.
- Monitore uso de versoes antigas.

## Politica de deprecacao (modelo)
1. Anunciar deprecacao (data + impacto + guia de migracao).
2. Manter convivencia por janela definida (ex: 90 dias).
3. Alertar consumidores ativos da versao antiga.
4. Encerrar versao com acompanhamento operacional.

## Estrategias de compatibilidade
- Adicionar campos opcionais sem remover os antigos.
- Introduzir novo endpoint sem quebrar o anterior.
- Usar feature flag para rollout gradual.

## Erros comuns
- Publicar v2 sem telemetria de uso da v1.
- Quebrar cliente sem comunicacao antecipada.
- Versionar cedo demais para mudancas pequenas.

## Checklist
- [ ] Existe politica formal de compatibilidade.
- [ ] Clientes receberam comunicacao de deprecacao.
- [ ] Telemetria identifica consumidores por versao.
- [ ] Existe guia de migracao para cada breaking change.

## Perguntas de revisao
1. Toda mudanca exige nova versao?
2. Quais sinais mostram que uma versao antiga pode ser encerrada?
3. Como reduzir risco durante migracao de clientes?
