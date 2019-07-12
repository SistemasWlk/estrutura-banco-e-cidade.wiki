# Estrutura

```sql

                    Table "divida.termoini"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 inicial    | integer          |           | not null | 0
 parcel     | integer          |           | not null | 0
 numpreant  | integer          |           |          | 0
 valor      | double precision |           |          | 0
 juros      | double precision |           |          | 0
 multa      | double precision |           |          | 0
 desconto   | double precision |           |          | 0
 total      | double precision |           |          | 0
 vlrcor     | double precision |           |          | 0
 v61_perc   | double precision |           |          | 0
 vlrdescjur | double precision |           |          | 0
 vlrdescmul | double precision |           |          | 0
 vlrdesccor | double precision |           |          | 
Indexes:
    "termoini_parc_inic_pk" PRIMARY KEY, btree (parcel, inicial)
Foreign-key constraints:
    "termoini_inicial_fk" FOREIGN KEY (inicial) REFERENCES inicial(v50_inicial) DEFERRABLE
    "termoini_parcel_fk" FOREIGN KEY (parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |         descricao         |  dataincl  
--------+------------------------------------------+---------------------------+------------
    110 | termoini                                 | parcelamentos de iniciais | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                     descricao                     |     rotulo      
--------+------------------------------------------+------------------------------------------+---------------------------------------------------+-----------------
   7411 | inicial                                  | int4                                     | Inicial                                           | Inicial
    554 | parcel                                   | int4                                     | codigo do parcelamento                            | Parcelamento
    562 | numpreant                                | int4                                     | numpre anterior para uso em casos de cancelamento | numpreant
    556 | valor                                    | float8                                   | valor                                             | valor
    557 | juros                                    | float8                                   | juros                                             | juros
    558 | multa                                    | float8                                   | multa                                             | multa
    559 | desconto                                 | float8                                   | desconto                                          | desconto
    561 | total                                    | float8                                   | total                                             | total
   5754 | vlrcor                                   | float8                                   | Valor corrigido                                   | Valor corrigido
   7413 | v61_perc                                 | float8                                   | Percentual                                        | Percentual
   9143 | vlrdescjur                               | float8                                   | Valor do Desconto dos Juros                       | Desconto Juros
   9144 | vlrdescmul                               | float8                                   | Valor do Desconto da Multa                        | Desconto Multa

```

# Exemplo

`select * from termoini limit 1`

```sql

-[ RECORD 1 ]-------
inicial    | 101901
parcel     | 2000043
numpreant  | 0
valor      | 327.9
juros      | 156.59
multa      | 39.16
desconto   | 0
total      | 430.79
vlrcor     | 391.63
v61_perc   | 1
vlrdescjur | 125.27
vlrdescmul | 31.32
vlrdesccor | 0

```