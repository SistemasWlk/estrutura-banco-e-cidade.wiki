# Estrutura

```sql

                Table "fiscal.levinscr"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 y62_codlev | integer |           | not null | 0
 y62_inscr  | integer |           | not null | 0
Indexes:
    "levinscr_codl_pk" PRIMARY KEY, btree (y62_codlev)
Foreign-key constraints:
    "levinscr_codlev_fk" FOREIGN KEY (y62_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    "levinscr_inscr_fk" FOREIGN KEY (y62_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                          descricao                          |  dataincl  |  rotulo  
--------+------------------------------------------+-------------------------------------------------------------+------------+----------
    711 | levinscr                                 | número da inscrição do issqn se existir para o levantamento | 2004-07-20 | levinscr

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------+------------------------
   5023 | y62_codlev                               | int4                                     | Código do Levantamento | Código do Levantamento
   5024 | y62_inscr                                | int4                                     | Inscricao no issqn     | Inscricao

```

# Exemplo

`select * from levinscr limit 1`

```sql

-[ RECORD 1 ]----
y62_codlev | 26
y62_inscr  | 2474

```