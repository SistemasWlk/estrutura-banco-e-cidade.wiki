# Estrutura

```sql

                        Table "cadastro.loteloc"
    Column     |         Type          | Collation | Nullable | Default 
---------------+-----------------------+-----------+----------+---------
 j06_idbql     | integer               |           | not null | 0
 j06_setorloc  | integer               |           | not null | 0
 j06_quadraloc | character varying(5)  |           |          | 
 j06_lote      | character varying(10) |           |          | 
Indexes:
    "loteloc_idbq_pk" PRIMARY KEY, btree (j06_idbql)
    "loteloc_setorloc_quadraloc_lote_in" btree (j06_setorloc, j06_quadraloc, j06_lote)
Foreign-key constraints:
    "loteloc_idbql_fk" FOREIGN KEY (j06_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    "loteloc_setorloc_fk" FOREIGN KEY (j06_setorloc) REFERENCES setorloc(j05_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao | sigla |  dataincl  | rotulo  
--------+------------------------------------------+-----------+-------+------------+---------
   1494 | loteloc                                  | loteloc   | j06   | 2006-03-24 | loteloc

```

## Campos 

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao            |        rotulo         
--------+------------------------------------------+------------------------------------------+---------------------------------+-----------------------
   8757 | j06_idbql                                | int4                                     | Codigo de identificacao do lote | Codigo Lote
   8760 | j06_setorloc                             | int4                                     | Código                          | Setor de Localização
   8761 | j06_quadraloc                            | varchar(5)                               | Quadra de Localização           | Quadra de Localização
   8762 | j06_lote                                 | varchar(10)                              | Lote de Localização             | Lote de Localização

```

# Exemplo

`select * from loteloc limit 1`

```sql

-[ RECORD 1 ]-+-----------
j06_idbql     | 93508
j06_setorloc  | 130
j06_quadraloc | 000B
j06_lote      | 0000000001

```