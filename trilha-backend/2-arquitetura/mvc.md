# MVC

## Objetivo
Separar responsabilidades para facilitar manutencao e evolucao.

## Visao didatica
MVC ajuda a organizar o fluxo da requisicao:
1. Controller recebe request e valida entrada.
2. Model/servico executa regra de negocio.
3. Controller devolve resposta (view para API geralmente e JSON).

Se cada parte respeitar sua responsabilidade, o sistema fica previsivel e mais facil de testar.

## Camadas
- Model: regras de dominio e acesso a dados.
- View: representacao (em API, geralmente JSON de resposta).
- Controller: orquestracao da requisicao.

## Exemplo rapido em API Node
- Controller: le req.body e chama UserService.
- Service/Model: valida regra "email unico" e salva no repositorio.
- Response: retorna 201 com dados publicos do usuario.

## Sinais de boa implementacao
- Controller curto, sem SQL e sem regra complexa.
- Regra de negocio concentrada em servicos.
- Erros tratados de forma padronizada.

## Vantagens
- Codigo mais organizado.
- Reuso de regras de negocio.
- Facilidade de testes por camada.

## Riscos
- Controllers gordos com regra de negocio.
- Models anemicos sem comportamento.

## Erros comuns
- Acoplar controller direto ao ORM em todas as rotas.
- Duplicar validacao em varios endpoints.
- Misturar regra de autorizacao em varios pontos sem padrao.

## Quando e uma boa escolha
- APIs pequenas e medias.
- Times em inicio de maturidade.
- Produto em fase de descoberta com necessidade de entrega rapida.

## Mini exercicio
Desenhe um endpoint POST /orders em MVC definindo:
- Qual validacao fica no controller.
- Qual regra fica no service/model.
- Qual formato de erro sera retornado.

## Checklist
- [ ] Controllers delegam para servicos/use-cases.
- [ ] Validacao de entrada esta clara e centralizada.
- [ ] Regras de negocio nao estao acopladas ao framework.
- [ ] Testes de service cobrem regras de negocio principais.

## Perguntas de revisao
1. Como evitar controller gordo em Node.js?
2. Qual parte do MVC deve conhecer detalhes de HTTP?
3. Quando MVC deixa de ser suficiente e pede evolucao arquitetural?
