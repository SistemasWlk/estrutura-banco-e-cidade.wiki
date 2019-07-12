# Estrutura

```sql

                    Table "caixa.recibopaga"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 k00_numcgm | integer          |           |          | 0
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
 k00_numnov | integer          |           |          | 0
Indexes:
    "recibopaga_numcgm_in" btree (k00_numcgm)
    "recibopaga_numn_con_in" btree (k00_numnov, k00_conta)
    "recibopaga_numnov_in" btree (k00_numnov)
    "recibopaga_numpre_numpar_in" btree (k00_numpre, k00_numpar)
    "recibopaga_numpre_numpar_receit_in" btree (k00_numpre, k00_numpar, k00_receit)
Foreign-key constraints:
    "recibopaga_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    "recibopaga_receit_fk" FOREIGN KEY (k00_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE
Triggers:
    tg_recibopaga_inc AFTER INSERT ON recibopaga FOR EACH ROW EXECUTE PROCEDURE fc_recibopaga_inc()
    tg_recibopaga_update BEFORE UPDATE ON recibopaga FOR EACH ROW EXECUTE PROCEDURE fc_recibopaga_update()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                  descricao                  | sigla |  dataincl  |      rotulo      
--------+------------------------------------------+---------------------------------------------+-------+------------+------------------
    211 | recibopaga                               | Constrole dos recibo baixados na tesouraria | k00   | 2003-01-01 | Pagamento Recibo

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
   2129 | k00_numnov                               | int4                                     | Código auxiliar de arrecadacao, gerado na emissão de recibo na consulta geral financeira                   | Codigo Auxiliar

```

# Exemplo

`select * from recibopaga limit 1`

```sql

-[ RECORD 1 ]----------
k00_numcgm | 13626
k00_dtoper | 2011-11-14
k00_receit | 279
k00_hist   | 170
k00_valor  | 47
k00_dtvenc | 2011-11-16
k00_numpre | 6508465
k00_numpar | 1
k00_numtot | 4
k00_numdig | 0
k00_conta  | 0
k00_dtpaga | 2011-11-16
k00_numnov | 6513704

```