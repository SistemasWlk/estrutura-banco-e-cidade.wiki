# Estrutura

```sql

               Table "issqn.issprocesso"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q14_inscr  | integer |           | not null | 0
 q14_proces | integer |           | not null | 0
Indexes:
    "issprocesso_insc_pk" PRIMARY KEY, btree (q14_inscr)
    "issprocesso_processo_in" btree (q14_proces)
Foreign-key constraints:
    "issprocesso_inscr_fk" FOREIGN KEY (q14_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
    "issprocesso_proces_fk" FOREIGN KEY (q14_proces) REFERENCES protprocesso(p58_codproc) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON issprocesso FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

```

## Campos

```sql

```

# Exemplo

`select * from issprocesso limit 1`

```sql

-[ RECORD 1 ]-----
q14_inscr  | 50002
q14_proces | 1

```