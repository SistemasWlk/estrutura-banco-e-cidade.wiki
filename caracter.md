# Estrutura

```sql

 j31_codigo | bigint                |           | not null | 0
 j31_descr  | character varying(40) |           |          | 
 j31_grupo  | integer               |           | not null | 0
 j31_pontos | integer               |           |          | 0
Indexes:
    "caracter_codi_pk" PRIMARY KEY, btree (j31_codigo)
    "caracter_grupo_in" btree (j31_grupo)
Foreign-key constraints:
    "caracter_grupo_fk" FOREIGN KEY (j31_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "agrupamentocaracteristica" CONSTRAINT "agrupamentocaracteristica_caracter_fk" FOREIGN KEY (j139_caracter) REFERENCES caracter(j31_codigo)
    TABLE "aguabasecar" CONSTRAINT "aguabasecar_codigo_fk" FOREIGN KEY (x30_codigo) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "aguaconstrcar" CONSTRAINT "aguaconstrcar_codigo_fk" FOREIGN KEY (x12_codigo) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "aguaconsumo" CONSTRAINT "aguaconsumo_caract_fk" FOREIGN KEY (x19_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "aguahidrotroca" CONSTRAINT "aguahidrotroca_codigo_fk" FOREIGN KEY (x28_codigo) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "caractercaracteristica" CONSTRAINT "caractercaracteristica_caracter_fk" FOREIGN KEY (db143_caracter) REFERENCES caracter(j31_codigo)
    TABLE "caractercaracter" CONSTRAINT "caracterponto_caracterdestino_fk" FOREIGN KEY (j138_caracterdestino) REFERENCES caracter(j31_codigo)
    TABLE "caractercaracter" CONSTRAINT "caracterponto_caracterorigem_fk" FOREIGN KEY (j138_caracterorigem) REFERENCES caracter(j31_codigo)
    TABLE "caraliq" CONSTRAINT "caraliq_caract_fk" FOREIGN KEY (j73_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carbairro" CONSTRAINT "carbairro_caracter_fk" FOREIGN KEY (j114_caracter) REFERENCES caracter(j31_codigo) DEFERRABLE
    TABLE "carcaractervalor" CONSTRAINT "carcaractervalor_caracteristica1_fk" FOREIGN KEY (j119_caracteristica1) REFERENCES caracter(j31_codigo)
    TABLE "carcaractervalor" CONSTRAINT "carcaractervalor_caracteristica2_fk" FOREIGN KEY (j119_caracteristica2) REFERENCES caracter(j31_codigo)
    TABLE "carconstr" CONSTRAINT "carconstr_caract_idcons_fk" FOREIGN KEY (j48_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carface" CONSTRAINT "carface_caract_fk" FOREIGN KEY (j38_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carfator" CONSTRAINT "carfator_caract_fk" FOREIGN KEY (j74_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carlote" CONSTRAINT "carlote_caract_fk" FOREIGN KEY (j35_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carpadrao" CONSTRAINT "carpadrao_codcaracter_fk" FOREIGN KEY (j33_codcaracter) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carvalor" CONSTRAINT "carvalor_caract_fk" FOREIGN KEY (j71_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "carzonafator" CONSTRAINT "carzonafator_caracter_fk" FOREIGN KEY (j96_caracter) REFERENCES caracter(j31_codigo) DEFERRABLE
    TABLE "carzonavalor" CONSTRAINT "carzonavalor_caract_fk" FOREIGN KEY (j72_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "iptupadraoconstrarea" CONSTRAINT "iptupadraoconstrarea_caracter_fk" FOREIGN KEY (j116_caracter) REFERENCES caracter(j31_codigo) DEFERRABLE
    TABLE "iptupadraoconstrpontos" CONSTRAINT "iptupadraoconstrpontos_caracter_fk" FOREIGN KEY (j118_caracter) REFERENCES caracter(j31_codigo) DEFERRABLE
    TABLE "itbiconstrespecie" CONSTRAINT "itbiconstrespecie_caract_fk" FOREIGN KEY (it09_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "itbiconstrpadraoconstrutivo" CONSTRAINT "itbiconstrpadraoconstrutivo_caract_fk" FOREIGN KEY (it34_caract) REFERENCES caracter(j31_codigo)
    TABLE "itbiconstrtipo" CONSTRAINT "itbiconstrtipo_caract_fk" FOREIGN KEY (it10_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "itbiruralcaract" CONSTRAINT "itbiruralcaract_codigo_fk" FOREIGN KEY (it19_codigo) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "obrasconstr" CONSTRAINT "obrasconstr_ocupacao_fk" FOREIGN KEY (ob08_ocupacao) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    TABLE "obrasconstrcaracter" CONSTRAINT "obrasconstrcaracter_caracter_fk" FOREIGN KEY (ob34_caracter) REFERENCES caracter(j31_codigo)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                               descricao                               | sigla |  dataincl  |     rotulo      
--------+------------------------------------------+-----------------------------------------------------------------------+-------+------------+-----------------
     13 | caracter                                 | Cadastro das caracteristicas para lote, face de quadra e construcoes. | j31   | 2003-01-01 | Caracteristicas

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                         descricao                         |       rotulo        
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------+---------------------
     57 | j31_descr                                | varchar(40)                              | Descrição da característica                               | Descrição
     58 | j31_grupo                                | int4                                     | Código do grupo da característica                         | Grupo
    722 | j31_pontos                               | int4                                     | Número de pontos a serem somados para esta característica | Pontos
     56 | j31_codigo                               | int4                                     | Código da característica                                  | Cód. Característica

```

# Exemplo

`select * from caracter limit 1`

```sql

-[ RECORD 1 ]---
j31_codigo | 1
j31_descr  | SIM
j31_grupo  | 1
j31_pontos | 0

```