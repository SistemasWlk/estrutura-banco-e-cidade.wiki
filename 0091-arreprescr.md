# Estrutura

```sql

                      Table "caixa.arreprescr"
     Column     |       Type       | Collation | Nullable | Default 
----------------+------------------+-----------+----------+---------
 k30_numpre     | integer          |           |          | 0
 k30_numpar     | integer          |           |          | 0
 k30_numcgm     | integer          |           | not null | 0
 k30_dtoper     | date             |           |          | 
 k30_receit     | integer          |           | not null | 0
 k30_hist       | integer          |           | not null | 0
 k30_valor      | double precision |           |          | 0
 k30_dtvenc     | date             |           |          | 
 k30_numtot     | integer          |           |          | 0
 k30_numdig     | integer          |           |          | 0
 k30_tipo       | integer          |           |          | 0
 k30_tipojm     | integer          |           |          | 0
 k30_prescricao | integer          |           | not null | 0
 k30_vlrcorr    | double precision |           |          | 0
 k30_vlrjuros   | double precision |           |          | 0
 k30_multa      | double precision |           |          | 0
 k30_desconto   | double precision |           |          | 0
 k30_sequencial | integer          |           | not null | 
 k30_anulado    | boolean          |           |          | false
Indexes:
    "arreprescr_sequ_pk" PRIMARY KEY, btree (k30_sequencial)
    "arreprescr_numpre_numpar_in" btree (k30_numpre, k30_numpar)
    "arreprescr_numpre_numpar_receit_in" btree (k30_numpre, k30_numpar, k30_receit)
Foreign-key constraints:
    "arreprescr_hist_fk" FOREIGN KEY (k30_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    "arreprescr_numcgm_fk" FOREIGN KEY (k30_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "arreprescr_prescricao_fk" FOREIGN KEY (k30_prescricao) REFERENCES prescricao(k31_codigo) MATCH FULL DEFERRABLE
    "arreprescr_receit_fk" FOREIGN KEY (k30_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "prescricaoanulareg" CONSTRAINT "prescricaoanulareg_arreprescr_fk" FOREIGN KEY (k121_arreprescr) REFERENCES arreprescr(k30_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |            descricao            | sigla |  dataincl  |             rotulo              
--------+------------------------------------------+---------------------------------+-------+------------+---------------------------------
   1236 | arreprescr                               | Registros de debitos prescritos | k30   | 2010-12-07 | Registros de debitos prescritos

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                    descricao                                                    |        rotulo        
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------------------------------------+----------------------
  17635 | k30_sequencial                           | int4                                     | Sequencial                                                                                                      | Sequencial
   7437 | k30_numpre                               | int4                                     | Numpre                                                                                                          | Numpre
   7438 | k30_numpar                               | int4                                     | Parcela                                                                                                         | Parcela
   7439 | k30_numcgm                               | int4                                     | cgm                                                                                                             | cgm
   7440 | k30_dtoper                               | date                                     | Data de operacao                                                                                                | Data de operacao
   7441 | k30_receit                               | int4                                     | codigo da receita                                                                                               | codigo da receita
   7442 | k30_hist                                 | int4                                     | Codigo do historico de calculo para identificar o débito                                                        | Hist.Calc.
   7443 | k30_valor                                | float8                                   | Valor                                                                                                           | Valor
   7444 | k30_dtvenc                               | date                                     | Data de vencimento                                                                                              | Data de vencimento
   7445 | k30_numtot                               | int4                                     | Total de parcelas                                                                                               | Total de parcelas
   7446 | k30_numdig                               | int4                                     | Digito verificador                                                                                              | Digito verificador
   7447 | k30_tipo                                 | int4                                     | tipo de debito, para possibilitar e facilitar saber o tipo buscando na tabela arretipo onde estao as descricoes | tipo de debito
   7448 | k30_tipojm                               | int4                                     | Tipo de juro e multa                                                                                            | Tipo de juro e multa
   7453 | k30_prescricao                           | int4                                     | Código da prescricao                                                                                            | Código da prescricao
   7619 | k30_vlrcorr                              | float8                                   | Valor corrigido                                                                                                 | Valor corrigido
   7620 | k30_vlrjuros                             | float8                                   | Juros                                                                                                           | Juros
   7621 | k30_multa                                | float8                                   | Multa                                                                                                           | Multa
   7622 | k30_desconto                             | float8                                   | Desconto                                                                                                        | Desconto
  17634 | k30_anulado                              | bool                                     | Anulado                                                                                                         | Anulado

```

# Exemplo

`select * from arreprescr limit 1`

```sql

-[ RECORD 1 ]--+-----------
k30_numpre     | 3906146
k30_numpar     | 1
k30_numcgm     | 84830
k30_dtoper     | 2001-01-01
k30_receit     | 212
k30_hist       | 70
k30_valor      | 141.3
k30_dtvenc     | 2001-03-31
k30_numtot     | 1
k30_numdig     | 0
k30_tipo       | 5
k30_tipojm     | 0
k30_prescricao | 1
k30_vlrcorr    | 141.3
k30_vlrjuros   | 0
k30_multa      | 0
k30_desconto   | 0
k30_sequencial | 1
k30_anulado    | f

```