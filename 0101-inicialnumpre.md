# Estrutura

```sql

             Table "juridico.inicialnumpre"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 v59_inicial | integer |           | not null | 0
 v59_numpre  | integer |           | not null | 0
Indexes:
    "inicialnumpre_inic_nump_pk" PRIMARY KEY, btree (v59_inicial, v59_numpre)
    "inicialnumpre_numpre_in" btree (v59_numpre)
Foreign-key constraints:
    "inicialnumpre_inicial_fk" FOREIGN KEY (v59_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |          descricao          | sigla |  dataincl  |    rotulo     
--------+------------------------------------------+-----------------------------+-------+------------+---------------
   1117 | inicialnumpre                            | guarda a inicial e o numpre | v59   | 2005-05-27 | inicialnumpre

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    |     rotulo     
--------+------------------------------------------+------------------------------------------+------------------------------------------------+----------------
   4661 | v59_inicial                              | int4                                     | Código da Inicial gerada para as certidões     | Inicial Numero
   6820 | v59_numpre                               | int4                                     | Número de Arrecadação que identifica um débito | Numpre

```

# Exemplo

`select * from inicialnumpre limit 1`

```sql

-[ RECORD 1 ]--------
v59_inicial | 129167
v59_numpre  | 6521810

```