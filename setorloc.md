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

 codarq |                 nomearq                  | descricao | sigla |  dataincl  |  rotulo  
--------+------------------------------------------+-----------+-------+------------+----------
   1495 | setorloc                                 | setorloc  | j05   | 2006-03-24 | setorloc

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |           descricao            |     rotulo     
--------+------------------------------------------+------------------------------------------+--------------------------------+----------------
   8758 | j05_codigo                               | int4                                     | Código                         | Código
   8759 | j05_descr                                | varchar(40)                              | Descrição                      | Descrição
  18276 | j05_codigoproprio                        | varchar(10)                              | Código do setor de localização | Código Próprio

```

# Exemplo

`select * from setorloc limit 1`

```sql

-[ RECORD 1 ]-----+--------------------
j05_codigo        | 90
j05_descr         | VILLAGE PONTA NEGRA
j05_codigoproprio | 0093

```