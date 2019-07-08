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

-[ RECORD 1 ]-----------------------------------------
codarq      | 1300
nomearq     | setorfiscal                             
descricao   | Setor Fiscal
sigla       | j90  
dataincl    | 2005-12-02
rotulo      | Setor FIscal

```

## Campos

```sql

-[ RECORD 1 ]---------------------------------------
codcam    | 7866
nomecam   | j90_codigo                              
conteudo  | int4                                    
descricao | Código do Setor Fiscal
rotulo    | Código do Setor Fiscal
-[ RECORD 2 ]---------------------------------------
codcam    | 7867
nomecam   | j90_descr                               
conteudo  | varchar(40)                             
descricao | Descrição do Setor Fiscal
rotulo    | Descrição do Setor Fiscal
-[ RECORD 3 ]---------------------------------------
codcam    | 7881
nomecam   | j90_valor                               
conteudo  | float8                                  
descricao | Valor
rotulo    | Valor

```

# Exemplo

select * from setorfiscal limit 1;

```sql

-[ RECORD 1 ]-------------------------
j90_codigo | 99
j90_descr  | 9999 - SF RECADASTRAMENTO
j90_valor  | 0

```