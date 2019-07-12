# Estrutura

```sql

                      Table "divida.termodiver"
     Column      |       Type       | Collation | Nullable | Default 
-----------------+------------------+-----------+----------+---------
 dv10_parcel     | integer          |           | not null | 0
 dv10_coddiver   | integer          |           | not null | 0
 dv10_valor      | double precision |           |          | 0
 dv10_juros      | double precision |           |          | 0
 dv10_multa      | double precision |           |          | 0
 dv10_desconto   | double precision |           |          | 0
 dv10_total      | double precision |           |          | 0
 dv10_numpreant  | integer          |           |          | 0
 dv10_perc       | double precision |           |          | 0
 dv10_vlrcor     | double precision |           |          | 0
 dv10_vlrdescjur | double precision |           |          | 0
 dv10_vlrdescmul | double precision |           |          | 0
Indexes:
    "termodiver_parc_codd_pk" PRIMARY KEY, btree (dv10_parcel, dv10_coddiver)
Foreign-key constraints:
    "termodiver_coddiver_fk" FOREIGN KEY (dv10_coddiver) REFERENCES diversos(dv05_coddiver) MATCH FULL DEFERRABLE
    "termodiver_parcel_fk" FOREIGN KEY (dv10_parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                              descricao                              | sigla |  dataincl  |          rotulo          
--------+------------------------------------------+---------------------------------------------------------------------+-------+------------+--------------------------
    523 | termodiver                               | Lista dos diversos do parcelamento com suas respectivas informacoes | dv10  | 2004-05-04 | Diversos do parcelamento

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                      descricao                       |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------------------------------------+------------------------
   3605 | dv10_parcel                              | int4                                     | Código do Parcelamento                               | Código do Parcelamento
   3606 | dv10_coddiver                            | int4                                     | Código do diversos                                   | Código do diversos
   3607 | dv10_valor                               | float8                                   | Valor                                                | Valor
   3608 | dv10_juros                               | float8                                   | Juros                                                | Juros
   3609 | dv10_multa                               | float8                                   | Multa                                                | Multa
   3610 | dv10_desconto                            | float8                                   | Desconto                                             | Desconto
   3611 | dv10_total                               | float8                                   | Total                                                | Total
   3612 | dv10_numpreant                           | int4                                     | Numpre anterior                                      | Numpre anterior
   3613 | dv10_perc                                | float8                                   | Percentual deste diversos em relacao ao parcelamento | Percentual
   7218 | dv10_vlrcor                              | float8                                   | Valor corrigido                                      | Valor corrigido
   9141 | dv10_vlrdescjur                          | float8                                   | Valor do Desconto dos Juros                          | Valor Desconto Juros
   9142 | dv10_vlrdescmul                          | float8                                   | Valor do Desconto da Multa                           | Valor Desconto Multa

```

# Exemplo

`select * from termodiver limit 1`

```sql

-[ RECORD 1 ]---+--------
dv10_parcel     | 2000001
dv10_coddiver   | 7
dv10_valor      | 7422.6
dv10_juros      | 74.23
dv10_multa      | 742.26
dv10_desconto   | 0
dv10_total      | 8239.09
dv10_numpreant  | 6500006
dv10_perc       | 1
dv10_vlrcor     | 7422.6
dv10_vlrdescjur | 0
dv10_vlrdescmul | 0

```