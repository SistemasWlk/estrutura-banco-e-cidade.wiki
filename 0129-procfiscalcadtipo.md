# Estrutura

```sql

                            Table "fiscal.procfiscalcadtipo"
     Column     |          Type          | Collation | Nullable |        Default         
----------------+------------------------+-----------+----------+------------------------
 y33_sequencial | integer                |           | not null | 0
 y33_descricao  | character varying(100) |           |          | '0'::character varying
 y33_validade   | date                   |           |          | 
Indexes:
    "procfiscalcadtipo_sequ_pk" PRIMARY KEY, btree (y33_sequencial)
Referenced by:
    TABLE "procfiscal" CONSTRAINT "procfiscal_procfiscalcadtipo_fk" FOREIGN KEY (y100_procfiscalcadtipo) REFERENCES procfiscalcadtipo(y33_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |     descricao     |  dataincl  |      rotulo       
--------+------------------------------------------+-------------------+------------+-------------------
   2081 | procfiscalcadtipo                        | cadastro de tipos | 2008-08-20 | procfiscalcadtipo

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao     |   rotulo   
--------+------------------------------------------+------------------------------------------+-------------------+------------
  12023 | y33_descricao                            | varchar(100)                             | Descrição         | Descrição
  12024 | y33_validade                             | date                                     | Data de validade  | Valido
  12022 | y33_sequencial                           | int4                                     | Codigo sequencial | Sequencial

```

# Exemplo

`select * from procfiscalcadtipo limit 1`

```sql

-[ RECORD 1 ]--+-----------------
y33_sequencial | 1
y33_descricao  | AUTO DE INFRAÇÃO
y33_validade   | 2099-01-01

```