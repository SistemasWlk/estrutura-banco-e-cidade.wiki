# Estrutura

```sql

                       Table "cadastro.bairro"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j13_codi   | integer               |           | not null | 0
 j13_descr  | character varying(40) |           |          | 
 j13_codant | character varying(10) |           |          | 
 j13_rural  | boolean               |           |          | false
Indexes:
    "bairro_codi_pk" PRIMARY KEY, btree (j13_codi)
    "bairro_j13_descr_in" btree (j13_descr)
Referenced by:
    TABLE "aguabase" CONSTRAINT "aguabase_codbairro_fk" FOREIGN KEY (x01_codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "aguacoletorexportadados" CONSTRAINT "aguacoletorexportadados_codbairro_fk" FOREIGN KEY (x50_codbairro) REFERENCES bairro(j13_codi)
    TABLE "aguacorresp" CONSTRAINT "aguacorresp_codbairro_fk" FOREIGN KEY (x02_codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "alunobairro" CONSTRAINT "alunobairro_i_bairro_fk" FOREIGN KEY (ed225_i_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "autoexec" CONSTRAINT "autoexec_codi_fk" FOREIGN KEY (y15_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "autolocal" CONSTRAINT "autolocal_codi_fk" FOREIGN KEY (y14_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "bairrofator" CONSTRAINT "bairrofator_bairro_fk" FOREIGN KEY (j112_bairro) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "carbairro" CONSTRAINT "carbairro_bairro_fk" FOREIGN KEY (j114_bairro) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "db_cgmbairro" CONSTRAINT "db_cgmbairro_codi_fk" FOREIGN KEY (j13_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "db_departender" CONSTRAINT "db_departender_codbairro_fk" FOREIGN KEY (codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "empreendimento" CONSTRAINT "empreendimento_bairro_fk" FOREIGN KEY (am05_bairro) REFERENCES bairro(j13_codi)
    TABLE "escola" CONSTRAINT "escola_bairro_fk" FOREIGN KEY (ed18_i_bairro) REFERENCES bairro(j13_codi)
    TABLE "fiscalocal" CONSTRAINT "fiscalocal_codi_fk" FOREIGN KEY (y12_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "fiscexec" CONSTRAINT "fiscexec_codi_fk" FOREIGN KEY (y13_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "issbairro" CONSTRAINT "issbairro_bairro_fk" FOREIGN KEY (q13_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "isssimulacalculo" CONSTRAINT "isssimulacalculo_bairro_fk" FOREIGN KEY (q130_bairro) REFERENCES bairro(j13_codi)
    TABLE "liclocal" CONSTRAINT "liclocal_bairro_fk" FOREIGN KEY (l26_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "lote" CONSTRAINT "lote_bairro_fk" FOREIGN KEY (j34_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "mobase" CONSTRAINT "mo01_bairro_fk" FOREIGN KEY (mo01_bairro) REFERENCES bairro(j13_codi)
    TABLE "escbairro" CONSTRAINT "mo08_bairro_fk" FOREIGN KEY (mo08_bairro) REFERENCES bairro(j13_codi)
    TABLE "obrasender" CONSTRAINT "obrasender_bairro_fk" FOREIGN KEY (ob07_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "ruasbairro" CONSTRAINT "ruasbairro_bairro_fk" FOREIGN KEY (j16_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "sanitario" CONSTRAINT "sanitario_codbairro_fk" FOREIGN KEY (y80_codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "plugins.social_domicilio_endereco" CONSTRAINT "social_domicilio_endereco_bairro_fk" FOREIGN KEY (so3_bairro) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "traperm" CONSTRAINT "traperm_bairroid_fk" FOREIGN KEY (tr20_bairroid) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "viabilidade" CONSTRAINT "viabilidade_bairro_fk" FOREIGN KEY (q29_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "vistexec" CONSTRAINT "vistexec_codi_fk" FOREIGN KEY (y11_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "vistlocal" CONSTRAINT "vistlocal_codi_fk" FOREIGN KEY (y10_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

                       Table "cadastro.bairro"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j13_codi   | integer               |           | not null | 0
 j13_descr  | character varying(40) |           |          | 
 j13_codant | character varying(10) |           |          | 
 j13_rural  | boolean               |           |          | false
Indexes:
    "bairro_codi_pk" PRIMARY KEY, btree (j13_codi)
    "bairro_j13_descr_in" btree (j13_descr)
Referenced by:
    TABLE "aguabase" CONSTRAINT "aguabase_codbairro_fk" FOREIGN KEY (x01_codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "aguacoletorexportadados" CONSTRAINT "aguacoletorexportadados_codbairro_fk" FOREIGN KEY (x50_codbairro) REFERENCES bairro(j13_codi)
    TABLE "aguacorresp" CONSTRAINT "aguacorresp_codbairro_fk" FOREIGN KEY (x02_codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "alunobairro" CONSTRAINT "alunobairro_i_bairro_fk" FOREIGN KEY (ed225_i_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "autoexec" CONSTRAINT "autoexec_codi_fk" FOREIGN KEY (y15_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "autolocal" CONSTRAINT "autolocal_codi_fk" FOREIGN KEY (y14_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "bairrofator" CONSTRAINT "bairrofator_bairro_fk" FOREIGN KEY (j112_bairro) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "carbairro" CONSTRAINT "carbairro_bairro_fk" FOREIGN KEY (j114_bairro) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "db_cgmbairro" CONSTRAINT "db_cgmbairro_codi_fk" FOREIGN KEY (j13_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "db_departender" CONSTRAINT "db_departender_codbairro_fk" FOREIGN KEY (codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "empreendimento" CONSTRAINT "empreendimento_bairro_fk" FOREIGN KEY (am05_bairro) REFERENCES bairro(j13_codi)
    TABLE "escola" CONSTRAINT "escola_bairro_fk" FOREIGN KEY (ed18_i_bairro) REFERENCES bairro(j13_codi)
    TABLE "fiscalocal" CONSTRAINT "fiscalocal_codi_fk" FOREIGN KEY (y12_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "fiscexec" CONSTRAINT "fiscexec_codi_fk" FOREIGN KEY (y13_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "issbairro" CONSTRAINT "issbairro_bairro_fk" FOREIGN KEY (q13_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "isssimulacalculo" CONSTRAINT "isssimulacalculo_bairro_fk" FOREIGN KEY (q130_bairro) REFERENCES bairro(j13_codi)
    TABLE "liclocal" CONSTRAINT "liclocal_bairro_fk" FOREIGN KEY (l26_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "lote" CONSTRAINT "lote_bairro_fk" FOREIGN KEY (j34_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "mobase" CONSTRAINT "mo01_bairro_fk" FOREIGN KEY (mo01_bairro) REFERENCES bairro(j13_codi)
    TABLE "escbairro" CONSTRAINT "mo08_bairro_fk" FOREIGN KEY (mo08_bairro) REFERENCES bairro(j13_codi)
    TABLE "obrasender" CONSTRAINT "obrasender_bairro_fk" FOREIGN KEY (ob07_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "ruasbairro" CONSTRAINT "ruasbairro_bairro_fk" FOREIGN KEY (j16_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "sanitario" CONSTRAINT "sanitario_codbairro_fk" FOREIGN KEY (y80_codbairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "plugins.social_domicilio_endereco" CONSTRAINT "social_domicilio_endereco_bairro_fk" FOREIGN KEY (so3_bairro) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "traperm" CONSTRAINT "traperm_bairroid_fk" FOREIGN KEY (tr20_bairroid) REFERENCES bairro(j13_codi) DEFERRABLE
    TABLE "viabilidade" CONSTRAINT "viabilidade_bairro_fk" FOREIGN KEY (q29_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "vistexec" CONSTRAINT "vistexec_codi_fk" FOREIGN KEY (y11_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    TABLE "vistlocal" CONSTRAINT "vistlocal_codi_fk" FOREIGN KEY (y10_codi) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE

```