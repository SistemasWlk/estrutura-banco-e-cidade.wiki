# Estrutura

```sql

                          Table "divida.termo"
    Column    |          Type          | Collation | Nullable | Default 
--------------+------------------------+-----------+----------+---------
 v07_parcel   | integer                |           | not null | 0
 v07_dtlanc   | date                   |           |          | 
 v07_valor    | double precision       |           |          | 0
 v07_numpre   | integer                |           |          | 0
 v07_totpar   | integer                |           |          | 0
 v07_vlrpar   | double precision       |           |          | 0
 v07_dtvenc   | date                   |           |          | 
 v07_vlrent   | double precision       |           |          | 0
 v07_datpri   | date                   |           |          | 
 v07_vlrmul   | double precision       |           |          | 0
 v07_vlrjur   | double precision       |           |          | 0
 v07_perjur   | double precision       |           |          | 0
 v07_permul   | double precision       |           |          | 0
 v07_login    | integer                |           | not null | 1
 v07_mtermo   | oid                    |           |          | 
 v07_numcgm   | integer                |           | not null | 0
 v07_hist     | character varying(200) |           |          | 
 v07_ultpar   | double precision       |           |          | 0
 v07_desconto | integer                |           | not null | 0
 v07_descjur  | double precision       |           |          | 0
 v07_descmul  | double precision       |           |          | 0
 v07_situacao | integer                |           |          | 0
 v07_instit   | integer                |           | not null | 
 v07_vlrhis   | double precision       |           |          | 
 v07_vlrcor   | double precision       |           |          | 
 v07_vlrdes   | double precision       |           |          | 
 v07_desccor  | double precision       |           |          | 
Indexes:
    "termo_parc_pk" PRIMARY KEY, btree (v07_parcel)
    "termo_numpre_in" UNIQUE, btree (v07_numpre)
    "termo_dtlanc_in" btree (v07_dtlanc)
    "termo_instit_in" btree (v07_instit)
    "termo_login_in" btree (v07_login)
    "termo_numcgm_in" btree (v07_numcgm)
Foreign-key constraints:
    "termo_desconto_fk" FOREIGN KEY (v07_desconto) REFERENCES cadtipoparc(k40_codigo) MATCH FULL DEFERRABLE
    "termo_instit_fk" FOREIGN KEY (v07_instit) REFERENCES db_config(codigo) DEFERRABLE
    "termo_login_fk" FOREIGN KEY (v07_login) REFERENCES db_usuarios(id_usuario)
    "termo_numcgm_fk" FOREIGN KEY (v07_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "certter" CONSTRAINT "certter_parcel_fk" FOREIGN KEY (v14_parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termoanu" CONSTRAINT "termoanu_parcel_fk" FOREIGN KEY (v09_parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termocontrib" CONSTRAINT "termocontrib_parcel_fk" FOREIGN KEY (parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termodiv" CONSTRAINT "termodiv_parcel_fk" FOREIGN KEY (parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termodiver" CONSTRAINT "termodiver_parcel_fk" FOREIGN KEY (dv10_parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termoini" CONSTRAINT "termoini_parcel_fk" FOREIGN KEY (parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termoprotprocesso" CONSTRAINT "termoprotprocesso_termo_fk" FOREIGN KEY (v27_termo) REFERENCES termo(v07_parcel) DEFERRABLE
    TABLE "termoreparc" CONSTRAINT "termoreparc_parcel_fk" FOREIGN KEY (v08_parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    TABLE "termosimula" CONSTRAINT "termosimula_parcel_fk" FOREIGN KEY (v21_parcel) REFERENCES termo(v07_parcel) DEFERRABLE
Triggers:
    tg_termo_inc BEFORE INSERT ON termo FOR EACH ROW EXECUTE PROCEDURE fc_termo_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao   | sigla |  dataincl  
--------+------------------------------------------+---------------+-------+------------
    103 | termo                                    | parcelamentos | v07   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                descricao                |               rotulo               
--------+------------------------------------------+------------------------------------------+-----------------------------------------+------------------------------------
    537 | v07_parcel                               | int4                                     | Código do Parcelamento                  | Parcelamento
    538 | v07_dtlanc                               | date                                     | data de lancamento do parcelamento      | data de lancamento do parcelamento
    539 | v07_valor                                | float8                                   | valor do parcelamento                   | valor do parcelamento
    540 | v07_numpre                               | int4                                     | numpre do parcelamento                  | numpre do parcelamento
    541 | v07_totpar                               | int4                                     | total de parcelas                       | total de parcelas
    542 | v07_vlrpar                               | float8                                   | valor das parcelas                      | valor das parcelas
    543 | v07_dtvenc                               | date                                     | data de vencimento                      | data de vencimento
    544 | v07_vlrent                               | float8                                   | valor da entrada                        | valor da entrada
    545 | v07_datpri                               | date                                     | data da primeira parcela                | data da primeira parcela
    546 | v07_vlrmul                               | float8                                   | valor da multa                          | valor da multa
    547 | v07_vlrjur                               | float8                                   | valor dos juros                         | valor dos juros
    548 | v07_perjur                               | float8                                   | percentual dos juros                    | percentual dos juros
    549 | v07_permul                               | float8                                   | percentual das multas                   | percentual das multas
    550 | v07_login                                | int4                                     | login do usuario que fez o parcelamento | login
    551 | v07_mtermo                               | oid                                      | texto do termo                          | termo
    552 | v07_numcgm                               | int4                                     | CGM Responsável pelo Parcelamento       | CGM Responsável
    553 | v07_hist                                 | varchar(130)                             | historico                               | historico
   8641 | v07_ultpar                               | float8                                   | Valor da ultima parcela                 | Valor da ultima parcela
   8642 | v07_desconto                             | int4                                     | Código do desconto                      | Código do desconto
   8643 | v07_descjur                              | float8                                   | Desconto nos juros                      | Desconto nos juros
   8644 | v07_descmul                              | float8                                   | Desconto na multa                       | Desconto na multa
   9552 | v07_situacao                             | int4                                     | Situacao do termo.\r                   +| Situacao
        |                                          |                                          | 1 - Ativo\r                            +| 
        |                                          |                                          | 2 - Anulado\r                          +| 
        |                                          |                                          | 3 - Reparcelado                         | 
  10577 | v07_instit                               | int4                                     | Código da Instituição                   | Cod. Instituição
  10786 | v07_vlrhis                               | float8                                   | Valor Histórico                         | Valor Histórico
  10787 | v07_vlrcor                               | float8                                   | Valor Corrigido                         | Valor Corrigido
  10788 | v07_vlrdes                               | float8                                   | Valor Desconto                          | Valor Desconto

```

# Exemplo

`select * from termo limit 1`

```sql

-[ RECORD 1 ]+-----------
v07_parcel   | 2000043
v07_dtlanc   | 2011-10-18
v07_valor    | 430.79
v07_numpre   | 6501072
v07_totpar   | 6
v07_vlrpar   | 71.76
v07_dtvenc   | 2011-12-30
v07_vlrent   | 72
v07_datpri   | 2011-11-30
v07_vlrmul   | 39.16
v07_vlrjur   | 156.59
v07_perjur   | 0
v07_permul   | 0
v07_login    | 128
v07_mtermo   | 
v07_numcgm   | 148663
v07_hist     | 
v07_ultpar   | 71.74
v07_desconto | 3
v07_descjur  | 80
v07_descmul  | 80
v07_situacao | 1
v07_instit   | 1
v07_vlrhis   | 224.33
v07_vlrcor   | 391.63
v07_vlrdes   | 0
v07_desccor  | 0

```