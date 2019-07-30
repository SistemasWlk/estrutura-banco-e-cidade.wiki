# Estrutura

```sql

                         Table "fiscal.fiscalproc"
     Column     |         Type          | Collation | Nullable |  Default  
----------------+-----------------------+-----------+----------+-----------
 y29_codtipo    | bigint                |           | not null | 0
 y29_descr      | character varying(50) |           |          | 
 y29_coddepto   | integer               |           | not null | 0
 y29_tipoandam  | bigint                |           | not null | 0
 y29_descr_obs  | text                  |           |          | '0'::text
 y29_dias       | integer               |           |          | 0
 y29_tipoproced | character varying(1)  |           |          | 
 y29_tipofisc   | integer               |           | not null | 0
Indexes:
    "fiscalproc_codt_pk" PRIMARY KEY, btree (y29_codtipo)
Foreign-key constraints:
    "fiscalproc_coddepto_fk" FOREIGN KEY (y29_coddepto) REFERENCES db_depart(coddepto) MATCH FULL DEFERRABLE
    "fiscalproc_tipoandam_fk" FOREIGN KEY (y29_tipoandam) REFERENCES tipoandam(y41_codtipo) MATCH FULL DEFERRABLE
    "fiscalproc_tipofisc_fk" FOREIGN KEY (y29_tipofisc) REFERENCES tipofiscaliza(y27_codtipo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "autotipo" CONSTRAINT "autotipo_codtipo_fk" FOREIGN KEY (y59_codtipo) REFERENCES fiscalproc(y29_codtipo) MATCH FULL DEFERRABLE
    TABLE "fiscalprocpa" CONSTRAINT "fiscalprocpa_codtipo_fk" FOREIGN KEY (y61_codtipo) REFERENCES fiscalproc(y29_codtipo) MATCH FULL DEFERRABLE
    TABLE "fiscalprocrec" CONSTRAINT "fiscalprocrec_codtipo_fk" FOREIGN KEY (y45_codtipo) REFERENCES fiscalproc(y29_codtipo) MATCH FULL DEFERRABLE
    TABLE "fiscaltipo" CONSTRAINT "fiscaltipo_codtipo_fk" FOREIGN KEY (y31_codtipo) REFERENCES fiscalproc(y29_codtipo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                          descricao                          |  dataincl  |   rotulo   
--------+------------------------------------------+-------------------------------------------------------------+------------+------------
    681 | fiscalproc                               | tipos de procedência de uma notificação ou auto de infração | 2004-07-19 | fiscalproc

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                 |                rotulo                
--------+------------------------------------------+------------------------------------------+-------------------------------------------+--------------------------------------
   4933 | y29_codtipo                              | int8                                     | Código da Procedência                     | Código da Procedência
   4934 | y29_descr                                | varchar(50)                              | Descrição da Procedência                  | Descrição da Procedência
   4935 | y29_coddepto                             | int4                                     | Código do departamento                    | Código do Departamento
   4936 | y29_tipoandam                            | int8                                     | Tipo de Andamento                         | Tipo de Andamento
   5189 | y29_descr_obs                            | text                                     | Descrição                                 | Descrição
   5197 | y29_dias                                 | int4                                     | Quantidade de dias para o vencimento      | Quantidade de dias para o vencimento
   6786 | y29_tipoproced                           | varchar(1)                               | Tipo de Procedimento/notificação ou auto. | Tipo de Procedimento
   6791 | y29_tipofisc                             | int4                                     | Tipo de Fiscalização                      | Tipo de Fiscalização

```

# Exemplo

`select * from fiscalproc limit 1`

```sql

-[ RECORD 1 ]--+-----------------------------------------------
y29_codtipo    | 2
y29_descr      | FISCALIZAÇÃO OBRAS
y29_coddepto   | 1
y29_tipoandam  | 2
y29_descr_obs  | DE ACORDO COM A LEI ... ARTIGO.... DE ../../..
y29_dias       | 0
y29_tipoproced | N
y29_tipofisc   | 3

```