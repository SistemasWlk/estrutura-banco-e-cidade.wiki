# Estrutura

```sql

                Table "issqn.issvarlev"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q18_codigo | integer |           | not null | 0
 q18_codlev | integer |           | not null | 0
Indexes:
    "issvarlev_codi_codl_pk" PRIMARY KEY, btree (q18_codigo, q18_codlev)
Foreign-key constraints:
    "issvarlev_codigo_fk" FOREIGN KEY (q18_codigo) REFERENCES issvar(q05_codigo) MATCH FULL DEFERRABLE
    "issvarlev_codlev_fk" FOREIGN KEY (q18_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql



```