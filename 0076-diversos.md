# Estrutura

```sql

                     Table "diversos.diversos"
     Column     |       Type       | Collation | Nullable | Default 
----------------+------------------+-----------+----------+---------
 dv05_coddiver  | integer          |           | not null | 0
 dv05_numcgm    | integer          |           | not null | 0
 dv05_dtinsc    | date             |           |          | 
 dv05_exerc     | integer          |           |          | 0
 dv05_numpre    | integer          |           |          | 0
 dv05_vlrhis    | double precision |           |          | 0
 dv05_procdiver | integer          |           | not null | 0
 dv05_numtot    | integer          |           |          | 0
 dv05_privenc   | date             |           |          | 
 dv05_provenc   | date             |           |          | 
 dv05_diaprox   | integer          |           |          | 0
 dv05_oper      | date             |           |          | 
 dv05_valor     | double precision |           |          | 0
 dv05_obs       | text             |           |          | 
 dv05_instit    | integer          |           | not null | 
Indexes:
    "diversos_codd_pk" PRIMARY KEY, btree (dv05_coddiver)
    "diversos_numpre_in" UNIQUE, btree (dv05_numpre)
    "diversos_instit_in" btree (dv05_instit)
    "diversos_procdiver_in" btree (dv05_procdiver)
Foreign-key constraints:
    "diversos_numcgm_fk" FOREIGN KEY (dv05_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "diversos_procdiver_fk" FOREIGN KEY (dv05_procdiver) REFERENCES procdiver(dv09_procdiver) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "disbancodiver" CONSTRAINT "disbancodiver_coddiver_fk" FOREIGN KEY (k44_coddiver) REFERENCES diversos(dv05_coddiver) MATCH FULL DEFERRABLE
    TABLE "diverimportaold" CONSTRAINT "diverimportaold_diversos_fk" FOREIGN KEY (dv13_diversos) REFERENCES diversos(dv05_coddiver)
    TABLE "diverimportareg" CONSTRAINT "diverimportareg_diversos_fk" FOREIGN KEY (dv12_diversos) REFERENCES diversos(dv05_coddiver)
    TABLE "diversoslancamentotaxa" CONSTRAINT "diversoslancamentotaxa_diversos_fk" FOREIGN KEY (dv14_diversos) REFERENCES diversos(dv05_coddiver)
    TABLE "termodiver" CONSTRAINT "termodiver_coddiver_fk" FOREIGN KEY (dv10_coddiver) REFERENCES diversos(dv05_coddiver) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao     | sigla |  dataincl  |      rotulo      
--------+------------------------------------------+------------------+-------+------------+------------------
    372 | diversos                                 | diversos debitos | dv05  | 2003-11-03 | diversos debitos

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao            |            rotulo            
--------+------------------------------------------+------------------------------------------+---------------------------------+------------------------------
   3470 | dv05_coddiver                            | int4                                     | Código do diversos              | Código do diversos
   3471 | dv05_numcgm                              | int4                                     | Numcgm                          | Numcgm
   3472 | dv05_dtinsc                              | date                                     | Data da inscrição do registro.  | Data da Inscrição
   3473 | dv05_exerc                               | int4                                     | Ano de origem do débito.        | Ano de Origem
   3474 | dv05_numpre                              | int4                                     | Código de Arrecadação           | Código de Arrecadação
   3478 | dv05_vlrhis                              | float8                                   | Valor histórico do débito.      | Valor Histórico
   3479 | dv05_procdiver                           | int4                                     | Procedência deste diverso.      | Procedência
   4760 | dv05_numtot                              | int4                                     | Numero de parcelas do pagamento | Numero de parcelas
   4761 | dv05_privenc                             | date                                     | Primeiro vencimento             | Primeiro vencimento
   3481 | dv05_provenc                             | date                                     | Próximo vencimento.             | Próximo vencimento
   4762 | dv05_diaprox                             | int4                                     | Dia dos próximos vencimentos    | Dia dos próximos vencimentos
   3482 | dv05_oper                                | date                                     | Data da Operação                | Data da Operação
   3483 | dv05_valor                               | float8                                   | Valor corrigido do débito       | Valor Corrigido
   3480 | dv05_obs                                 | text                                     | Observações                     | Observações
  10552 | dv05_instit                              | int4                                     | Instituição                     | Instituição

```

# Exemplo

`select * from diversos limit 1`

```sql

-[ RECORD 1 ]--+----------------------------------------
dv05_coddiver  | 7
dv05_numcgm    | 103318
dv05_dtinsc    | 2011-10-13
dv05_exerc     | 2011
dv05_numpre    | 6500006
dv05_vlrhis    | 7422.6
dv05_procdiver | 24
dv05_numtot    | 1
dv05_privenc   | 2011-09-27
dv05_provenc   | 2011-09-27
dv05_diaprox   | 27
dv05_oper      | 2011-10-13
dv05_valor     | 7422.6
dv05_obs       | REF A PROCESSO ADM 4843 DE 02MAIO2011\r+
               | REF A ISS MAO DE OBRA PARA HABITE-SE
dv05_instit    | 1

```