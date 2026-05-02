# Clean Architecture

## Principio central
Dependencias apontam para dentro: regras de negocio nao dependem de detalhes externos.

## Intuicao pratica
Pense assim: banco, framework web e fila mudam com o tempo.
Regra de negocio muda menos e gera mais valor.
Logo, o nucleo deve ficar protegido de detalhes externos.

## Camadas (visao pratica)
- Entidades: regras centrais de negocio.
- Use cases: aplicacao dos fluxos.
- Interface adapters: controllers, presenters, gateways.
- Frameworks/Drivers: DB, HTTP, mensageria.

## Exemplo em backend Node
- Use case: CreatePayment (nao conhece Express, Prisma ou Mongo).
- Gateway interface: PaymentRepository.
- Implementacao concreta: PrismaPaymentRepository.
- Controller Express converte request para input do use case.

## Regra de dependencia (ponto de entrevista)
- Camadas externas podem depender das internas.
- Camadas internas nao importam nada externo.
- Isso melhora testes e reduz lock-in tecnologico.

## Beneficios
- Testabilidade alta.
- Menor acoplamento a framework e banco.
- Evolucao segura de infraestrutura.

## Custos
- Mais abstracoes e arquivos.
- Curva de aprendizado para equipe.

## Quando vale o custo
- Dominio complexo, com regras de negocio criticas.
- Sistema de longa duracao.
- Necessidade de testes confiaveis e refatoracao constante.

## Quando pode ser excesso
- MVP simples com poucas regras.
- Equipe sem familiaridade, prazo muito curto.

## Anti padroes comuns
- Criar muitas interfaces sem necessidade real.
- Levar detalhes de ORM para dentro de use case.
- Camadas apenas no nome, com acoplamento escondido.

## Mini exercicio
Pegue um endpoint de cadastro e responda:
1. Qual e o caso de uso?
2. Quais interfaces ele precisa?
3. O que muda se trocar o banco SQL por NoSQL?

## Checklist
- [ ] Caso de uso testado sem banco real.
- [ ] Interfaces de repositorio separadas de implementacao.
- [ ] Framework nao dita regra de negocio.
- [ ] Troca de adaptador externo nao quebra regras de negocio.

## Perguntas de revisao
1. Por que Clean Architecture melhora testabilidade?
2. Qual diferenca entre use case e controller?
3. Como identificar que um projeto esta com "Clean" apenas de fachada?
