# Estrutura

```sql

              Table "cadastro.ruasbairro"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 j16_codigo | integer |           | not null | 0
 j16_lograd | integer |           | not null | 0
 j16_bairro | integer |           | not null | 0
Indexes:
    "ruasbairro_codi_pk" PRIMARY KEY, btree (j16_codigo)
Foreign-key constraints:
    "ruasbairro_bairro_fk" FOREIGN KEY (j16_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    "ruasbairro_lograd_fk" FOREIGN KEY (j16_lograd) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao    | sigla |  dataincl  |     rotulo     
--------+------------------------------------------+----------------+-------+------------+----------------
   1371 | ruasbairro                               | Bairro da rua  | j16   | 2006-01-17 | Bairro da rua 


```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                  |      rotulo       
--------+------------------------------------------+------------------------------------------+--------------------------------------------+-------------------
   8122 | j16_lograd                               | int4                                     | código do logradouro cadastrado no sistema | Cód. Logradouro
   8123 | j16_bairro                               | int4                                     | Código do bairro                           | Cód. do Bairro
   8121 | j16_codigo                               | int4                                     | Código Sequencial do registro              | Código Sequencial

```

# Exemplo

`select * from ruasbairro limit 1`

```sql

-[ RECORD 1 ]-
j16_codigo | 1
j16_lograd | 1
j16_bairro | 1

```