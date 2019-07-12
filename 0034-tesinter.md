# Estrutura

```sql

                     Table "cadastro.tesinter"
     Column     |       Type       | Collation | Nullable | Default 
----------------+------------------+-----------+----------+---------
 j39_sequencial | integer          |           | not null | 0
 j39_idbql      | integer          |           |          | 0
 j39_orientacao | integer          |           | not null | 0
 j39_testad     | double precision |           |          | 0
 j39_testle     | double precision |           |          | 0
Indexes:
    "tesinter_sequ_pk" PRIMARY KEY, btree (j39_sequencial)
Foreign-key constraints:
    "tesinter_idbql_fk" FOREIGN KEY (j39_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    "tesinter_orientacao_fk" FOREIGN KEY (j39_orientacao) REFERENCES orientacao(j64_sequencial) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "tesinterlote" CONSTRAINT "tesinterlote_tesinter_fk" FOREIGN KEY (j69_tesinter) REFERENCES tesinter(j39_sequencial) MATCH FULL DEFERRABLE
    TABLE "tesinteroutros" CONSTRAINT "tesinteroutros_tesinter_fk" FOREIGN KEY (j84_tesinter) REFERENCES tesinter(j39_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                descricao                 | sigla |  dataincl  
--------+------------------------------------------+------------------------------------------+-------+------------
     26 | tesinter                                 | Cadastro das testadas internas dos lotes | j39   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                   |     rotulo     
--------+------------------------------------------+------------------------------------------+-----------------------------------------------+----------------
    137 | j39_idbql                                | int4                                     | Codigo do lote no arquivo lote                | Id Lote
   9973 | j39_orientacao                           | int4                                     | Código                                        | Código
    138 | j39_testad                               | float8                                   | Valor em metros lineares da testada interna.  | Testada Ml
    806 | j39_testle                               | float8                                   | Quantidades em metros lineares da testada     | Testada Medida
   9972 | j39_sequencial                           | int4                                     | Código                                        | Código

```

# Exemplo

`select * from tesinter limit 1`

```sql

```