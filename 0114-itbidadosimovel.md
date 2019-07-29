# Estrutura

```sql

                       Table "itbi.itbidadosimovel"
      Column      |         Type          | Collation | Nullable | Default 
------------------+-----------------------+-----------+----------+---------
 it22_sequencial  | integer               |           | not null | 0
 it22_itbi        | bigint                |           | not null | 0
 it22_setor       | character(4)          |           |          | 
 it22_quadra      | character(5)          |           |          | 
 it22_lote        | character(10)         |           |          | 
 it22_descrlograd | character varying(40) |           |          | 
 it22_numero      | bigint                |           |          | 0
 it22_compl       | character varying(20) |           |          | 
 it22_matricri    | character varying(20) |           |          | 
 it22_setorri     | character varying(40) |           |          | 
 it22_quadrari    | character varying(40) |           |          | 
 it22_loteri      | character varying(40) |           |          | 
Indexes:
    "itbidadosimovel_sequ_pk" PRIMARY KEY, btree (it22_sequencial)
Foreign-key constraints:
    "itbidadosimovel_itbi_fk" FOREIGN KEY (it22_itbi) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "itbidadosimovelsetorloc" CONSTRAINT "itbidadosimovelsetorloc_itbidadosimovel_fk" FOREIGN KEY (it29_itbidadosimovel) REFERENCES itbidadosimovel(it22_sequencial) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao    |  dataincl  |     rotulo      
--------+------------------------------------------+-----------------+------------+-----------------
   1540 | itbidadosimovel                          | Dados do imovel | 2006-06-13 | Dados do imovel

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |        descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+-------------------------+------------------------
   9001 | it22_sequencial                          | int4                                     | Sequencia               | Sequencia
   9002 | it22_itbi                                | int8                                     | Número da guia de ITBI  | Número da guia de ITBI
   9003 | it22_setor                               | char(4)                                  | Codigo do Setor         | Setor
   9004 | it22_quadra                              | char(4)                                  | Identificacao da Quadra | Quadra
   9005 | it22_lote                                | char(4)                                  | Identificacao do Lote   | Lote
   9006 | it22_descrlograd                         | varchar(40)                              | Descrição do Logradouro | Logradouro
   9007 | it22_numero                              | int8                                     | Número                  | Número
   9008 | it22_compl                               | varchar(20)                              | Complemento             | Complemento
  13531 | it22_matricri                            | varchar(20)                              | Matrícula do RI         | Matrícula do RI
  13533 | it22_quadrari                            | varchar(4)                               | Quadra no RI            | Quadra no RI
  13534 | it22_loteri                              | varchar(4)                               | Lote no RI              | Lote no RI

```

# Exemplo

`select * from itbidadosimovel limit 1`

```sql

-[ RECORD 1 ]----+--------------
it22_sequencial  | 500000
it22_itbi        | 523251
it22_setor       | 6563
it22_quadra      | 4470 
it22_lote        | 0180      
it22_descrlograd | NOVA FRIBURGO
it22_numero      | 0
it22_compl       | 
it22_matricri    | 
it22_setorri     | 
it22_quadrari    | 
it22_loteri      | 

```