# Estrutura

```sql

                       Table "caixa.histcalc"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 k01_codigo | integer               |           | not null | 0
 k01_descr  | character varying(20) |           |          | 
 k01_tipo   | character(5)          |           |          | 
Indexes:
    "histcalc_codi_pk" PRIMARY KEY, btree (k01_codigo)
Referenced by:
    TABLE "aguaconsumotipo" CONSTRAINT "aguaconsumotipo_codhist_fk" FOREIGN KEY (x25_codhist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "aguadescarrecad" CONSTRAINT "aguadescarrecad_hist_fk" FOREIGN KEY (x35_hist) REFERENCES histcalc(k01_codigo)
    TABLE "aguadescarrehist" CONSTRAINT "aguadescarrehist_hist_fk" FOREIGN KEY (x36_hist) REFERENCES histcalc(k01_codigo)
    TABLE "arrecad" CONSTRAINT "arrecad_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "arrecant" CONSTRAINT "arrecant_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "arrecantpgtoparcial" CONSTRAINT "arrecantpgtoparcial_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo)
    TABLE "arreforo" CONSTRAINT "arreforo_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "arrehist" CONSTRAINT "arrehist_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "arreold" CONSTRAINT "arreold_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "arrepaga" CONSTRAINT "arrepaga_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "arreprescr" CONSTRAINT "arreprescr_hist_fk" FOREIGN KEY (k30_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "cadvenc" CONSTRAINT "cadvenc_hist_fk" FOREIGN KEY (q82_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "cadvencdesc" CONSTRAINT "cadvencdesc_hist_fk" FOREIGN KEY (q92_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "confvencissqnvariavel" CONSTRAINT "confvencissqnvariavel_hist_fk" FOREIGN KEY (q144_hist) REFERENCES histcalc(k01_codigo)
    TABLE "db_confplan" CONSTRAINT "db_confplan_hist_fk" FOREIGN KEY (w10_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "parcontrib" CONSTRAINT "parcontrib_hist_fk" FOREIGN KEY (d12_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "pardiv" CONSTRAINT "pardiv_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "pardiver" CONSTRAINT "pardiver_hist_fk" FOREIGN KEY (dv08_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "parfiscal" CONSTRAINT "parfiscal_hist_fk" FOREIGN KEY (y32_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "parissqn" CONSTRAINT "parissqn_histsemmov_fk" FOREIGN KEY (q60_histsemmov) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "procdiver" CONSTRAINT "procdiver_hist_fk" FOREIGN KEY (dv09_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "proced" CONSTRAINT "proced_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "recibo" CONSTRAINT "recibo_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "recibopaga" CONSTRAINT "recibopaga_hist_fk" FOREIGN KEY (k00_hist) REFERENCES histcalc(k01_codigo) MATCH FULL DEFERRABLE
    TABLE "termosimulareg" CONSTRAINT "termosimulareg_hist_fk" FOREIGN KEY (v23_hist) REFERENCES histcalc(k01_codigo) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao       | sigla |  dataincl  
--------+------------------------------------------+-----------------------+-------+------------
     73 | histcalc                                 | historicos de calculo | k01   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                        descricao                         |              rotulo               
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------+-----------------------------------
    369 | k01_codigo                               | int4                                     | Codigo do historico de calculo para identificar o débito | Hist.Calc.
    370 | k01_descr                                | varchar(20)                              | Descricao do historico de calculo                        | Descricao do historico de calculo
    371 | k01_tipo                                 | char(5)                                  | Tipo do historico de calculo                             | Tipo do historico de calculo

```

# Exemplo

`select * from histcalc limit 1`

```sql

-[ RECORD 1 ]------------
k01_codigo | 400
k01_descr  | RECIBO JUROS
k01_tipo   | 

```