# Estrutura

```sql

                  Table "cadastro.ruas"
   Column   |         Type          |     Modifiers      
------------+-----------------------+--------------------
 j14_codigo | integer               | not null default 0
 j14_nome   | character(40)         | 
 j14_tipo   | integer               | 
 j14_rural  | boolean               | default false
 j14_lei    | character varying(20) | 
 j14_dtlei  | date                  | 
 j14_bairro | character varying(30) | 
 j14_obs    | text                  | 
Indexes:
    "ruas_codi_pk" PRIMARY KEY, btree (j14_codigo)
    "ruas_j14_nome_in" btree (j14_nome)
Foreign-key constraints:
    "ruas_tipo_fk" FOREIGN KEY (j14_tipo) REFERENCES ruastipo(j88_codigo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "aguabase" CONSTRAINT "aguabase_codrua_fk" FOREIGN KEY (x01_codrua) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "aguacoletorexportadados" CONSTRAINT "aguacoletorexportadados_codlogradouro_fk" FOREIGN KEY (x50_codlogradouro) REFERENCES ruas(j14_codigo)
    TABLE "aguacorresp" CONSTRAINT "aguacorresp_codrua_fk" FOREIGN KEY (x02_codrua) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "aguacorte" CONSTRAINT "aguacorte_rua_fk" FOREIGN KEY (x40_rua) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "aguarotarua" CONSTRAINT "aguarotarua_codrua_fk" FOREIGN KEY (x07_codrua) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "autoexec" CONSTRAINT "autoexec_codigo_fk" FOREIGN KEY (y15_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "autolocal" CONSTRAINT "autolocal_codigo_fk" FOREIGN KEY (y14_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "cadenderruaruas" CONSTRAINT "cadenderruaruas_ruas_fk" FOREIGN KEY (db88_ruas) REFERENCES ruas(j14_codigo)
    TABLE "constrescr" CONSTRAINT "constrescr_codigo_fk" FOREIGN KEY (j52_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "db_cgmruas" CONSTRAINT "db_cgmruas_codigo_fk" FOREIGN KEY (j14_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "db_departender" CONSTRAINT "db_departender_codlograd_fk" FOREIGN KEY (codlograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "editalrua" CONSTRAINT "editalrua_codigo_fk" FOREIGN KEY (d02_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "empreendimento" CONSTRAINT "empreendimento_ruas_fk" FOREIGN KEY (am05_ruas) REFERENCES ruas(j14_codigo)
    TABLE "escola" CONSTRAINT "escola_i_rua_fk" FOREIGN KEY (ed18_i_rua) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "face" CONSTRAINT "face_codigo_fk" FOREIGN KEY (j37_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "fiscalocal" CONSTRAINT "fiscalocal_codigo_fk" FOREIGN KEY (y12_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "fiscexec" CONSTRAINT "fiscexec_codigo_fk" FOREIGN KEY (y13_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "iptucadzonaentregaend" CONSTRAINT "iptucadzonaentregaend_lograd_fk" FOREIGN KEY (j87_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "iptuconstr" CONSTRAINT "iptuconstr_codigo_fk" FOREIGN KEY (j39_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "issruas" CONSTRAINT "issruas_codigo_fk" FOREIGN KEY (j14_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "isssimulacalculo" CONSTRAINT "isssimulacalculo_logradouro_fk" FOREIGN KEY (q130_logradouro) REFERENCES ruas(j14_codigo)
    TABLE "junior" CONSTRAINT "junior_codcid_fk" FOREIGN KEY (ssj_codcid) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "liclocal" CONSTRAINT "liclocal_lograd_fk" FOREIGN KEY (l26_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "logradcep" CONSTRAINT "logradcep_lograd_fk" FOREIGN KEY (j65_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "lotedist" CONSTRAINT "lotedist_codigo_fk" FOREIGN KEY (j54_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "lotenumero" CONSTRAINT "lotenumero_lograd_fk" FOREIGN KEY (j12_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "obrasender" CONSTRAINT "obrasender_lograd_fk" FOREIGN KEY (ob07_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "ouvidoriacadlocalender" CONSTRAINT "ouvidoriacadlocalender_ruas_fk" FOREIGN KEY (ov26_ruas) REFERENCES ruas(j14_codigo) DEFERRABLE
    TABLE "projmelhorias" CONSTRAINT "projmelhorias_codlog_fk" FOREIGN KEY (d40_codlog) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "ruasbairro" CONSTRAINT "ruasbairro_lograd_fk" FOREIGN KEY (j16_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "ruascep" CONSTRAINT "ruascep_codigo_fk" FOREIGN KEY (j29_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "ruashistorico" CONSTRAINT "ruashistorico_ruas_fk" FOREIGN KEY (j136_ruas) REFERENCES ruas(j14_codigo)
    TABLE "sanitario" CONSTRAINT "sanitario_codrua_fk" FOREIGN KEY (y80_codrua) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "plugins.social_domicilio_endereco" CONSTRAINT "social_domicilio_endereco_logradouro_fk" FOREIGN KEY (so3_logradouro) REFERENCES ruas(j14_codigo) DEFERRABLE
    TABLE "testada" CONSTRAINT "testada_codigo_fk" FOREIGN KEY (j36_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "testpri" CONSTRAINT "testpri_codigo_fk" FOREIGN KEY (j49_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "traperm" CONSTRAINT "traperm_ruaid_fk" FOREIGN KEY (tr20_ruaid) REFERENCES ruas(j14_codigo) DEFERRABLE
    TABLE "viabilidade" CONSTRAINT "viabilidade_lograd_fk" FOREIGN KEY (q29_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "vistexec" CONSTRAINT "vistexec_codigo_fk" FOREIGN KEY (y11_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    TABLE "vistlocal" CONSTRAINT "vistlocal_codigo_fk" FOREIGN KEY (y10_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE


```

# Exemplo

`select * from cgm limit 1`

```sql
-[ RECORD 1 ]-----+-------------------------------------
z01_numcgm        | 114028
z01_nome          | BERARDO ASSESSORIA CONTABIL LTDA
z01_ender         | JOAO DOS SANTOS LEAL
z01_numero        | 64
z01_compl         | 
z01_bairro        | CENTRO
z01_munic         | MARICA
z01_uf            | RJ
z01_cep           | 24900760
z01_cxpostal      | 
z01_cadast        | 2011-10-12
z01_telef         | (21) 2637-3037t
z01_ident         | 
z01_login         | 23252
z01_incest        | 
z01_telcel        | 
z01_email         | neamotta@berardocontabilidade.com.br
z01_endcon        | 
z01_numcon        | 0
z01_comcon        | 
z01_baicon        | 
z01_muncon        | 
z01_ufcon         | 
z01_cepcon        | 
z01_cxposcon      | 
z01_telcon        | 
z01_celcon        | 
z01_emailc        | lberardo@berardocontabilidade.com.br
z01_nacion        | 0
z01_estciv        | 0
z01_profis        | 
z01_tipcre        | 0
z01_cgccpf        | 08602127000192
z01_fax           | 
z01_nasc          | 
z01_pai           | 
z01_mae           | 
z01_sexo          | 
z01_ultalt        | 2019-03-08
z01_contato       | 
z01_hora          | 10:38
z01_nomefanta     | BERARDO CONTABILIDADE
z01_cnh           | 
z01_categoria     | 
z01_dtemissao     | 
z01_dthabilitacao | 
z01_nomecomple    | BERARDO ASSESSORIA CONTABIL LTDA
z01_dtvencimento  | 
z01_dtfalecimento | 
z01_escolaridade  | 
z01_naturalidade  | 
z01_identdtexp    | 
z01_identorgao    | 
z01_trabalha      | f
z01_renda         | 
z01_localtrabalho | 
z01_pis           | 
z01_obs           | HORÁRIO COMERCIAL (DE 8H ATÉ 18H)

```