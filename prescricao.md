# Estrutura

```sql

                       Table "caixa.prescricao"
    Column    |         Type         | Collation | Nullable | Default 
--------------+----------------------+-----------+----------+---------
 k31_codigo   | integer              |           | not null | 0
 k31_data     | date                 |           |          | 
 k31_hora     | character varying(5) |           |          | 
 k31_usuario  | integer              |           | not null | 0
 k31_obs      | text                 |           |          | 
 k31_instit   | integer              |           | not null | 
 k31_situacao | integer              |           |          | 
Indexes:
    "prescricao_codi_pk" PRIMARY KEY, btree (k31_codigo)
    "prescricao_instit_in" btree (k31_instit)
Foreign-key constraints:
    "prescricao_instit_fk" FOREIGN KEY (k31_instit) REFERENCES db_config(codigo) MATCH FULL DEFERRABLE
    "prescricao_usuario_fk" FOREIGN KEY (k31_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "arreprescr" CONSTRAINT "arreprescr_prescricao_fk" FOREIGN KEY (k30_prescricao) REFERENCES prescricao(k31_codigo) MATCH FULL DEFERRABLE
    TABLE "prescricaolista" CONSTRAINT "prescricaolista_prescricao_fk" FOREIGN KEY (k122_prescricao) REFERENCES prescricao(k31_codigo)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao       | sigla |  dataincl  |        rotulo         
--------+------------------------------------------+-----------------------+-------+------------+-----------------------
   1237 | prescricao                               | Prescricao de débitos | k31   | 2005-10-05 | Prescricao de débitos

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao       |        rotulo        
--------+------------------------------------------+------------------------------------------+----------------------+----------------------
   7449 | k31_codigo                               | int4                                     | Código da prescricao | Código da prescricao
   7450 | k31_data                                 | date                                     | Data do lancamento   | Data do lancamento
   7451 | k31_hora                                 | varchar(5)                               | Hora do lancamento   | Hora do lancamento
   7452 | k31_usuario                              | int4                                     | codigo do usuario    | Cod. Usuário
   7582 | k31_obs                                  | text                                     | Observações          | Observações
  10670 | k31_instit                               | int4                                     | Código Instituição   | Cod. Instituição
  17633 | k31_situacao                             | int4                                     | Situação             | Situação

```

# Exemplo

`select * from prescricao limit 1`

```sql

-[ RECORD 1 ]+--------------
k31_codigo   | 1
k31_data     | 2001-01-01
k31_hora     | 00:00
k31_usuario  | 1
k31_obs      | migracao SITM
k31_instit   | 1
k31_situacao | 1

```