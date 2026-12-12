# PostgreSQL Interview Questions

## Indexes

- What is an index?
- Types of indexes in PostgreSQL.
- B-Tree Index.
- Hash Index.
- GIN Index.
- GiST Index.
- BRIN Index.

## Composite Indexes

- What is a composite index?
- Explain leftmost prefix rule.
- Why does column order matter?
- How do you choose column order?
- High Cardinality vs Low Cardinality columns.
- When will PostgreSQL use a composite index?

## Cardinality

- What is cardinality?
- How does cardinality impact indexing?
- Why are highly selective columns better index candidates?

## Query Optimization

- What is EXPLAIN?
- What is EXPLAIN ANALYZE?
- Sequential Scan.
- Index Scan.
- Bitmap Scan.
- Cost Estimation.
- How do you identify slow queries?

## Partitioning

- Horizontal Partitioning.
- Range Partitioning.
- List Partitioning.
- Hash Partitioning.
- Benefits of Partitioning.

## Joins

- Inner Join.
- Left Join.
- Right Join.
- Full Join.
- Self Join.
- Cross Join.

## Window Functions

- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LEAD()
- LAG()
- PARTITION BY.
- Real-world examples of window functions.

## Transactions

- ACID Properties.
- Isolation Levels.
- Deadlocks.
- Locks.
- Optimistic vs Pessimistic Locking.