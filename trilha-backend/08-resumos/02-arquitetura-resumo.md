# Resumo - Modulo 02 Arquitetura

## Essencia do modulo
- MVC: entrega rapida com separacao de responsabilidades.
- Clean Architecture: protege regras de negocio de detalhes externos.
- Microsservicos: independencia de deploy e escala, com custo operacional maior.
- Filas ajudam a tirar carga do request-response e distribuir trabalho assincrono.
- Arquitetura orientada a eventos reduz acoplamento, mas aumenta complexidade de rastreamento e consistencia.

## Regra de decisao
- Projeto simples e prazo curto: MVC.
- Dominio complexo e longo prazo: Clean.
- Escala real por dominio/time + maturidade operacional: Microsservicos.
- HTTP sincrono quando precisa de resposta imediata; evento e fila quando fluxo tolera assincronia com ganho operacional.

## Trade-offs que voce deve citar
- MVC: simples, mas pode virar controller gordo.
- Clean: testavel e flexivel, mas adiciona abstração.
- Microsservicos: autonomia e escala, mas aumenta complexidade.
- Fila: melhora responsividade, mas cria pipeline assincrono para operar e monitorar.
- Eventos: desacoplam servicos, mas dificultam rastreio e exigem idempotencia.

## Erros comuns
- Escolher arquitetura por moda.
- Ir para microsservicos sem observabilidade e CI/CD maduros.
- Fazer "Clean de fachada" com acoplamento escondido.
- Colocar tudo em fila ou evento sem criterio de negocio.

## Pitch de 30 segundos
"Eu escolho arquitetura por contexto. Comeco simples com MVC, evoluo para Clean quando o dominio exige isolamento de regra de negocio e so considero microsservicos quando existe dor real de escala e maturidade operacional para sustentar distribuicao."

## Perguntas rapidas
1. Quando MVC deixa de ser suficiente?
2. Qual ganho principal da Clean?
3. Por que banco compartilhado entre servicos e problema?
4. Quando uma fila vale mais do que processar inline?
5. Qual o principal custo de arquitetura orientada a eventos?
