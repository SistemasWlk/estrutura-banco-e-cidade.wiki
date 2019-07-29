# Estrutura

```sql

                           Table "itbi.itbiavalia"
        Column        |         Type         | Collation | Nullable | Default 
----------------------+----------------------+-----------+----------+---------
 it14_guia            | bigint               |           | not null | 0
 it14_dtvenc          | date                 |           |          | 
 it14_dtliber         | date                 |           |          | 
 it14_obs             | text                 |           |          | 
 it14_valoraval       | double precision     |           |          | 0
 it14_valorpaga       | double precision     |           |          | 0
 it14_valoravalter    | double precision     |           |          | 0
 it14_valoravalconstr | double precision     |           |          | 0
 it14_id_usuario      | integer              |           | not null | 0
 it14_hora            | character varying(5) |           |          | 
 it14_desc            | double precision     |           |          | 0
Indexes:
    "itbiavalia_guia_pk" PRIMARY KEY, btree (it14_guia)
Foreign-key constraints:
    "itbiavalia_guia_fk" FOREIGN KEY (it14_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE
    "itbiavalia_id_fk" FOREIGN KEY (it14_id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "itbialt" CONSTRAINT "itbialt_guia_fk" FOREIGN KEY (it30_guia) REFERENCES itbiavalia(it14_guia) DEFERRABLE
    TABLE "itbiavaliaformapagamentovalor" CONSTRAINT "itbiavaliaformapagamentovalor_itbiavalia_fk" FOREIGN KEY (it24_itbiavalia) REFERENCES itbiavalia(it14_guia) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |          descricao          |  dataincl  |           rotulo            
--------+------------------------------------------+-----------------------------+------------+-----------------------------
    868 | itbiavalia                               | tabela de avaliação do ITBI | 2004-10-13 | tabela de avaliação do ITBI

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                descricao                 |           rotulo            
--------+------------------------------------------+------------------------------------------+------------------------------------------+-----------------------------
   5529 | it14_guia                                | int8                                     | Número da guia de ITBI                   | Código da ITBI
   5530 | it14_dtvenc                              | date                                     | Data de vencimento                       | Data de Vencimento
   5531 | it14_dtliber                             | date                                     | Data da liberação                        | Data da liberação
   5534 | it14_obs                                 | text                                     | Observações da liberação                 | Observações
   5532 | it14_valoraval                           | float8                                   | Valor a vista da avaliação               | Valor Total a Vista 
   5533 | it14_valorpaga                           | float8                                   | Valor a Pagar                            | Valor a Pagar
   5535 | it14_valoravalter                        | float8                                   | Valor da avaliação do terreno            | Valor a Vista do Terreno
   5536 | it14_valoravalconstr                     | float8                                   | Valor a vista da avaliação da Construção | Valor a Vista da Construção
   5537 | it14_id_usuario                          | int4                                     | codigo do usuario                        | Cod. Usuário
   5538 | it14_hora                                | varchar(5)                               | Hora da liberação                        | Hora da liberação
   5539 | it14_desc                                | float8                                   | Desconto                                 | Desconto

```

# Exemplo

`select * from itbiavalia limit 1`

```sql

-[ RECORD 1 ]--------+-----------
it14_guia            | 1
it14_dtvenc          | 2011-11-12
it14_dtliber         | 2011-10-13
it14_obs             | 
it14_valoraval       | 125000
it14_valorpaga       | 1216
it14_valoravalter    | 0
it14_valoravalconstr | 0
it14_id_usuario      | 247
it14_hora            | 12:59
it14_desc            | 0

```