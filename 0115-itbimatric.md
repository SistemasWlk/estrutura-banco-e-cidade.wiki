# Estrutura

```sql

                Table "itbi.itbimatric"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 it06_guia   | bigint  |           | not null | 0
 it06_matric | integer |           | not null | 0
Indexes:
    "itbimatric_matr_guia_pk" PRIMARY KEY, btree (it06_matric, it06_guia)
Foreign-key constraints:
    "itbimatric_guia_fk" FOREIGN KEY (it06_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE
    "itbimatric_matric_fk" FOREIGN KEY (it06_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |         descricao         |  dataincl  |     rotulo     
--------+------------------------------------------+---------------------------+------------+----------------
    797 | itbimatric                               | Matricula da guia de ITBI | 2004-10-11 | Matricula ITBI

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                               descricao                                                |      rotulo      
--------+------------------------------------------+------------------------------------------+--------------------------------------------------------------------------------------------------------+------------------
   5410 | it06_guia                                | int8                                     | Número da guia de ITBI                                                                                 | Guia
   5409 | it06_matric                              | int4                                     | Codigo da matrícula do imovel para identificar o proprietário ou proprietarios de um determinado lote. | Inscrição Imóvel

```

# Exemplo

`select * from itbimatric limit 1`

```sql

-[ RECORD 1 ]-------
it06_guia   | 523251
it06_matric | 56

```