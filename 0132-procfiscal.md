# Estrutura

```sql

                     Table "fiscal.procfiscal"
         Column         |  Type   | Collation | Nullable | Default 
------------------------+---------+-----------+----------+---------
 y100_sequencial        | integer |           | not null | 0
 y100_coddepto          | integer |           | not null | 0
 y100_instit            | integer |           | not null | 0
 y100_procfiscalcadtipo | integer |           | not null | 0
 y100_dtinicial         | date    |           |          | 
 y100_dtfinal           | date    |           |          | 
 y100_obs               | text    |           |          | 
Indexes:
    "procfiscal_sequ_pk" PRIMARY KEY, btree (y100_sequencial)
Foreign-key constraints:
    "procfiscal_coddepto_fk" FOREIGN KEY (y100_coddepto) REFERENCES db_depart(coddepto) MATCH FULL DEFERRABLE
    "procfiscal_instit_fk" FOREIGN KEY (y100_instit) REFERENCES db_config(codigo) MATCH FULL DEFERRABLE
    "procfiscal_procfiscalcadtipo_fk" FOREIGN KEY (y100_procfiscalcadtipo) REFERENCES procfiscalcadtipo(y33_sequencial) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "procfiscalauto" CONSTRAINT "procfiscalauto_procfiscal_fk" FOREIGN KEY (y111_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalcgm" CONSTRAINT "procfiscalcgm_procfiscal_fk" FOREIGN KEY (y101_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalfases" CONSTRAINT "procfiscalfases_procfiscal_fk" FOREIGN KEY (y108_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalfiscais" CONSTRAINT "procfiscalfiscais_procfiscal_fk" FOREIGN KEY (y106_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalinscr" CONSTRAINT "procfiscalinscr_procfiscal_fk" FOREIGN KEY (y103_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscallevanta" CONSTRAINT "procfiscallevanta_procfiscal_fk" FOREIGN KEY (y112_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalmatric" CONSTRAINT "procfiscalmatric_procfiscal_fk" FOREIGN KEY (y102_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalnotificacao" CONSTRAINT "procfiscalnotificacao_procfiscal_fk" FOREIGN KEY (y110_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalprot" CONSTRAINT "procfiscalprot_procfiscal_fk" FOREIGN KEY (y105_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalsani" CONSTRAINT "procfiscalsani_procfiscal_fk" FOREIGN KEY (y104_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalvarfix" CONSTRAINT "procfiscalvarfix_procfiscal_fk" FOREIGN KEY (y113_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    TABLE "procfiscalvistorias" CONSTRAINT "procfiscalvistorias_procfiscal_fk" FOREIGN KEY (y109_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao     |  dataincl  |   rotulo   
--------+------------------------------------------+------------------+------------+------------
   2080 | procfiscal                               | Processo  Fiscal | 2008-08-20 | procfiscal

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |     rotulo      
--------+------------------------------------------+------------------------------------------+------------------------+-----------------
  12020 | y100_coddepto                            | int4                                     | Código do departamento | Depart.
  12021 | y100_instit                              | int4                                     | Instituição            | Instituição
  12025 | y100_procfiscalcadtipo                   | int4                                     | Codigo sequencial      | Tipo
  12026 | y100_dtinicial                           | date                                     | Data inicial           | Data inicial
  12027 | y100_dtfinal                             | date                                     | Data final             | Data final
  12028 | y100_obs                                 | text                                     | Observação             | Observação
  12019 | y100_sequencial                          | int4                                     | Código sequencial      | Processo Fiscal

```

# Exemplo

`select * from procfiscal limit 1`

```sql
```