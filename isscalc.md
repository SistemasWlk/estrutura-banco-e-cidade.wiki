# Estrutura

```sql

                     Table "issqn.isscalc"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 q01_anousu | integer          |           | not null | 0
 q01_inscr  | integer          |           | not null | 0
 q01_cadcal | integer          |           | not null | 0
 q01_recei  | integer          |           | not null | 0
 q01_numpre | integer          |           | not null | 0
 q01_valor  | double precision |           |          | 0
 q01_manual | text             |           |          | 
Indexes:
    "isscalc_ae_insc_cadc_rece_nump_pk" PRIMARY KEY, btree (q01_anousu, q01_inscr, q01_cadcal, q01_recei, q01_numpre)
    "isscalc_numpre_in" btree (q01_numpre)
Foreign-key constraints:
    "isscalc_cadcal_fk" FOREIGN KEY (q01_cadcal) REFERENCES cadcalc(q85_codigo) MATCH FULL DEFERRABLE
    "isscalc_inscr_fk" FOREIGN KEY (q01_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
    "isscalc_recei_fk" FOREIGN KEY (q01_recei) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON isscalc FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao               | sigla |  dataincl  
--------+------------------------------------------+--------------------------------------+-------+------------
     61 | isscalc                                  | informacoes sobre o calculo do issqn | q01   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao     |      rotulo       
--------+------------------------------------------+------------------------------------------+-------------------+-------------------
    310 | q01_anousu                               | int4                                     | ano               | ano
    311 | q01_inscr                                | int4                                     | inscricao         | inscricao
    312 | q01_cadcal                               | int4                                     | codigo do calculo | codigo do calculo
    313 | q01_recei                                | int4                                     | codigo da receita | codigo da receita
    314 | q01_numpre                               | int4                                     | numpre            | numpre
    315 | q01_valor                                | float8                                   | valor             | valor
   6455 | q01_manual                               | text                                     | Log do calculo    | Log do calculo

```

# Exemplo

`select * from isscalc limit 1`

```sql

-[ RECORD 1 ]-------
q01_anousu | 2011
q01_inscr  | 40932
q01_cadcal | 2
q01_recei  | 112
q01_numpre | 1572565
q01_valor  | 3
q01_manual | 

```