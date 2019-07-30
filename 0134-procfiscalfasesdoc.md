# Estrutura

```sql

                       Table "fiscal.procfiscalfasesdoc"
        Column        |          Type          | Collation | Nullable | Default 
----------------------+------------------------+-----------+----------+---------
 y107_sequencial      | integer                |           | not null | 0
 y107_procfiscalfases | integer                |           | not null | 0
 y107_dtinc           | date                   |           |          | 
 y107_documento       | oid                    |           |          | 
 y107_tipoinclusao    | integer                |           |          | 0
 y107_nomedoc         | character varying(100) |           |          | 
Indexes:
    "procfiscalfasesdoc_sequ_pk" PRIMARY KEY, btree (y107_sequencial)
Foreign-key constraints:
    "procfiscalfasesdoc_procfiscalfases_fk" FOREIGN KEY (y107_procfiscalfases) REFERENCES procfiscalfases(y108_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |     descricao      |  dataincl  |       rotulo       
--------+------------------------------------------+--------------------+------------+--------------------
   2094 | procfiscalfasesdoc                       | procfiscalfasesdoc | 2008-08-20 | procfiscalfasesdoc

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |    descricao     |      rotulo      
--------+------------------------------------------+------------------------------------------+------------------+------------------
  12069 | y107_sequencial                          | int4                                     | Código           | Código
  12070 | y107_procfiscalfases                     | int4                                     | Código Fases     | Código Fases
  12071 | y107_dtinc                               | date                                     | Data de inclusão | Data de inclusão
  12072 | y107_documento                           | oid                                      | Documento        | Documento
  12073 | y107_tipoinclusao                        | int4                                     | Tipo de Inclusão | Tipo de Inclusão
  12078 | y107_nomedoc                             | varchar(100)                             | Nome do Arquivo  | Nome do Arquivo

```

# Exemplo

`select * from procfiscalfasesdoc limit 1`

```sql
```