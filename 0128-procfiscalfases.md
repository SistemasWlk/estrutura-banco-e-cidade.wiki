# Estrutura

```sql

                Table "fiscal.procfiscalfases"
      Column       |  Type   | Collation | Nullable | Default 
-------------------+---------+-----------+----------+---------
 y108_sequencial   | integer |           | not null | 0
 y108_procfiscal   | integer |           | not null | 0
 y108_dtcriacao    | date    |           |          | 
 y108_dtassinatura | date    |           |          | 
 y108_responsavel  | integer |           | not null | 0
 y108_tipo         | integer |           |          | 0
Indexes:
    "procfiscalfases_sequ_pk" PRIMARY KEY, btree (y108_sequencial)
Foreign-key constraints:
    "procfiscalfases_procfiscal_fk" FOREIGN KEY (y108_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    "procfiscalfases_responsavel_fk" FOREIGN KEY (y108_responsavel) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "procfiscalfasesdoc" CONSTRAINT "procfiscalfasesdoc_procfiscalfases_fk" FOREIGN KEY (y107_procfiscalfases) REFERENCES procfiscalfases(y108_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao    |  dataincl  |     rotulo      
--------+------------------------------------------+-----------------+------------+-----------------
   2088 | procfiscalfases                          | procfiscalfases | 2008-08-20 | procfiscalfases

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao      |       rotulo       
--------+------------------------------------------+------------------------------------------+--------------------+--------------------
  12048 | y108_procfiscal                          | int4                                     | Processo Fiscal    | Processo Fiscal
  12049 | y108_dtcriacao                           | date                                     | Data de criação    | Data de Criação
  12052 | y108_dtassinatura                        | date                                     | Data da assinatura | Data da assinatura
  12050 | y108_responsavel                         | int4                                     | Responsavel        | Responsavel
  12051 | y108_tipo                                | int4                                     | 1- inicial\r      +| Tipo
        |                                          |                                          | 2- final           | 
  12047 | y108_sequencial                          | int4                                     | Código             | Código

```

# Exemplo

`select * from  limit 1`

```sql

```