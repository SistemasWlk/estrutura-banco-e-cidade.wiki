# Estrutura

```sql

                       Table "cadastro.zonas"
  Column   |         Type          | Collation | Nullable | Default 
-----------+-----------------------+-----------+----------+---------
 j50_zona  | bigint                |           | not null | 0
 j50_descr | character varying(40) |           |          | 
Indexes:
    "zonas_zona_pk" PRIMARY KEY, btree (j50_zona)
Referenced by:
    TABLE "aguacoletorexportadados" CONSTRAINT "aguacoletorexportadados_zona_fk" FOREIGN KEY (x50_zona) REFERENCES zonas(j50_zona)
    TABLE "aguacorte" CONSTRAINT "aguacorte_zona_fk" FOREIGN KEY (x40_zona) REFERENCES zonas(j50_zona) MATCH FULL DEFERRABLE
    TABLE "carzonafator" CONSTRAINT "carzonafator_zona_fk" FOREIGN KEY (j96_zona) REFERENCES zonas(j50_zona) DEFERRABLE
    TABLE "carzonavalor" CONSTRAINT "carzonavalor_zona_fk" FOREIGN KEY (j72_zona) REFERENCES zonas(j50_zona) MATCH FULL DEFERRABLE
    TABLE "isssimulacalculo" CONSTRAINT "isssimulacalculo_zona_fk" FOREIGN KEY (q130_zona) REFERENCES zonas(j50_zona)
    TABLE "isszona" CONSTRAINT "isszona_zona_fk" FOREIGN KEY (q35_zona) REFERENCES zonas(j50_zona) MATCH FULL DEFERRABLE
    TABLE "zonafator" CONSTRAINT "zonafator_zona_fk" FOREIGN KEY (j110_zona) REFERENCES zonas(j50_zona) DEFERRABLE
    TABLE "zonafatorarea" CONSTRAINT "zonafatorarea_zona_fk" FOREIGN KEY (j113_zona) REFERENCES zonas(j50_zona) DEFERRABLE
    TABLE "zonapont" CONSTRAINT "zonapont_zona_fk" FOREIGN KEY (q26_zona) REFERENCES zonas(j50_zona) MATCH FULL DEFERRABLE
    TABLE "zonassetorvalor" CONSTRAINT "zonassetorvalor_zonas_fk" FOREIGN KEY (j141_zonas) REFERENCES zonas(j50_zona)
    TABLE "zonastaxa" CONSTRAINT "zonastaxa_zona_fk" FOREIGN KEY (j57_zona) REFERENCES zonas(j50_zona) MATCH FULL DEFERRABLE
    TABLE "zonasvalor" CONSTRAINT "zonasvalor_zona_fk" FOREIGN KEY (j51_zona) REFERENCES zonas(j50_zona) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabelas

```sql

 codarq |                 nomearq                  |   descricao   | sigla |  dataincl  |    rotulo     
--------+------------------------------------------+---------------+-------+------------+---------------
    896 | zonas                                    | Zonas fiscais | j50   | 2004-10-19 | Zonas fiscais

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |        descricao         |  rotulo   
--------+------------------------------------------+------------------------------------------+--------------------------+-----------
   5685 | j50_zona                                 | int8                                     | Código da zona fiscai    | Código
   5686 | j50_descr                                | varchar(40)                              | Descrição da zona fiscal | Descrição

```

# Exemplo

`select * from zonas limit 1`

```sql

-[ RECORD 1 ]--------------------------
j50_zona  | 99
j50_descr | 9999 - Zona Recadastramento

```