# Estrutura

```sql

                 Table "fiscal.levcgm"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 y93_codlev | integer |           | not null | 0
 y93_numcgm | integer |           | not null | 0
Indexes:
    "levcgm_codl_pk" PRIMARY KEY, btree (y93_codlev)
Foreign-key constraints:
    "levcgm_codlev_fk" FOREIGN KEY (y93_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    "levcgm_numcgm_fk" FOREIGN KEY (y93_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                         descricao                         |  dataincl  | rotulo 
--------+------------------------------------------+-----------------------------------------------------------+------------+--------
    712 | levcgm                                   | número do cgm caso não exista inscrição para levantamento | 2004-07-20 | levcgm

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                     descricao                                     |         rotulo         
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------+------------------------
   5025 | y93_codlev                               | int4                                     | Código do Levantamento                                                            | Código do Levantamento
   5026 | y93_numcgm                               | int4                                     | Numero de Identificação do Contribuinte ou Empresa no Cadastro geral do Município | Numcgm

```

# Exemplo

`select * from levcgm limit 1`

```sql

-[ RECORD 1 ]------
y93_codlev | 27
y93_numcgm | 125234

```