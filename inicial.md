# Estrutura

```sql

                Table "juridico.inicial"
    Column    |  Type   | Collation | Nullable | Default 
--------------+---------+-----------+----------+---------
 v50_inicial  | integer |           | not null | 0
 v50_advog    | integer |           | not null | 0
 v50_data     | date    |           |          | 
 v50_id_login | integer |           | not null | 0
 v50_codlocal | integer |           | not null | 0
 v50_codmov   | integer |           |          | 0
 v50_instit   | integer |           | not null | 
 v50_situacao | integer |           |          | 
Indexes:
    "inicial_inic_pk" PRIMARY KEY, btree (v50_inicial)
    "inicial_instit_in" btree (v50_instit)
Foreign-key constraints:
    "inicial_advog_fk" FOREIGN KEY (v50_advog) REFERENCES advog(v57_numcgm) MATCH FULL DEFERRABLE
    "inicial_codlocal_fk" FOREIGN KEY (v50_codlocal) REFERENCES localiza(v54_codlocal) MATCH FULL DEFERRABLE
    "inicial_id_fk" FOREIGN KEY (v50_id_login) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "desmembramentoinicialhistorico" CONSTRAINT "desmembramentoinicialhistorico_v37_inicial" FOREIGN KEY (v37_inicial) REFERENCES inicial(v50_inicial)
    TABLE "desmembramentoinicialhistorico" CONSTRAINT "desmembramentoinicialhistorico_v37_inicial_old" FOREIGN KEY (v37_inicial_old) REFERENCES inicial(v50_inicial)
    TABLE "inicialcert_anulada" CONSTRAINT "inicialcert_anulada_inicial_fk" FOREIGN KEY (v49_inicial) REFERENCES inicial(v50_inicial) DEFERRABLE
    TABLE "inicialcert" CONSTRAINT "inicialcert_inicial_fk" FOREIGN KEY (v51_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    TABLE "inicialcodforo" CONSTRAINT "inicialcodforo_inicial_fk" FOREIGN KEY (v55_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    TABLE "inicialmov" CONSTRAINT "inicialmov_inicial_fk" FOREIGN KEY (v56_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    TABLE "inicialnomes" CONSTRAINT "inicialnomes_inicial_fk" FOREIGN KEY (v58_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    TABLE "inicialnumpre" CONSTRAINT "inicialnumpre_inicial_fk" FOREIGN KEY (v59_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    TABLE "inicialpartilha" CONSTRAINT "inicialpartilha_v35_inicial" FOREIGN KEY (v35_inicial) REFERENCES inicial(v50_inicial)
    TABLE "jurpeticoes" CONSTRAINT "jurpeticoes_inicial_fk" FOREIGN KEY (v60_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    TABLE "processoforoinicial" CONSTRAINT "processoforoinicial_inicial_fk" FOREIGN KEY (v71_inicial) REFERENCES inicial(v50_inicial)
    TABLE "termoini" CONSTRAINT "termoini_inicial_fk" FOREIGN KEY (inicial) REFERENCES inicial(v50_inicial) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                                                                   descricao                                                                                   | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------+------------
    108 | inicial                                  | uma inicial é a uniao de varias certidoes (de divida normal e de parcelamento) que sao enviadas pelo advogado para o foro a fim de abrir um processo para cobrar divida ativa | v50   | 2005-05-25

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                  |      rotulo      
--------+------------------------------------------+------------------------------------------+--------------------------------------------+------------------
    564 | v50_inicial                              | int4                                     | Código da Inicial gerada para as certidões | Inicial Numero
   2559 | v50_advog                                | int4                                     | Númedo do cgm para identificar o advogado  | Advogado
   2561 | v50_data                                 | date                                     | Data da geração da Inicial                 | Data Inicial
   2562 | v50_id_login                             | int4                                     | Código de identificação do usuário         | Código Usuário
   2563 | v50_codlocal                             | int4                                     | Código do Foro                             | Local Foro
   2566 | v50_codmov                               | int4                                     | Código do Movimento.                       | Movimento
  10651 | v50_instit                               | int4                                     | Código da Instituição                      | Cod. Instituição
  11063 | v50_situacao                             | int4                                     | 1 - ATIVA\r                               +| Situação
        |                                          |                                          | 2 - ANULADA                                | 

```

# Exemplo

`select * from inicial limit 1`

```sql

-[ RECORD 1 ]+-----------
v50_inicial  | 101901
v50_advog    | 2138
v50_data     | 2010-11-15
v50_id_login | 1
v50_codlocal | 0
v50_codmov   | 128699
v50_instit   | 1
v50_situacao | 1

```