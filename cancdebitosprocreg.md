# Estrutura

```sql

                    Table "caixa.cancdebitosprocreg"
       Column       |       Type       | Collation | Nullable | Default 
--------------------+------------------+-----------+----------+---------
 k24_sequencia      | integer          |           | not null | 0
 k24_codigo         | integer          |           | not null | 0
 k24_cancdebitosreg | integer          |           | not null | 0
 k24_vlrhis         | double precision |           |          | 0
 k24_vlrcor         | double precision |           |          | 0
 k24_juros          | double precision |           |          | 0
 k24_multa          | double precision |           |          | 0
 k24_desconto       | double precision |           |          | 0
Indexes:
    "cancdebitosprocreg_sequ_pk" PRIMARY KEY, btree (k24_sequencia)
    "cancdebitosprocreg_cancdebitosreg_in" btree (k24_cancdebitosreg)
    "cancdebitosprocreg_codigo_in" btree (k24_codigo)
Foreign-key constraints:
    "cancdebitosprocreg_cancdebitosreg_fk" FOREIGN KEY (k24_cancdebitosreg) REFERENCES cancdebitosreg(k21_sequencia) MATCH FULL DEFERRABLE
    "cancdebitosprocreg_codigo_fk" FOREIGN KEY (k24_codigo) REFERENCES cancdebitosproc(k23_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |     descricao      | sigla |  dataincl  |       rotulo       
--------+------------------------------------------+--------------------+-------+------------+--------------------
   1234 | cancdebitosprocreg                       | cancdebitosprocreg | k24   | 2007-10-30 | cancdebitosprocreg

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |    descricao    |     rotulo      
--------+------------------------------------------+------------------------------------------+-----------------+-----------------
   7416 | k24_sequencia                            | int4                                     | Sequencia       | Sequencia
   7417 | k24_codigo                               | int4                                     | Codigo          | Codigo
   7418 | k24_cancdebitosreg                       | int4                                     | Cancela Debitos | Cancela Debitos
   7419 | k24_vlrhis                               | float8                                   | Valor Historico | Valor Historico
   7420 | k24_vlrcor                               | float8                                   | Valor Corrigido | Valor Corrigido
   7421 | k24_juros                                | float8                                   | Juros           | Juros
   7422 | k24_multa                                | float8                                   | Multa           | Multa
   7423 | k24_desconto                             | float8                                   | desconto        | Desconto

```

# Exemplo

`select * from cancdebitosprocreg limit 1`

```sql

-[ RECORD 1 ]------+------
k24_sequencia      | 1
k24_codigo         | 1
k24_cancdebitosreg | 1
k24_vlrhis         | 89.34
k24_vlrcor         | 89.34
k24_juros          | 0
k24_multa          | 0
k24_desconto       | 0

```