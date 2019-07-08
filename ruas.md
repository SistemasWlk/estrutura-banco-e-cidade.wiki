# Estrutura

```sql

                        Table "cadastro.ruas"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j14_codigo | integer               |           | not null | 0
 j14_nome   | character(40)         |           |          | 
 j14_tipo   | integer               |           |          | 
 j14_rural  | boolean               |           |          | false
 j14_lei    | character varying(20) |           |          | 
 j14_dtlei  | date                  |           |          | 
 j14_bairro | character varying(30) |           |          | 
 j14_obs    | text                  |           |          | 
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

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                     descricao                     | sigla |  dataincl  |    rotulo    | tipotabela | naolibclass | naolibfunc | naolibprog | naolibform 
--------+------------------------------------------+---------------------------------------------------+-------+------------+--------------+------------+-------------+------------+------------+------------
     12 | ruas                                     | Cadastro de todas as ruas e avenidas do municipio | j14   | 2003-01-01 | Ruas/Avenida |          0 | t           | t          | t          | t


```

## Campos

```sql

codcam    | 53
nomecam   | j14_codigo                              
conteudo  | int4                                    
descricao | código do logradouro cadastrado no sistema
rotulo    | cód. Logradouro
-[ RECORD 2 ]------------------------------------------------
codcam    | 54
nomecam   | j14_nome                                
conteudo  | char(40)                                
descricao | Descricao do logradouro do municipio
rotulo    | Logradouro
-[ RECORD 3 ]------------------------------------------------
codcam    | 55
nomecam   | j14_tipo                                
conteudo  | int4                                    
descricao | Tipo do logradouro (tabela ruastipo.j88_codigo)\r+
          | 1 - Não Informado - (NI)\r                       +
          | 2 - Alameda (AL)\r                               +
          | 3 - Rua (R)\r                                    +
          | 4 - Avenida (AV)\r                               +
          | 5 - Travessa (TR)\r                              +
          | 6 - Outros (O)\r                                 +
          | 7 - Praça (PRC)\r                                +
          | 8 - Rodovia (ROD)\r                              +
          | 9 - Beco (BC)\r                                  +
          | 10 - Estrada (EST)
rotulo    | Tipo da Rua
-[ RECORD 4 ]------------------------------------------------
codcam    | 4859
nomecam   | j14_rural                               
conteudo  | bool                                    
descricao | indica se a rua cadastrada é do meio Rural
rotulo    | Rural
-[ RECORD 5 ]------------------------------------------------
codcam    | 7374
nomecam   | j14_lei                                 
conteudo  | varchar(20)                             
descricao | Lei
rotulo    | Lei
-[ RECORD 6 ]------------------------------------------------
codcam    | 7375
nomecam   | j14_dtlei                               
conteudo  | date                                    
descricao | Data Lei
rotulo    | Data Lei
-[ RECORD 7 ]------------------------------------------------
codcam    | 7376
nomecam   | j14_bairro                              
conteudo  | varchar(30)                             
descricao | Bairro
rotulo    | Bairro
-[ RECORD 8 ]------------------------------------------------
codcam    | 19865
nomecam   | j14_obs                                 
conteudo  | text                                    
descricao | Campo observação da tabela ruas
rotulo    | Observacão

```

# Exemplo

`select * from ruas limit 1`

```sql

-[ RECORD 1 ]----------------------------------------
j14_codigo | 4080
j14_nome   | FRANCISO FERREIRA DA COSTA              
j14_tipo   | 3
j14_rural  | f
j14_lei    | 2420
j14_dtlei  | 2012-06-25
j14_bairro | 
j14_obs    | 

```