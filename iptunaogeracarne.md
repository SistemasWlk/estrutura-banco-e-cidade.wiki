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

-[ RECORD 1 ]-----------------------------------------
codarq      | 1384
nomearq     | iptunaogeracarne                        
descricao   | Nao gera carne
sigla       | j66  
dataincl    | 2006-01-23
rotulo      | Nao gera carne

```

## Campos

```sql

-[ RECORD 1 ]---------------------------------------
codcam    | 8217
nomecam   | j66_sequencial                          
conteudo  | int4                                    
descricao | Sequencial
rotulo    | Sequencial
-[ RECORD 2 ]---------------------------------------
codcam    | 8218
nomecam   | j66_data                                
conteudo  | date                                    
descricao | Data de lancamento
rotulo    | Data de lancamento
-[ RECORD 3 ]---------------------------------------
codcam    | 8219
nomecam   | j66_usuario                             
conteudo  | int4                                    
descricao | codigo do usuario
rotulo    | Cod. Usuário

```

# Exemplo

`select * from iptunaogeracarne limit 1`

```sql

-[ RECORD 1 ]--+-----------
j66_sequencial | 1
j66_data       | 2011-01-01
j66_usuario    | 1

```