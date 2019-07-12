# Estrutura

```sql

                                Table "divida.termoanu"
     Column     |         Type         | Collation | Nullable |        Default         
----------------+----------------------+-----------+----------+------------------------
 v09_sequencial | integer              |           | not null | 0
 v09_parcel     | integer              |           | not null | 0
 v09_usuario    | integer              |           | not null | 0
 v09_data       | date                 |           |          | 
 v09_hora       | character varying(5) |           |          | '0'::character varying
 v09_motivo     | text                 |           |          | '0'::text
Indexes:
    "termoanu_sequ_pk" PRIMARY KEY, btree (v09_sequencial)
    "v09_parcel" UNIQUE, btree (v09_parcel)
Foreign-key constraints:
    "termoanu_parcel_fk" FOREIGN KEY (v09_parcel) REFERENCES termo(v07_parcel) MATCH FULL DEFERRABLE
    "termoanu_usuario_fk" FOREIGN KEY (v09_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "termoanuproc" CONSTRAINT "termoanuproc_termoanu_fk" FOREIGN KEY (v22_termoanu) REFERENCES termoanu(v09_sequencial) MATCH FULL DEFERRABLE
    TABLE "termoanusimula" CONSTRAINT "termoanusimula_termoanu_fk" FOREIGN KEY (v20_termoanu) REFERENCES termoanu(v09_sequencial) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |            descricao            | sigla |  dataincl  |  rotulo  
--------+------------------------------------------+---------------------------------+-------+------------+----------
   1697 | termoanu                                 | Termos de Parcelamento Anulados | v09   | 2007-02-08 | termoanu

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                     descricao                      |      rotulo       
--------+------------------------------------------+------------------------------------------+----------------------------------------------------+-------------------
   9886 | v09_sequencial                           | int4                                     | Código sequencial                                  | Código sequencial
   9887 | v09_parcel                               | int4                                     | Código do Parcelamento                             | Parcelamento
   9890 | v09_usuario                              | int4                                     | usuário que executou a anulação do do parcelamento | Usuário
   9888 | v09_data                                 | date                                     | Data da anulação do parcelamento                   | Data
   9889 | v09_hora                                 | varchar(5)                               | Hora do Parcelamento                               | Hora
   9923 | v09_motivo                               | text                                     | Motivo do anulamento                               | Motivo

```

# Exemplo

`select * from termoanu limit 1`

```sql

-[ RECORD 1 ]--+-----------------------------
v09_sequencial | 228889
v09_parcel     | 2003163
v09_usuario    | 181
v09_data       | 2012-04-19
v09_hora       | 10:55
v09_motivo     | solicitou novo parcelamento.

```