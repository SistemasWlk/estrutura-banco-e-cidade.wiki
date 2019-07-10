# Estrutura

```sql

                     Table "caixa.arrecad"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 k00_numpre | integer          |           |          | 0
 k00_numpar | integer          |           |          | 0
 k00_numcgm | integer          |           | not null | 0
 k00_dtoper | date             |           |          | 
 k00_receit | integer          |           | not null | 0
 k00_hist   | integer          |           | not null | 0
 k00_valor  | double precision |           |          | 0
 k00_dtvenc | date             |           |          | 
 k00_numtot | integer          |           |          | 0
 k00_numdig | integer          |           |          | 0
 k00_tipo   | integer          |           | not null | 0
 k00_tipojm | integer          |           |          | 0
Indexes:
    "arrecad_numcgm_in" btree (k00_numcgm)
    "arrecad_numpre_numpar_in" btree (k00_numpre, k00_numpar)
    "arrecad_numpre_numpar_receit_in" btree (k00_numpre, k00_numpar, k00_receit)
    "arrecad_numpre_receit_in" btree (k00_numpre, k00_receit)
    "arrecad_tipo_in" btree (k00_tipo)
Foreign-key constraints:
    "arrecad_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    "arrecad_numcgm_fk" FOREIGN KEY (k00_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "arrecad_receit_fk" FOREIGN KEY (k00_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE
    "arrecad_tipo_fk" FOREIGN KEY (k00_tipo) REFERENCES arretipo(k00_tipo) MATCH FULL DEFERRABLE
Triggers:
    tg_arrecad_alt AFTER UPDATE ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_alt()
    tg_arrecad_exc AFTER DELETE ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_exc()
    tg_arrecad_inc AFTER INSERT ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_inc()
    tg_arrecad_informacaodebito AFTER INSERT ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_informacaodebito()
    tg_arrecad_instit_alt AFTER UPDATE ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_instit_alt()
    tg_arrecad_jafter_alt AFTER UPDATE ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_after_inc()
    tg_arrecad_jafter_inc AFTER INSERT ON arrecad FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_after_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao | sigla |  dataincl  
--------+------------------------------------------+-----------+-------+------------
     74 | arrecad                                  | debitos   | k00   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                    descricao                                                    |        rotulo        
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------------------------------------+----------------------
    362 | k00_numpar                               | int4                                     | Número que identifica a Parcela de um determinado débito                                                        | Parcela
    372 | k00_numcgm                               | int4                                     | cgm                                                                                                             | cgm
    373 | k00_dtoper                               | date                                     | Data de lançamento do détibo. O Sistema utiliza esta data para calcular a correção dos débitos tributários      | DT.Lanc
    374 | k00_receit                               | int4                                     | Código da receita no sistema tributário.                                                                        | Receita
    375 | k00_hist                                 | int4                                     | Histórico do lançamento do cálculo                                                                              | Histórico de Cálculo
    376 | k00_valor                                | float8                                   | Valor de um determinado débito                                                                                  | Valor
    377 | k00_dtvenc                               | date                                     | Data de vencimento de uma parcela                                                                               | DT.Venc
    378 | k00_numtot                               | int4                                     | Total de parcelas de um determinado número de arrecadação que identifica um débito                              | Total de Parcelas
    379 | k00_numdig                               | int4                                     | Digito verificador do código de arrecadação. \r                                                                +| Digito
        |                                          |                                          | Formado: Numpre + Numpar + Numtot                                                                               | 
    380 | k00_tipo                                 | int4                                     | tipo de débito, para possibilitar e facilitar saber o tipo buscando na tabela arretipo onde estao as descricões | Tipo de Débito
    381 | k00_tipojm                               | int4                                     | tipo de juro e multa                                                                                            | tipo de juro e multa
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito                                                                  | Numpre

```

# Exemplo

`select * from arrecad limit 1`

```sql

-[ RECORD 1 ]----------
k00_numpre | 9125005
k00_numpar | 5
k00_numcgm | 109295
k00_dtoper | 2011-01-03
k00_receit | 179
k00_hist   | 70
k00_valor  | 32.5
k00_dtvenc | 2011-06-20
k00_numtot | 6
k00_numdig | 1
k00_tipo   | 34
k00_tipojm | 0

```