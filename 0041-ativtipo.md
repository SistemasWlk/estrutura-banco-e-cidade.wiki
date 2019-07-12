# Estrutura

```sql

                Table "issqn.ativtipo"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q80_ativ   | integer |           | not null | 0
 q80_tipcal | integer |           | not null | 0
Indexes:
    "ativtipo_ativ_tipc_pk" PRIMARY KEY, btree (q80_ativ, q80_tipcal)
Foreign-key constraints:
    "ativtipo_ativ_fk" FOREIGN KEY (q80_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    "ativtipo_tipcal_fk" FOREIGN KEY (q80_tipcal) REFERENCES tipcalc(q81_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |             descricao             | sigla |  dataincl  
--------+------------------------------------------+-----------------------------------+-------+------------
     50 | ativtipo                                 | tipos de calculo por atividade.\r+| q80   | 2005-05-09
        |                                          | informacao basica para calculo.   |       | 

```

## Campo

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao      |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------+---------------------
    301 | q80_ativ                                 | int4                                     | codigo da atividade | codigo da atividade
    302 | q80_tipcal                               | int4                                     | tipo de calculo     | tipo de calculo

```

# Exemplo

`select * from ativtipo limit 1`

```sql

-[ RECORD 1 ]--------
q80_ativ   | 99999902
q80_tipcal | 2

```