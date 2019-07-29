# Estrutura

```sql

                        Table "itbi.itburbano"
      Column       |       Type       | Collation | Nullable | Default 
-------------------+------------------+-----------+----------+---------
 it05_guia         | bigint           |           | not null | 0
 it05_frente       | double precision |           |          | 0
 it05_fundos       | double precision |           |          | 0
 it05_direito      | double precision |           |          | 0
 it05_esquerdo     | double precision |           |          | 0
 it05_itbisituacao | bigint           |           | not null | 0
Indexes:
    "itburbano_guia_pk" PRIMARY KEY, btree (it05_guia)
Foreign-key constraints:
    "itburbano_guia_fk" FOREIGN KEY (it05_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE
    "itburbano_itbisituacao_fk" FOREIGN KEY (it05_itbisituacao) REFERENCES itbisituacao(it07_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |          descricao           |  dataincl  |   rotulo    
--------+------------------------------------------+------------------------------+------------+-------------
    796 | itburbano                                | Dados da guia de ITBI Urbano | 2004-10-11 | ITBI Urbano

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                        descricao                         |         rotulo         
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------+------------------------
   5401 | it05_guia                                | int8                                     | Número da guia de ITBI                                   | Número da guia de ITBI
   5403 | it05_frente                              | float8                                   | Frente                                                   | Frente
   5405 | it05_fundos                              | float8                                   | Fundos                                                   | Fundos
   5404 | it05_direito                             | float8                                   | Lado Direito                                             | Lado Direito
   5406 | it05_esquerdo                            | float8                                   | Esquerdo                                                 | Esquerdo
   5414 | it05_itbisituacao                        | int8                                     | Posicionamento do imóvel na quadra onde está localizado. | Situação

```

# Exemplo

`select * from itburbano limit 1`

```sql

-[ RECORD 1 ]-----+-------
it05_guia         | 523251
it05_frente       | 0
it05_fundos       | 0
it05_direito      | 0
it05_esquerdo     | 0
it05_itbisituacao | 1

```