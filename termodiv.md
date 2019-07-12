# Estrutura

```sql

                    Table "divida.termodiv"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 parcel     | integer          |           | not null | 0
 coddiv     | integer          |           | not null | 0
 valor      | double precision |           |          | 0
 juros      | double precision |           |          | 0
 multa      | double precision |           |          | 0
 desconto   | double precision |           |          | 0
 total      | double precision |           |          | 0
 numpreant  | integer          |           |          | 0
 v77_perc   | double precision |           |          | 0
 vlrcor     | double precision |           |          | 0
 vlrdescjur | double precision |           |          | 0
 vlrdescmul | double precision |           |          | 0
 vlrdesccor | double precision |           |          | 
Indexes:
    "termodiv_parc_codd_pk" PRIMARY KEY, btree (parcel, coddiv)
    "termodiv_coddiv_in" btree (coddiv)
Foreign-key constraints:
    "termodiv_coddiv_fk" FOREIGN KEY (coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    "termodiv_parcel_fk" FOREIGN KEY (parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao     |  dataincl  
--------+------------------------------------------+------------------+------------
    104 | termodiv                                 | dividas do termo | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                         descricao                          |                rotulo                
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------+--------------------------------------
    554 | parcel                                   | int4                                     | codigo do parcelamento                                     | Parcelamento
    555 | coddiv                                   | int4                                     | codigo da divida                                           | codigo da divida
    556 | valor                                    | float8                                   | valor                                                      | valor
    557 | juros                                    | float8                                   | juros                                                      | juros
    558 | multa                                    | float8                                   | multa                                                      | multa
    559 | desconto                                 | float8                                   | desconto                                                   | desconto
    561 | total                                    | float8                                   | total                                                      | total
    562 | numpreant                                | int4                                     | numpre anterior para uso em casos de cancelamento          | numpreant
   2435 | v77_perc                                 | float8                                   | percentua que a divida representa no total do parcelamento | percentual da divida no parcelamento
   5754 | vlrcor                                   | float8                                   | Valor corrigido                                            | Valor corrigido
   9143 | vlrdescjur                               | float8                                   | Valor do Desconto dos Juros                                | Desconto Juros
   9144 | vlrdescmul                               | float8                                   | Valor do Desconto da Multa                                 | Desconto Multa

```

# Exemplo

`select * from termodiv limit 1`

```sql

-[ RECORD 1 ]-----
parcel     | 95039
coddiv     | 1076
valor      | 80.82
juros      | 0
multa      | 0
desconto   | 0
total      | 80.82
numpreant  | 0
v77_perc   | 0
vlrcor     | 80.82
vlrdescjur | 0
vlrdescmul | 0
vlrdesccor | 0

```