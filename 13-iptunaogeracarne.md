# Estrutura

```sql

             Table "cadastro.iptunaogeracarne"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 j66_sequencial | integer |           | not null | 0
 j66_data       | date    |           |          | 
 j66_usuario    | integer |           | not null | 0
Indexes:
    "iptunaogeracarne_sequ_pk" PRIMARY KEY, btree (j66_sequencial)
Foreign-key constraints:
    "iptunaogeracarne_usuario_fk" FOREIGN KEY (j66_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "iptunaogeracarnecgm" CONSTRAINT "iptunaogeracarnecgm_naogeracarne_fk" FOREIGN KEY (j68_naogeracarne) REFERENCES iptunaogeracarne(j66_sequencial) MATCH FULL DEFERRABLE
    TABLE "iptunaogeracarnematric" CONSTRAINT "iptunaogeracarnematric_naogeracarne_fk" FOREIGN KEY (j131_naogeracarne) REFERENCES iptunaogeracarne(j66_sequencial) MATCH FULL DEFERRABLE
    TABLE "iptunaogeracarnesetqua" CONSTRAINT "iptunaogeracarnesetqua_naogeracarne_fk" FOREIGN KEY (j67_naogeracarne) REFERENCES iptunaogeracarne(j66_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao    | sigla |  dataincl  |     rotulo     
--------+------------------------------------------+----------------+-------+------------+----------------
   1384 | iptunaogeracarne                         | Nao gera carne | j66   | 2006-01-23 | Nao gera carne

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao      |       rotulo       
--------+------------------------------------------+------------------------------------------+--------------------+--------------------
   8217 | j66_sequencial                           | int4                                     | Sequencial         | Sequencial
   8218 | j66_data                                 | date                                     | Data de lancamento | Data de lancamento
   8219 | j66_usuario                              | int4                                     | codigo do usuario  | Cod. Usuário

```

# Exemplo

`select * from iptunaogeracarne limit 1`

```sql

-[ RECORD 1 ]--+-----------
j66_sequencial | 1
j66_data       | 2011-01-01
j66_usuario    | 1

```