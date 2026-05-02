# Quando usar cada arquitetura

## Objetivo
Escolher arquitetura pelo contexto do problema, nao por moda.

## Criterios de decisao
Antes de escolher, avalie:
- Complexidade do dominio
- Tamanho e senioridade do time
- Pressao de prazo
- Requisito de escala
- Maturidade operacional
- Risco de mudanca futura

## MVC
Use quando:
- Projeto pequeno a medio.
- Time precisa de produtividade rapida.
- Dominio ainda simples.

Evite quando:
- Regras de negocio muito complexas e mutaveis.

Sinais positivos:
- Time entrega rapido com boa organizacao.
- Pouca sobrecarga de abstracao.

## Clean Architecture
Use quando:
- Dominio complexo e regras criticas.
- Necessidade forte de testes e isolamento.
- Longo ciclo de vida do sistema.

Evite quando:
- Projeto curto, simples e com prazo muito apertado.

Sinais positivos:
- Regras de negocio ficam protegidas de framework e banco.
- Alta confianca em mudancas por testes de use case.

## Microsservicos
Use quando:
- Dominios independentes ja identificados.
- Necessidade real de escala e deploy desacoplado.
- Maturidade operacional (CI/CD, observabilidade, SRE).

Evite quando:
- Equipe pequena sem maturidade operacional.
- Produto em validacao inicial.

Sinais positivos:
- Times conseguem evoluir servicos com autonomia.
- Deploy de um servico nao exige deploy de todos.

## Matriz rapida de escolha
- Se dominio simples + prazo curto: MVC.
- Se dominio complexo + longa vida util: Clean Architecture.
- Se escala organizacional e tecnica exige independencia real: Microsservicos.

## Exemplo de evolucao recomendada
1. Comecar com MVC bem organizado.
2. Extrair casos de uso e contratos internos (passo para Clean).
3. Separar primeiro servico apenas quando houver dor real de escala/time.

## Erros comuns de decisao
- Escolher microsservicos para "parecer senior".
- Aplicar Clean completa em MVP de 2 semanas.
- Ignorar custo operacional na conta da arquitetura.

## Regra pratica
Comece simples e evolua por necessidade comprovada, nao por tendencia.

## Checklist de decisao
- [ ] Existe problema real que a arquitetura escolhida resolve.
- [ ] O custo da abordagem foi explicitado para o time.
- [ ] Existe plano de evolucao para os proximos 6 a 12 meses.

## Perguntas de revisao
1. Quais sinais indicam que o sistema pode permanecer em MVC?
2. Como justificar Clean para produto de longo prazo?
3. Quais pre-requisitos minimos para migrar para microsservicos?
