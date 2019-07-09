# Estrutura

```sql

                   Table "cadastro.testadanumero"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j15_codigo | integer               |           | not null | 0
 j15_idbql  | integer               |           | not null | 0
 j15_face   | integer               |           |          | 0
 j15_numero | integer               |           |          | 0
 j15_compl  | character varying(50) |           |          | 
 j15_obs    | text                  |           |          | 
Indexes:
    "testadanumero_codi_pk" PRIMARY KEY, btree (j15_codigo)
    "testadanumero_idbql_face_uk" UNIQUE, btree (j15_idbql, j15_face)
    "testadanumero_face_in" btree (j15_face)
    "testadanumero_idbql_in" btree (j15_idbql)
Foreign-key constraints:
    "testadanumero_idbql_face_fk" FOREIGN KEY (j15_idbql, j15_face) REFERENCES testada(j36_idbql, j36_face) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao     | sigla |  dataincl  |      rotulo      
--------+------------------------------------------+------------------+-------+------------+------------------
   1328 | testadanumero                            | Numero do imovel | j15   | 2005-12-16 | Numero do imovel

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                           descricao                            |      rotulo       
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------+-------------------
   7927 | j15_idbql                                | int4                                     | Codigo de identificacao do lote                                | Codigo Lote
   7928 | j15_face                                 | int4                                     | Codigo da face de quadra que identifica um setor, quadra e rua | Face
   7929 | j15_numero                               | int4                                     | Numero do imovel                                               | Numero do imovel
   7930 | j15_compl                                | varchar(50)                              | Complemento                                                    | Complemento
   7931 | j15_obs                                  | text                                     | Observacoes                                                    | Observacoes
   7926 | j15_codigo                               | int4                                     | Codigo sequencial                                              | Codigo sequencial

```

# Exemplo

`select * from testadanumero limit 1`

```sql

-[ RECORD 1 ]------
j15_codigo | 110587
j15_idbql  | 108599
j15_face   | 7645
j15_numero | 0
j15_compl  | 
j15_obs    | 

```