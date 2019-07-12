# Estrutura

```sql

           Table "cadastro.iptunaogeracarnematric"
      Column       |  Type   | Collation | Nullable | Default 
-------------------+---------+-----------+----------+---------
 j131_sequencial   | integer |           | not null | 0
 j131_naogeracarne | integer |           | not null | 0
 j131_matric       | integer |           | not null | 0
Indexes:
    "iptunaogeracarnematric_sequ_pk" PRIMARY KEY, btree (j131_sequencial)
    "iptunaogeracarnematric_matric_in" btree (j131_matric)
Foreign-key constraints:
    "iptunaogeracarnematric_matric_fk" FOREIGN KEY (j131_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    "iptunaogeracarnematric_naogeracarne_fk" FOREIGN KEY (j131_naogeracarne) REFERENCES iptunaogeracarne(j66_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

```

## Campos

```sql

```

# Exemplo

`select * from iputnaogeracarnematric limit 1`

```sql

-[ RECORD 1 ]-----+-------
j131_sequencial   | 4
j131_naogeracarne | 1
j131_matric       | 106991

```