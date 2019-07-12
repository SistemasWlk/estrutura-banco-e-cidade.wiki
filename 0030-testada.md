# Exemplo

```sql

                    Table "cadastro.testada"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 j36_idbql  | integer          |           | not null | 0
 j36_face   | integer          |           | not null | 0
 j36_codigo | integer          |           |          | 0
 j36_testad | double precision |           |          | 0
 j36_testle | double precision |           |          | 0
Indexes:
    "testada_idbq_face_pk" PRIMARY KEY, btree (j36_idbql, j36_face)
Foreign-key constraints:
    "testada_codigo_fk" FOREIGN KEY (j36_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    "testada_idbql_fk" FOREIGN KEY (j36_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "testadanumero" CONSTRAINT "testadanumero_idbql_face_fk" FOREIGN KEY (j15_idbql, j15_face) REFERENCES testada(j36_idbql, j36_face) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                   descricao                   | sigla |  dataincl  |      rotulo      
--------+------------------------------------------+-----------------------------------------------+-------+------------+------------------
     24 | testada                                  | Cadastro para identificar a testada dos lotes | j36   | 2003-01-01 | Testadas do Lote

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                    descricao                     |     rotulo     
--------+------------------------------------------+------------------------------------------+--------------------------------------------------+----------------
     98 | j36_idbql                                | int4                                     | Codigo de identificacao do lote no arquivo lote. | Id lote
    100 | j36_face                                 | int4                                     | Codigo da face de quadra                         | Face
     99 | j36_codigo                               | int4                                     | Codigo da rua do arquivos ruas                   | Rua
    101 | j36_testad                               | float8                                   | Valor em metros lineares da testada do lote      | Testada Ml
    102 | j36_testle                               | float8                                   | Valor em metros lineares da testada medida       | Testada Medida

```

# Exemplo

`select * from testada limit 1`

```sql

-[ RECORD 1 ]-----
j36_idbql  | 47380
j36_face   | 14653
j36_codigo | 358
j36_testad | 42
j36_testle | 0

```