# Estrutura

```sql

               Table "fiscal.levnumpre"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 y66_codlev | integer |           | not null | 0
 y66_numpre | integer |           |          | 0
Indexes:
    "levnumpre_codl_pk" PRIMARY KEY, btree (y66_codlev)
Foreign-key constraints:
    "levnumpre_codlev_fk" FOREIGN KEY (y66_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao        |  dataincl  |  rotulo   
--------+------------------------------------------+------------------------+------------+-----------
    716 | levnumpre                                | numpre do levantamento | 2004-07-20 | levnumpre

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |           descricao           |            rotulo             
--------+------------------------------------------+------------------------------------------+-------------------------------+-------------------------------
   5043 | y66_codlev                               | int4                                     | Código do Levantamento        | Código do Levantamento
   5044 | y66_numpre                               | int4                                     | Código de  Arrecadação Gerado | Código de  Arrecadação Gerado

```

# Exemplo

`select * from levnumpre limit 1`

```sql
```