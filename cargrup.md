# Estrutura

```sql

                      Table "cadastro.cargrup"
  Column   |         Type          | Collation | Nullable | Default 
-----------+-----------------------+-----------+----------+---------
 j32_grupo | integer               |           | not null | 0
 j32_descr | character varying(40) |           |          | 
 j32_tipo  | character(1)          |           |          | 
Indexes:
    "cargrup_grup_pk" PRIMARY KEY, btree (j32_grupo)
Referenced by:
    TABLE "caracter" CONSTRAINT "caracter_grupo_fk" FOREIGN KEY (j31_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "carpadrao" CONSTRAINT "carpadrao_codgrupo_fk" FOREIGN KEY (j33_codgrupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "configuracaogrupocaracteristicas" CONSTRAINT "configuracaogrupocaracteristicas_tipoutilizacaoiptu_fk" FOREIGN KEY (db144_tipoutilizacaoiptu) REFERENCES cargrup(j32_grupo)
    TABLE "itbiparespecie" CONSTRAINT "itbiparespecie_grupo_fk" FOREIGN KEY (it11_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "itbipartipo" CONSTRAINT "itbipartipo_grupo_fk" FOREIGN KEY (it12_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "paritbi" CONSTRAINT "paritbi_grupodistrterrarural_fk" FOREIGN KEY (it24_grupodistrterrarural) REFERENCES cargrup(j32_grupo) DEFERRABLE
    TABLE "paritbi" CONSTRAINT "paritbi_grupoespbenfrural_fk" FOREIGN KEY (it24_grupoespbenfrural) REFERENCES cargrup(j32_grupo) DEFERRABLE
    TABLE "paritbi" CONSTRAINT "paritbi_grupoespbenfurbana_fk" FOREIGN KEY (it24_grupoespbenfurbana) REFERENCES cargrup(j32_grupo) DEFERRABLE
    TABLE "paritbi" CONSTRAINT "paritbi_grupopadraoconstrutivobenurbana_fk" FOREIGN KEY (it24_grupopadraoconstrutivobenurbana) REFERENCES cargrup(j32_grupo)
    TABLE "paritbi" CONSTRAINT "paritbi_grupotipobenfrural_fk" FOREIGN KEY (it24_grupotipobenfrural) REFERENCES cargrup(j32_grupo) DEFERRABLE
    TABLE "paritbi" CONSTRAINT "paritbi_grupotipobenfurbana_fk" FOREIGN KEY (it24_grupotipobenfurbana) REFERENCES cargrup(j32_grupo) DEFERRABLE
    TABLE "paritbi" CONSTRAINT "paritbi_grupoutilterrarural_fk" FOREIGN KEY (it24_grupoutilterrarural) REFERENCES cargrup(j32_grupo) DEFERRABLE
    TABLE "parobrasocup" CONSTRAINT "parobrasocup_grupo_fk" FOREIGN KEY (ob11_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "parobrastipocons" CONSTRAINT "parobrastipocons_grupo_fk" FOREIGN KEY (ob12_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "parobrastipolanc" CONSTRAINT "parobrastipolanc_grupo_fk" FOREIGN KEY (ob13_grupo) REFERENCES cargrup(j32_grupo) MATCH FULL DEFERRABLE
    TABLE "parprojetos" CONSTRAINT "parprojetos_grupotipoconstrucao_fk" FOREIGN KEY (ob21_grupotipoconstrucao) REFERENCES cargrup(j32_grupo)
    TABLE "parprojetos" CONSTRAINT "parprojetos_grupotipolancamento_fk" FOREIGN KEY (ob21_grupotipolancamento) REFERENCES cargrup(j32_grupo)
    TABLE "parprojetos" CONSTRAINT "parprojetos_grupotipoocupacao_fk" FOREIGN KEY (ob21_grupotipoocupacao) REFERENCES cargrup(j32_grupo)

```

# Dados sobre estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                           descricao                                            | sigla |  dataincl  |          rotulo           
--------+------------------------------------------+------------------------------------------------------------------------------------------------+-------+------------+---------------------------
     14 | cargrup                                  | Cadastro dos grupos para identificar as caracteristicas que identificao uma mesma propriedade. | j32   | 2003-01-01 | Grupo das Caracteristicas

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                            descricao                             |  rotulo   
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------------+-----------
     60 | j32_descr                                | varchar(40)                              | Descrição do grupo das características                           | Descrição
     61 | j32_tipo                                 | char(1)                                  | Tipo de caracteristica\r                                        +| Tipo
        |                                          |                                          | L-Lote \r                                                       +| 
        |                                          |                                          | F-Face de Quadra\r                                              +| 
        |                                          |                                          | C-Construcoes\r                                                 +| 
        |                                          |                                          | I - itbi\r                                                      +| 
        |                                          |                                          | O - obras\r                                                     +| 
        |                                          |                                          | A - Água                                                         | 
     59 | j32_grupo                                | int4                                     | Código do grupo para identificar os conjuntos de características | Código

```

# Exemplo

`select * from cargrup limit 1`

```sql

-[ RECORD 1 ]---------
j32_grupo | 61
j32_descr | ILUMINACAO
j32_tipo  | F

```