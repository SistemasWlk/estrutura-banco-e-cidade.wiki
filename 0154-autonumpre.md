# Estrutura

```sql

               Table "fiscal.autonumpre"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 y17_numpre  | integer |           |          | 0
 y17_codauto | integer |           | not null | 0
Foreign-key constraints:
    "autonumpre_codauto_fk" FOREIGN KEY (y17_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao    |  dataincl  |     rotulo     
--------+------------------------------------------+----------------+------------+----------------
   1110 | autonumpre                               | Numpre do auto | 2005-05-16 | Numpre do auto

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    |           rotulo           
--------+------------------------------------------+------------------------------------------+------------------------------------------------+----------------------------
   6794 | y17_numpre                               | int4                                     | Número de Arrecadação que identifica um débito | Numpre
   6793 | y17_codauto                              | int4                                     | Código do Auto de Infração                     | Código do Auto de Infração

```

# Exemplo

`select * from autonumpre limit 1`

```sql

-[ RECORD 1 ]--------
y17_numpre  | 9385005
y17_codauto | 1

```