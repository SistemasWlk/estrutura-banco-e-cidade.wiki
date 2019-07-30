# Estrutura

```sql

                         Table "fiscal.levanta"
     Column     |         Type          | Collation | Nullable | Default 
----------------+-----------------------+-----------+----------+---------
 y60_codlev     | integer               |           | not null | 0
 y60_data       | date                  |           |          | 
 y60_contato    | character varying(50) |           |          | 
 y60_dtini      | date                  |           |          | 
 y60_dtfim      | date                  |           |          | 
 y60_obs        | text                  |           |          | 
 y60_importado  | boolean               |           |          | false
 y60_proces     | integer               |           |          | 
 y60_espontaneo | boolean               |           |          | false
Indexes:
    "levanta_codl_pk" PRIMARY KEY, btree (y60_codlev)
Foreign-key constraints:
    "levanta_proces_fk" FOREIGN KEY (y60_proces) REFERENCES protprocesso(p58_codproc) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "autolancam" CONSTRAINT "autolancam_codlev_fk" FOREIGN KEY (y88_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "autolevanta" CONSTRAINT "autolevanta_levanta_fk" FOREIGN KEY (y117_levanta) REFERENCES levanta(y60_codlev)
    TABLE "issvarlev" CONSTRAINT "issvarlev_codlev_fk" FOREIGN KEY (q18_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "levandam" CONSTRAINT "levandam_codlev_fk" FOREIGN KEY (y67_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "levcgm" CONSTRAINT "levcgm_codlev_fk" FOREIGN KEY (y93_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "levinscr" CONSTRAINT "levinscr_codlev_fk" FOREIGN KEY (y62_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "levnumpre" CONSTRAINT "levnumpre_codlev_fk" FOREIGN KEY (y66_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "levusu" CONSTRAINT "levusu_codlev_fk" FOREIGN KEY (y61_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "levvalor" CONSTRAINT "levvalor_codlev_fk" FOREIGN KEY (y63_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    TABLE "procfiscallevanta" CONSTRAINT "procfiscallevanta_levanta_fk" FOREIGN KEY (y112_levanta) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                     descricao                     |  dataincl  | rotulo  
--------+------------------------------------------+---------------------------------------------------+------------+---------
    709 | levanta                                  | dados de levantamento de issqn variável efetuados | 2009-01-15 | levanta

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao             |              rotulo               
--------+------------------------------------------+------------------------------------------+----------------------------------+-----------------------------------
   5014 | y60_codlev                               | int4                                     | Código do Levantamento           | Levantamento
   5015 | y60_data                                 | date                                     | Data o Levantamento              | Data do Levantamento
   5016 | y60_contato                              | varchar(50)                              | Contato                          | Contato
   5017 | y60_dtini                                | date                                     | Período deInício do Levantamento | Período de Início do Levantamento
   5018 | y60_dtfim                                | date                                     | Período Final do Levantamento    | Período Final do Levantamento
   5019 | y60_obs                                  | text                                     | Observação do Levantamento       | Observação do Levantamento
   6537 | y60_importado                            | bool                                     | Importado                        | Exportado
   6551 | y60_proces                               | int4                                     | codigo do processo               | codigo do processo
   7781 | y60_espontaneo                           | bool                                     | Levantamento Espontâneo          | Levantamento Espontâneo

```

# Exemplo

`select * from levanta limit 1`

```sql

-[ RECORD 1 ]--+------------------------------
y60_codlev     | 26
y60_data       | 2011-05-10
y60_contato    | ANDRÉA ROSA
y60_dtini      | 2004-10-01
y60_dtfim      | 2009-08-31
y60_obs        | O.F. 2009/000017 - NL. 0154\r+
               | PROCESSO 13504/2009
y60_importado  | f
y60_proces     | 1
y60_espontaneo | f

```