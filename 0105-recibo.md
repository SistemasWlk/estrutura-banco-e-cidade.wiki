# Estrutura

```sql

                       Table "caixa.recibo"
    Column     |       Type       | Collation | Nullable | Default 
---------------+------------------+-----------+----------+---------
 k00_numcgm    | integer          |           | not null | 0
 k00_dtoper    | date             |           |          | 
 k00_receit    | integer          |           | not null | 0
 k00_hist      | integer          |           | not null | 0
 k00_valor     | double precision |           |          | 0
 k00_dtvenc    | date             |           |          | 
 k00_numpre    | integer          |           |          | 0
 k00_numpar    | integer          |           |          | 0
 k00_numtot    | integer          |           |          | 0
 k00_numdig    | integer          |           |          | 0
 k00_tipo      | integer          |           | not null | 0
 k00_tipojm    | integer          |           |          | 0
 k00_codsubrec | integer          |           |          | 0
 k00_numnov    | integer          |           |          | 0
Indexes:
    "recibo_codsubrec_in" btree (k00_codsubrec)
    "recibo_numcgm_in" btree (k00_numcgm)
    "recibo_numpre_numpar_in" btree (k00_numpre, k00_numpar)
    "recibo_numpre_numpar_receit_in" btree (k00_numpre, k00_numpar, k00_receit)
Foreign-key constraints:
    "recibo_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    "recibo_numcgm_fk" FOREIGN KEY (k00_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "recibo_receit_fk" FOREIGN KEY (k00_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE
    "recibo_tipo_fk" FOREIGN KEY (k00_tipo) REFERENCES arretipo(k00_tipo) MATCH FULL DEFERRABLE
Triggers:
    tg_recibo_inc AFTER INSERT ON recibo FOR EACH ROW EXECUTE PROCEDURE fc_recibo_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao |  dataincl  
--------+------------------------------------------+-----------+------------
     92 | recibo                                   | recibo    | 2007-09-14

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                    descricao                                                    |        rotulo        
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------------------------------------+----------------------
    372 | k00_numcgm                               | int4                                     | cgm                                                                                                             | cgm
    373 | k00_dtoper                               | date                                     | Data de lançamento do détibo. O Sistema utiliza esta data para calcular a correção dos débitos tributários      | DT.Lanc
    374 | k00_receit                               | int4                                     | Código da receita no sistema tributário.                                                                        | Receita
    375 | k00_hist                                 | int4                                     | Histórico do lançamento do cálculo                                                                              | Histórico de Cálculo
    376 | k00_valor                                | float8                                   | Valor de um determinado débito                                                                                  | Valor
    377 | k00_dtvenc                               | date                                     | Data de vencimento de uma parcela                                                                               | DT.Venc
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito                                                                  | Numpre
    362 | k00_numpar                               | int4                                     | Número que identifica a Parcela de um determinado débito                                                        | Parcela
    378 | k00_numtot                               | int4                                     | Total de parcelas de um determinado número de arrecadação que identifica um débito                              | Total de Parcelas
    379 | k00_numdig                               | int4                                     | Digito verificador do código de arrecadação. \r                                                                +| Digito
        |                                          |                                          | Formado: Numpre + Numpar + Numtot                                                                               | 
    380 | k00_tipo                                 | int4                                     | tipo de débito, para possibilitar e facilitar saber o tipo buscando na tabela arretipo onde estao as descricões | Tipo de Débito
    381 | k00_tipojm                               | int4                                     | tipo de juro e multa                                                                                            | tipo de juro e multa
   2487 | k00_codsubrec                            | int4                                     | Código da Taxa.                                                                                                 | Código da Taxa
   2129 | k00_numnov                               | int4                                     | Código auxiliar de arrecadacao, gerado na emissão de recibo na consulta geral financeira                        | Codigo Auxiliar

```

# Exemplo

`select * from recibo limit 1`

```sql

-[ RECORD 1 ]-+-----------
k00_numcgm    | 4455
k00_dtoper    | 2011-08-23
k00_receit    | 190
k00_hist      | 502
k00_valor     | 18.9
k00_dtvenc    | 2011-08-23
k00_numpre    | 146
k00_numpar    | 1
k00_numtot    | 1
k00_numdig    | 6
k00_tipo      | 11
k00_tipojm    | 0
k00_codsubrec | 4
k00_numnov    | 0

```