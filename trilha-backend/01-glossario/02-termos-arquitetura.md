# Glossario - Arquitetura

## Arquitetura de software
Forma de organizar componentes, responsabilidades e dependencias de um sistema.

## MVC
Padrao com Model, View e Controller para separar responsabilidades.

## Controller gordo
Controller com regra de negocio excessiva e alto acoplamento.

## Clean Architecture
Abordagem onde regras de negocio ficam isoladas de framework e infraestrutura.

## Use case
Fluxo de negocio especifico da aplicacao.

## Entidade
Objeto central do dominio com regras de negocio.

## Adapter
Camada que converte entre mundo externo (HTTP, DB) e regras internas.

## Inversao de dependencia
Dependencias apontam para abstracoes, nao para implementacoes concretas.

## Acoplamento
Nivel de dependencia entre modulos. Quanto menor, melhor para evolucao.

## Coesao
Quanto uma classe ou modulo tem responsabilidades relacionadas entre si.

## Monolito modular
Monolito com limites de modulo bem definidos, pronto para evolucao.

## Microsservicos
Arquitetura distribuida com servicos independentes por dominio.

## Scale up
Escalabilidade vertical: adicionar mais recurso ao mesmo servidor.

## Scale out
Escalabilidade horizontal: adicionar mais instancias ou servidores para distribuir carga.

## Fila
Mecanismo para enfileirar tarefas e processa-las de forma assincrona.

## Worker
Processo ou consumidor responsavel por executar tarefas retiradas de uma fila.

## Message broker
Infraestrutura que intermedia troca de mensagens e eventos entre produtores e consumidores.

## Arquitetura orientada a eventos
Modelo em que servicos publicam eventos e outros servicos reagem a eles de forma desacoplada.

## Evento de dominio
Fato relevante do negocio que pode ser publicado para outros servicos ou modulos.

## Bounded context
Fronteira de dominio com linguagem e regras proprias.

## Contrato de servico
Definicao formal de como sistemas se comunicam (API ou evento).

## Consistencia eventual
Dados podem ficar temporariamente diferentes entre servicos ate convergirem.

## Idempotencia de consumidor
Capacidade de consumir o mesmo evento mais de uma vez sem gerar efeito incorreto duplicado.

## Circuit breaker
Padrao para interromper chamadas a dependencia instavel e evitar cascata de falhas.

## Timeout
Tempo maximo para aguardar resposta de dependencia externa.

## Retry
Nova tentativa automatica apos falha, de preferencia com backoff.

## Trade-off
Escolha tecnica com ganhos e custos. Nao existe opcao perfeita.

## ADR
Architecture Decision Record. Documento curto de decisao arquitetural e justificativa.
