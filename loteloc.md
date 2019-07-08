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

-[ RECORD 1 ]-----------------------------------------
codarq      | 1494
nomearq     | loteloc                                 
descricao   | loteloc
sigla       | j06  
dataincl    | 2006-03-24
rotulo      | loteloc

```

## Campos 

```sql

-[ RECORD 1 ]---------------------------------------
codcam    | 8757
nomecam   | j06_idbql                               
conteudo  | int4                                    
descricao | Codigo de identificacao do lote
rotulo    | Codigo Lote
-[ RECORD 2 ]---------------------------------------
codcam    | 8760
nomecam   | j06_setorloc                            
conteudo  | int4                                    
descricao | Código
rotulo    | Setor de Localização
-[ RECORD 3 ]---------------------------------------
codcam    | 8761
nomecam   | j06_quadraloc                           
conteudo  | varchar(5)                              
descricao | Quadra de Localização
rotulo    | Quadra de Localização
-[ RECORD 4 ]---------------------------------------
codcam    | 8762
nomecam   | j06_lote                                
conteudo  | varchar(10)                             
descricao | Lote de Localização
rotulo    | Lote de Localização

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