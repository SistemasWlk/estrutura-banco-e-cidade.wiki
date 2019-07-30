# Estrutura

```sql

                        Table "fiscal.autorec"
   Column    |         Type          | Collation | Nullable | Default 
-------------+-----------------------+-----------+----------+---------
 y57_codauto | integer               |           | not null | 0
 y57_receit  | integer               |           | not null | 0
 y57_descr   | character varying(50) |           |          | 
 y57_valor   | double precision      |           |          | 0
Indexes:
    "autorec_coda_rece_pk" PRIMARY KEY, btree (y57_codauto, y57_receit)
Foreign-key constraints:
    "autorec_codauto_fk" FOREIGN KEY (y57_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "autorec_receit_fk" FOREIGN KEY (y57_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                           descricao                            |  dataincl  | rotulo  
--------+------------------------------------------+----------------------------------------------------------------+------------+---------
    707 | autorec                                  | código das receitas que serão lançadas para o auto de infração | 2004-07-19 | autorec

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |             descricao              |               rotulo               
--------+------------------------------------------+------------------------------------------+------------------------------------+------------------------------------
   5008 | y57_codauto                              | int4                                     | Código do Auto de Infração         | Código do Auto de Infração
   5009 | y57_receit                               | int4                                     | codigo da receita                  | codigo da receita
   5010 | y57_descr                                | varchar(50)                              | Descrição do lançamento da receita | Descrição do lançamento da receita
   5011 | y57_valor                                | float8                                   | Valor da Receita                   | Valor da Receita

```

# Exemplo

`select * from autorec limit 1`

```sql

-[ RECORD 1 ]-----------------------------------
y57_codauto | 1
y57_receit  | 177
y57_descr   | INDEPENDENTE DE OUTRAS PENALIDADES
y57_valor   | 2

```