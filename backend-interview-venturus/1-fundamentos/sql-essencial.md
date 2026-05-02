# SQL Essencial

## Conceitos-chave
- SQL consulta e manipula dados relacionais.
- Entenda modelagem, normalizacao basica e relacionamentos.
- Indices melhoram leitura, mas custam escrita.

## Modelagem minima para backend
- Tabelas representam entidades (users, orders, payments).
- Chaves primarias identificam registros unicos.
- Chaves estrangeiras conectam relacionamentos.
- Restricoes evitam dados invalidos no banco.

## Comandos base
- SELECT, INSERT, UPDATE, DELETE
- JOIN (INNER, LEFT)
- GROUP BY e agregacoes
- ORDER BY, LIMIT/OFFSET

## Exemplo de query comum
```sql
SELECT o.id, o.total, u.name
FROM orders o
INNER JOIN users u ON u.id = o.user_id
WHERE o.status = 'PAID'
ORDER BY o.created_at DESC
LIMIT 20 OFFSET 0;
```

## Performance
- Use indice em colunas de filtro e join.
- Evite SELECT * em endpoints criticos.
- Leia plano de execucao para queries lentas.

## Heuristicas de indice
- Indice em colunas usadas em WHERE, JOIN e ORDER BY.
- Indice composto respeita ordem das colunas mais seletivas.
- Evite excesso de indices em tabela com muita escrita.

## Integridade
- PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL.
- Transacoes para manter consistencia.

## ACID na pratica
- Atomicidade: ou tudo acontece, ou nada.
- Consistencia: regras do schema sao respeitadas.
- Isolamento: transacoes nao se atropelam.
- Durabilidade: commit persiste mesmo apos falha.

## Erros comuns
- Atualizar saldo em duas queries sem transacao.
- N+1 queries por falta de join/estrategia de carregamento.
- Ignorar plano de execucao e otimizar no escuro.

## Mini exercicio
Escreva uma query para listar top 5 clientes por valor total de compra no ultimo mes.

## Checklist
- [ ] Sei montar query com JOIN e filtro.
- [ ] Sei explicar ACID no contexto de transacao.
- [ ] Sei quando criar indice composto.
- [ ] Sei identificar query potencialmente N+1.

## Perguntas de revisao
1. Quando LEFT JOIN e melhor que INNER JOIN?
2. O que e dirty read?
3. Qual impacto de indice em operacoes de escrita?
4. Quando LIMIT/OFFSET pode virar gargalo?
