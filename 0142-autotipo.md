# Estrutura

```sql

                Table "fiscal.autotipo"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 y59_codigo  | integer |           | not null | 0
 y59_codauto | integer |           | not null | 0
 y59_codtipo | bigint  |           | not null | 0
 y59_valor   | real    |           |          | 0
 y59_tipo    | integer |           |          | 0
 y59_fator   | integer |           |          | 0
Indexes:
    "autotipo_codi_pk" PRIMARY KEY, btree (y59_codigo)
    "autotipo_auto_tipo_in" UNIQUE, btree (y59_codauto, y59_codtipo)
Foreign-key constraints:
    "autotipo_codauto_fk" FOREIGN KEY (y59_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "autotipo_codtipo_fk" FOREIGN KEY (y59_codtipo) REFERENCES fiscalproc(y29_codtipo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "autotipobaixa" CONSTRAINT "autotipobaixa_codautotipo_fk" FOREIGN KEY (y86_codautotipo) REFERENCES autotipo(y59_codigo) MATCH FULL DEFERRABLE

```

# Dados osbre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                      descricao                      |  dataincl  |  rotulo  
--------+------------------------------------------+-----------------------------------------------------+------------+----------
    700 | autotipo                                 | tipos que serão considerados neste auto de infração | 2004-07-19 | autotipo

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                              descricao                               |           rotulo           
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------------+----------------------------
   4993 | y59_codauto                              | int4                                     | Código do Auto de Infração                                           | Código do Auto de Infração
   4994 | y59_codtipo                              | int8                                     | Código da Procedência                                                | Código da Procedência
   6628 | y59_valor                                | float8                                   | Valor para procedência sem valor fixo                                | Valor
   6660 | y59_tipo                                 | int4                                     | Tipo de Correção                                                     | Tipo de Correção
   6661 | y59_fator                                | int4                                     | Fator que vai seracrescentado ou reduzido sob o valor da procedência | Fator
   6797 | y59_codigo                               | int4                                     | Codigo sequencial do registro                                        | Codigo Sequencial

```

# Exemplo

`select * from autotipo limit 1`

```sql

-[ RECORD 1 ]---
y59_codigo  | 1
y59_codauto | 1
y59_codtipo | 51
y59_valor   | 2
y59_tipo    | 0
y59_fator   | 0

```