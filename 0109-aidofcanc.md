# Estrutura

```sql

                Table "fiscal.aidofcanc"
    Column    |  Type   | Collation | Nullable | Default 
--------------+---------+-----------+----------+---------
 y03_codigo   | integer |           | not null | 0
 y03_aidof    | integer |           | not null | 0
 y03_data     | date    |           |          | 
 y03_usuario  | integer |           | not null | 0
 y03_obs      | text    |           |          | 
 y03_tipocanc | boolean |           |          | false
Indexes:
    "aidofcanc_codi_pk" PRIMARY KEY, btree (y03_codigo)
Foreign-key constraints:
    "aidofcanc_aidof_fk" FOREIGN KEY (y03_aidof) REFERENCES aidof(y08_codigo) MATCH FULL DEFERRABLE
    "aidofcanc_usuario_fk" FOREIGN KEY (y03_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao       |  dataincl  |        rotulo         
--------+------------------------------------------+-----------------------+------------+-----------------------
   1559 | aidofcanc                                | Cancelamento de aidof | 2006-06-26 | Cancelamento de aidof

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                           descricao                           |       rotulo       
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------+--------------------
   9107 | y03_codigo                               | int4                                     | Código Sequencial do registro                                 | Código Sequencial 
   9108 | y03_aidof                                | int4                                     | código do Aidof                                               | Código do Aidof
   9109 | y03_data                                 | date                                     | Data do Cancelamento                                          | Data Cancelamento
   9110 | y03_usuario                              | int4                                     | codigo do usuario                                             | Cod. Usuário
   9111 | y03_obs                                  | text                                     | Observação                                                    | Observação
   9113 | y03_tipocanc                             | bool                                     | se for cancelamento de aidof \r                              +| Cancelamento
        |                                          |                                          |           t = true\r                                         +| 
        |                                          |                                          | se for cancelamento do cancelamento do aidof               \r+| 
        |                                          |                                          |           f = false                                           | 

```

# Exemplo

`select * from aidofcanc limit 1`

```sql
```