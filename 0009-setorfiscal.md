# Estrutura

```sql

                    Table "cadastro.setorfiscal"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j90_codigo | integer               |           | not null | 0
 j90_descr  | character varying(40) |           |          | 
 j90_valor  | double precision      |           |          | 0
Indexes:
    "setorfiscal_codi_pk" PRIMARY KEY, btree (j90_codigo)
Referenced by:
    TABLE "lotesetorfiscal" CONSTRAINT "lotesetorfiscal_codigo_fk" FOREIGN KEY (j91_codigo) REFERENCES setorfiscal(j90_codigo) MATCH FULL DEFERRABLE
    TABLE "setorfiscalvalor" CONSTRAINT "setorfiscalvalor_setorfiscal_fk" FOREIGN KEY (j82_setorfiscal) REFERENCES setorfiscal(j90_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |  descricao   | sigla |  dataincl  |    rotulo    
--------+------------------------------------------+--------------+-------+------------+--------------
   1300 | setorfiscal                              | Setor Fiscal | j90   | 2005-12-02 | Setor FIscal

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |         descricao         |          rotulo           
--------+------------------------------------------+------------------------------------------+---------------------------+---------------------------
   7866 | j90_codigo                               | int4                                     | Código do Setor Fiscal    | Código do Setor Fiscal
   7867 | j90_descr                                | varchar(40)                              | Descrição do Setor Fiscal | Descrição do Setor Fiscal
   7881 | j90_valor                                | float8                                   | Valor                     | Valor

```

# Exemplo

select * from setorfiscal limit 1;

```sql

-[ RECORD 1 ]-------------------------
j90_codigo | 99
j90_descr  | 9999 - SF RECADASTRAMENTO
j90_valor  | 0

```