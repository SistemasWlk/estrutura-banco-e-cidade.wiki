# Estrutura

```sql

                         Table "cadastro.setorloc"
      Column       |         Type          | Collation | Nullable | Default 
-------------------+-----------------------+-----------+----------+---------
 j05_codigo        | integer               |           | not null | 0
 j05_descr         | character varying(40) |           |          | 
 j05_codigoproprio | character varying(10) |           |          | 0
Indexes:
    "setorloc_codi_pk" PRIMARY KEY, btree (j05_codigo)
Referenced by:
    TABLE "loteloc" CONSTRAINT "loteloc_setorloc_fk" FOREIGN KEY (j06_setorloc) REFERENCES setorloc(j05_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre estrutura

## Tabela

```sql

-[ RECORD 1 ]-----------------------------------------
codarq      | 1495
nomearq     | setorloc                                
descricao   | setorloc
sigla       | j05  
dataincl    | 2006-03-24
rotulo      | setorloc

```

## Campos

```sql

-[ RECORD 1 ]---------------------------------------
codcam    | 8758
nomecam   | j05_codigo                              
conteudo  | int4                                    
descricao | Código
rotulo    | Código
-[ RECORD 2 ]---------------------------------------
codcam    | 8759
nomecam   | j05_descr                               
conteudo  | varchar(40)                             
descricao | Descrição
rotulo    | Descrição
-[ RECORD 3 ]---------------------------------------
codcam    | 18276
nomecam   | j05_codigoproprio                       
conteudo  | varchar(10)                             
descricao | Código do setor de localização
rotulo    | Código Próprio

```

# Exemplo

`select * from setorloc limit 1`

```sql

-[ RECORD 1 ]-----+--------------------
j05_codigo        | 90
j05_descr         | VILLAGE PONTA NEGRA
j05_codigoproprio | 0093

```