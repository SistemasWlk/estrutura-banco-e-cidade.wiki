# Estrutura

```sql

                          Table "divida.divida"
     Column     |          Type          | Collation | Nullable | Default 
----------------+------------------------+-----------+----------+---------
 v01_coddiv     | integer                |           | not null | 0
 v01_numcgm     | integer                |           | not null | 0
 v01_dtinsc     | date                   |           |          | 
 v01_exerc      | integer                |           |          | 0
 v01_numpre     | integer                |           |          | 0
 v01_numpar     | integer                |           |          | 1
 v01_numtot     | integer                |           |          | 0
 v01_vlrhis     | double precision       |           |          | 0
 v01_proced     | integer                |           |          | 0
 v01_livro      | integer                |           |          | 0
 v01_folha      | integer                |           |          | 0
 v01_dtvenc     | date                   |           |          | 
 v01_dtoper     | date                   |           |          | 
 v01_valor      | double precision       |           |          | 0
 v01_obs        | text                   |           |          | 
 v01_numdig     | integer                |           |          | 0
 v01_instit     | integer                |           | not null | 
 v01_dtinclusao | date                   |           |          | 
 v01_processo   | character varying(150) |           |          | 
 v01_dtprocesso | date                   |           |          | 
 v01_titular    | character varying(150) |           |          | 
Indexes:
    "divida_codd_pk" PRIMARY KEY, btree (v01_coddiv)
    "divida_exerc_in" btree (v01_exerc)
    "divida_instit_in" btree (v01_instit)
    "divida_livro_in" btree (v01_livro)
    "divida_numcgm_in" btree (v01_numcgm)
    "divida_numpre_numpar_instit_in" btree (v01_numpre, v01_numpar, v01_instit)
Foreign-key constraints:
    "divida_numcgm_fk" FOREIGN KEY (v01_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "divida_proced_fk" FOREIGN KEY (v01_proced) REFERENCES proced(v03_codigo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "certdiv" CONSTRAINT "certdiv_coddiv_fk" FOREIGN KEY (v14_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "divcontr" CONSTRAINT "divcontr_coddiv_fk" FOREIGN KEY (v01_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "dividaprotprocesso" CONSTRAINT "dividaprotprocesso_divida_fk" FOREIGN KEY (v88_divida) REFERENCES divida(v01_coddiv)
    TABLE "divimportareg" CONSTRAINT "divimportareg_coddiv_fk" FOREIGN KEY (v04_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "divinscr" CONSTRAINT "divinscr_coddiv_fk" FOREIGN KEY (v01_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "divmatric" CONSTRAINT "divmatric_coddiv_fk" FOREIGN KEY (v01_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "divold" CONSTRAINT "divold_coddiv_fk" FOREIGN KEY (k10_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "issvardiv" CONSTRAINT "issvardiv_coddiv_fk" FOREIGN KEY (q19_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    TABLE "termodiv" CONSTRAINT "termodiv_coddiv_fk" FOREIGN KEY (coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |          descricao          | sigla |  dataincl  
--------+------------------------------------------+-----------------------------+-------+------------
     96 | divida                                   | lancamentos em divida ativa | v01   | 2009-12-16

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                                          descricao                                                                                           |       rotulo        
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------
    508 | v01_coddiv                               | int4                                     | codigo sequencial para cada divida ativa lancada, onde por exemplo, se uma matricula tiver divida lancada de iptu 2000 e 2001, serao 2 registros lancados com 2 codigos de divida diferentes | codigo da divida
    509 | v01_numcgm                               | int4                                     | numero do cgm                                                                                                                                                                                | numero do cgm
    510 | v01_dtinsc                               | date                                     | data em que a divida ativa foi inscrita                                                                                                                                                      | data de inscricao
    511 | v01_exerc                                | int4                                     | exercicio da divida, onde colocamos o ano referente o debito, por exemplo, em casos de lancamento de iptu, colocamos o exercicio referente o debito                                          | exercicio da divida
    512 | v01_numpre                               | int4                                     | numero sequencial utilizado para identificar cada debito no sistema. É controlado pela sequencia do banco 'numpref_k03_numpre_seq'                                                           | numpre
    513 | v01_numpar                               | int4                                     | referente ao numero da parcela e serve como ligacao com a tabela arrecad. Nesta tabela divida normalmente assume valor 1 por padrao                                                          | Parcela
    514 | v01_numtot                               | int4                                     | total de parcelas, normalmente 1                                                                                                                                                             | numtot
    516 | v01_vlrhis                               | float8                                   | valor historico                                                                                                                                                                              | valor historico
    517 | v01_proced                               | int4                                     | codigo da procedencia                                                                                                                                                                        | procedencia
    519 | v01_livro                                | int4                                     | codigo do livro da divida                                                                                                                                                                    | livro
    520 | v01_folha                                | int4                                     | codigo da folha do livro da divida                                                                                                                                                           | folha
    521 | v01_dtvenc                               | date                                     | data de vencimento                                                                                                                                                                           | data de vencimento
    522 | v01_dtoper                               | date                                     | data de operacao                                                                                                                                                                             | data de operacao
    523 | v01_valor                                | float8                                   | valor                                                                                                                                                                                        | valor
    518 | v01_obs                                  | text                                     | observacoes                                                                                                                                                                                  | observacoes
    515 | v01_numdig                               | int4                                     | digito verificador calculado com base em v01_numpre, v01_numpar e v01_numtot usando mod11                                                                                                    | numdig
  10572 | v01_instit                               | int4                                     | Código da Instituição                                                                                                                                                                        | Cod. Instituição
  15195 | v01_dtinclusao                           | date                                     | Data Inclusão                                                                                                                                                                                | Data Inclusão
  18801 | v01_processo                             | varchar(150)                             | Código do processo                                                                                                                                                                           | Código do processo
  18802 | v01_titular                              | varchar(150)                             | Titular do Processo                                                                                                                                                                          | Titular do Processo
  18803 | v01_dtprocesso                           | date                                     | Data do Processo                                                                                                                                                                             | Data do Processo

```

# Exemplo

`select * from divida limit 1`

```sql

-[ RECORD 1 ]--+-----------
v01_coddiv     | 1
v01_numcgm     | 84830
v01_dtinsc     | 2001-01-01
v01_exerc      | 2001
v01_numpre     | 3906146
v01_numpar     | 1
v01_numtot     | 1
v01_vlrhis     | 141.3
v01_proced     | 212
v01_livro      | 1
v01_folha      | 1
v01_dtvenc     | 2001-03-31
v01_dtoper     | 2001-01-01
v01_valor      | 141.3
v01_obs        | 
v01_numdig     | 0
v01_instit     | 1
v01_dtinclusao | 2001-01-01
v01_processo   | 
v01_dtprocesso | 
v01_titular    | 

```