# Estrutura

```sql

                     Table "caixa.arrepaga"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 k00_numcgm | integer          |           | not null | 0
 k00_dtoper | date             |           |          | 
 k00_receit | integer          |           | not null | 0
 k00_hist   | integer          |           | not null | 0
 k00_valor  | double precision |           |          | 0
 k00_dtvenc | date             |           |          | 
 k00_numpre | integer          |           |          | 0
 k00_numpar | integer          |           |          | 0
 k00_numtot | integer          |           |          | 0
 k00_numdig | integer          |           |          | 0
 k00_conta  | integer          |           |          | 0
 k00_dtpaga | date             |           |          | 
Indexes:
    "arrepaga_conta_in" btree (k00_conta)
    "arrepaga_dtpaga_in" btree (k00_dtpaga)
    "arrepaga_numcgm_in" btree (k00_numcgm)
    "arrepaga_numpre_numpar_in" btree (k00_numpre, k00_numpar)
    "arrepaga_numpre_numpar_receit_in" btree (k00_numpre, k00_numpar, k00_receit)
    "arrepaga_numpre_receit_in" btree (k00_numpre, k00_receit)
Foreign-key constraints:
    "arrepaga_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    "arrepaga_numcgm_fk" FOREIGN KEY (k00_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "arrepaga_receit_fk" FOREIGN KEY (k00_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE
Triggers:
    tg_arrepaga_alt AFTER UPDATE ON arrepaga FOR EACH ROW EXECUTE PROCEDURE fc_arrepaga_alt()
    tg_arrepaga_inc AFTER INSERT ON arrepaga FOR EACH ROW EXECUTE PROCEDURE fc_arrepaga_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao              | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------+-------+------------
    139 | arrepaga                                 | tabela para armazenar valores pagos | k00   | 2003-09-29

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                 descricao                                                  |        rotulo        
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------------------------------------------------------+----------------------
    372 | k00_numcgm                               | int4                                     | cgm                                                                                                        | cgm
    373 | k00_dtoper                               | date                                     | Data de lançamento do détibo. O Sistema utiliza esta data para calcular a correção dos débitos tributários | DT.Lanc
    374 | k00_receit                               | int4                                     | Código da receita no sistema tributário.                                                                   | Receita
    375 | k00_hist                                 | int4                                     | Histórico do lançamento do cálculo                                                                         | Histórico de Cálculo
    376 | k00_valor                                | float8                                   | Valor de um determinado débito                                                                             | Valor
    377 | k00_dtvenc                               | date                                     | Data de vencimento de uma parcela                                                                          | DT.Venc
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito                                                             | Numpre
    362 | k00_numpar                               | int4                                     | Número que identifica a Parcela de um determinado débito                                                   | Parcela
    378 | k00_numtot                               | int4                                     | Total de parcelas de um determinado número de arrecadação que identifica um débito                         | Total de Parcelas
    379 | k00_numdig                               | int4                                     | Digito verificador do código de arrecadação. \r                                                           +| Digito
        |                                          |                                          | Formado: Numpre + Numpar + Numtot                                                                          | 
    736 | k00_conta                                | int4                                     | Código da conta referente ao pagamento                                                                     | Conta
    737 | k00_dtpaga                               | date                                     | Data em que foi efetuado o pagamento                                                                       | Data do pagamento

```

# Exemplo

`select * from arrepaga limit 1`

```sql

-[ RECORD 1 ]----------
k00_numcgm | 13708
k00_dtoper | 2009-01-01
k00_receit | 106
k00_hist   | 707
k00_valor  | 6000
k00_dtvenc | 2009-01-01
k00_numpre | 1222594
k00_numpar | 1
k00_numtot | 1
k00_numdig | 0
k00_conta  | 8
k00_dtpaga | 2009-08-21

```