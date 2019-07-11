# Estrutura

```sql

                     Table "caixa.cancdebitosreg"
    Column     |         Type         | Collation | Nullable | Default 
---------------+----------------------+-----------+----------+---------
 k21_sequencia | bigint               |           | not null | 0
 k21_codigo    | bigint               |           | not null | 0
 k21_numpre    | integer              |           |          | 0
 k21_numpar    | integer              |           |          | 0
 k21_receit    | integer              |           | not null | 0
 k21_data      | date                 |           |          | 
 k21_hora      | character varying(5) |           |          | 
 k21_obs       | text                 |           |          | 
Indexes:
    "cancdebitosreg_sequ_pk" PRIMARY KEY, btree (k21_sequencia)
    "cancdebitosreg_numpre_numpar_receit_in" UNIQUE, btree (k21_numpre, k21_numpar, k21_receit)
    "cancdebitosreg_codigo_in" btree (k21_codigo)
Foreign-key constraints:
    "cancdebitosreg_codigo_fk" FOREIGN KEY (k21_codigo) REFERENCES cancdebitos(k20_codigo) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "cancdebitosprocreg" CONSTRAINT "cancdebitosprocreg_cancdebitosreg_fk" FOREIGN KEY (k24_cancdebitosreg) REFERENCES cancdebitosreg(k21_sequencia) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |            descricao             | sigla |  dataincl  
--------+------------------------------------------+----------------------------------+-------+------------
   1218 | cancdebitosreg                           | Registros dos débitos a cancelar | k21   | 2007-10-30

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                        descricao                         |   rotulo    
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------+-------------
   7330 | k21_sequencia                            | int8                                     | Sequencia                                                | Sequencia
   7331 | k21_codigo                               | int8                                     | Código                                                   | Código
   7332 | k21_numpre                               | int4                                     | Número de Arrecadação que identifica um débito           | Numpre
   7333 | k21_numpar                               | int4                                     | Número que identifica a Parcela de um determinado débito | Parcela
   7334 | k21_receit                               | int4                                     | Código da receita no sistema tributário.                 | Receita
   7335 | k21_data                                 | date                                     | Data                                                     | Data
   7336 | k21_hora                                 | varchar(5)                               | Hora                                                     | Hora
   7337 | k21_obs                                  | text                                     | Observações                                              | Observações

```

# Exemplo

`select * from cancdebitosreg limit 1`

```sql

-[ RECORD 1 ]-+----------------------------------
k21_sequencia | 1
k21_codigo    | 1
k21_numpre    | 3909916
k21_numpar    | 1
k21_receit    | 212
k21_data      | 2011-08-28
k21_hora      | 00:00
k21_obs       | MIGRACAO SITM - STATUS DESATIVADO

```