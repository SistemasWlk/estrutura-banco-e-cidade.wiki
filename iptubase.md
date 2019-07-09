# Estrutura

```sql

                   Table "cadastro.iptubase"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 j01_matric | integer          |           | not null | 0
 j01_numcgm | integer          |           | not null | 0
 j01_idbql  | integer          |           |          | 0
 j01_baixa  | date             |           |          | 
 j01_codave | integer          |           |          | 0
 j01_fracao | double precision |           |          | 100
Indexes:
    "iptubase_matr_pk" PRIMARY KEY, btree (j01_matric)
    "iptubase_idbql_in" btree (j01_idbql)
    "iptubase_num_in" btree (j01_numcgm)
Foreign-key constraints:
    "iptubase_idbql_fk" FOREIGN KEY (j01_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    "iptubase_numcgm_fk" FOREIGN KEY (j01_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "arrematric" CONSTRAINT "arrematric_matric_fk" FOREIGN KEY (k00_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "automatric" CONSTRAINT "automatric_matric_fk" FOREIGN KEY (y53_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "averba" CONSTRAINT "averba_matric_fk" FOREIGN KEY (j55_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "averbacao" CONSTRAINT "averbacao_matric_fk" FOREIGN KEY (j75_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "certidaomatric" CONSTRAINT "certidaomatric_matric_fk" FOREIGN KEY (p47_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "constrescr" CONSTRAINT "constrescr_matric_fk" FOREIGN KEY (j52_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "contrib" CONSTRAINT "contrib_matric_fk" FOREIGN KEY (d07_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "debcontapedidomatric" CONSTRAINT "debcontapedidomatric_matric_fk" FOREIGN KEY (d68_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "declaracaoquitacaomatric" CONSTRAINT "declaracaoquitacaomatric_matric_fk" FOREIGN KEY (ar33_matric) REFERENCES iptubase(j01_matric)
    TABLE "devedores" CONSTRAINT "devedores_matric_fk" FOREIGN KEY (matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "divcontr" CONSTRAINT "divcontr_matric_fk" FOREIGN KEY (v01_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "divmatric" CONSTRAINT "divmatric_matric_fk" FOREIGN KEY (v01_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "emissaogeralmatricula" CONSTRAINT "emissaogeralmatricula_matric_fk" FOREIGN KEY (tr03_matric) REFERENCES iptubase(j01_matric)
    TABLE "fiscalmatric" CONSTRAINT "fiscalmatric_matric_fk" FOREIGN KEY (y35_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "histocorrenciamatric" CONSTRAINT "histocorrenciamatric_matric_fk" FOREIGN KEY (ar25_matric) REFERENCES iptubase(j01_matric)
    TABLE "imobil" CONSTRAINT "imobil_matric_fk" FOREIGN KEY (j44_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptuant" CONSTRAINT "iptuant_matric_fk" FOREIGN KEY (j40_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptubaixa" CONSTRAINT "iptubaixa_matric_fk" FOREIGN KEY (j02_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptubasecondominio" CONSTRAINT "iptubasecondominio_matric_fk" FOREIGN KEY (j108_matric) REFERENCES iptubase(j01_matric) DEFERRABLE
    TABLE "iptubasepredio" CONSTRAINT "iptubasepredio_matric_fk" FOREIGN KEY (j109_matric) REFERENCES iptubase(j01_matric) DEFERRABLE
    TABLE "iptubaseregimovel" CONSTRAINT "iptubaseregimovel_matric_fk" FOREIGN KEY (j04_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptucalc" CONSTRAINT "iptucalc_matric_fk" FOREIGN KEY (j23_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptucalclogmat" CONSTRAINT "iptucalclogmat_matric_fk" FOREIGN KEY (j28_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptucalcpadrao" CONSTRAINT "iptucalcpadrao_matric_fk" FOREIGN KEY (j10_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptucalv" CONSTRAINT "iptucalv_matric_fk" FOREIGN KEY (j21_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptuconstr" CONSTRAINT "iptuconstr_matric_fk" FOREIGN KEY (j39_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptudiversos" CONSTRAINT "iptudiversos_matric_fk" FOREIGN KEY (j80_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptuender" CONSTRAINT "iptuender_matric_fk" FOREIGN KEY (j43_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptufrac" CONSTRAINT "iptufrac_matric_fk" FOREIGN KEY (j25_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptuisen" CONSTRAINT "iptuisen_matric_fk" FOREIGN KEY (j46_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptumatzonaentrega" CONSTRAINT "iptumatzonaentrega_matric_fk" FOREIGN KEY (j86_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptunaogeracarnematric" CONSTRAINT "iptunaogeracarnematric_matric_fk" FOREIGN KEY (j131_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptunump" CONSTRAINT "iptunump_matric_fk" FOREIGN KEY (j20_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "iptutaxamatric" CONSTRAINT "iptutaxamatric_matric_fk" FOREIGN KEY (j09_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "itbimatric" CONSTRAINT "itbimatric_matric_fk" FOREIGN KEY (it06_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "massamat" CONSTRAINT "massamat_matric_fk" FOREIGN KEY (j59_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "notimatric" CONSTRAINT "notimatric_matric_fk" FOREIGN KEY (k55_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "obrasiptubase" CONSTRAINT "obrasiptubase_iptubase_fk" FOREIGN KEY (ob24_iptubase) REFERENCES iptubase(j01_matric)
    TABLE "placaixarecmatric" CONSTRAINT "placaixarecmatric_matric_fk" FOREIGN KEY (k77_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "procfiscalmatric" CONSTRAINT "procfiscalmatric_matric_fk" FOREIGN KEY (y102_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "procmatric" CONSTRAINT "procmatric_matric_fk" FOREIGN KEY (p59_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "projmelhoriasmatric" CONSTRAINT "projmelhoriasmatric_matric_fk" FOREIGN KEY (d41_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "promitente" CONSTRAINT "promitente_matric_fk" FOREIGN KEY (j41_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "propri" CONSTRAINT "propri_matric_fk" FOREIGN KEY (j42_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    TABLE "recadastroimobiliarioimoveisbic" CONSTRAINT "recadastroimobiliarioimoveisbic_iptubase_fk" FOREIGN KEY (ie29_iptubase) REFERENCES iptubase(j01_matric)
    TABLE "plugins.tle_matricula_zona" CONSTRAINT "tle_matri_zona_tle05_matricula_fk" FOREIGN KEY (tle07_matricula) REFERENCES iptubase(j01_matric) DEFERRABLE
    TABLE "vistmatric" CONSTRAINT "vistmatric_matric_fk" FOREIGN KEY (y72_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
Triggers:
    tg_iptubase_numcgm_alt AFTER UPDATE ON iptubase FOR EACH ROW EXECUTE PROCEDURE fc_iptubase_numcgm_alt()
    tg_iptubase_totcon_alt AFTER UPDATE ON iptubase FOR EACH ROW EXECUTE PROCEDURE fc_lote_totcon_alt()
    tg_iptubase_totcon_inc AFTER INSERT ON iptubase FOR EACH ROW EXECUTE PROCEDURE fc_lote_totcon_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                  descricao                                   | sigla |  dataincl  |        rotulo        
--------+------------------------------------------+------------------------------------------------------------------------------+-------+------------+----------------------
     27 | iptubase                                 | Cadastro das matricula que identificam proprietarios de um determinado lote. | j01   | 2003-01-01 | Proprietario do Lote

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                       descricao                                       |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------------------------------+---------------------
    142 | j01_numcgm                               | int4                                     | Codigo do numero do cadastro geral do municipio.                                      | Numcgm
    143 | j01_idbql                                | int4                                     | Codigo do lote que pertence a matricula                                               | Id Lote
    144 | j01_baixa                                | date                                     | Data da baixa da matricula                                                            | Baixa
    145 | j01_codave                               | int4                                     | Codigo da averbacao da matricula                                                      | Codigo da Averbacao
    368 | j01_fracao                               | float8                                   | Fracao ideal da matricula em relacao ao total da area contruida e da area do terreno  | Fracao Ideal
    141 | j01_matric                               | int4                                     | Codigo da matrícula do imovel para identificar o proprietário de um determinado lote. | Matrícula do Imóvel

```

# Exemplo

`select * from iptubase limit 1`

```sql

-[ RECORD 1 ]------
j01_matric | 106987
j01_numcgm | 150422
j01_idbql  | 3
j01_baixa  | 
j01_codave | 0
j01_fracao | 0

```