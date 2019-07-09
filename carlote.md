# Estrutura

```sql

               Table "cadastro.carlote"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 j35_idbql  | integer |           | not null | 0
 j35_caract | integer |           | not null | 0
 j35_dtlanc | date    |           |          | 
Indexes:
    "carlote_idbq_cara_pk" PRIMARY KEY, btree (j35_idbql, j35_caract)
Foreign-key constraints:
    "carlote_caract_fk" FOREIGN KEY (j35_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    "carlote_idbql_fk" FOREIGN KEY (j35_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE

```

# Dados sobre Estrtura

## Tabela

```sql

 codarq |                 nomearq                  |               descricao                | sigla |  dataincl  |     rotulo      
--------+------------------------------------------+----------------------------------------+-------+------------+-----------------
     23 | carlote                                  | Cadastro das caracteristicas dos lotes | j35   | 2003-01-01 | Caracteristicas

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao            |       rotulo       
--------+------------------------------------------+------------------------------------------+---------------------------------+--------------------
     96 | j35_idbql                                | int4                                     | Codigo de Identificacao do Lote | Id lote
     97 | j35_caract                               | int4                                     | Codigo da caracteristica        | Caracteristica
   8069 | j35_dtlanc                               | date                                     | Data de lancamento              | Data de lancamento

```

# Exemplo

`select * from carlote limit 1`

```sql

-[ RECORD 1 ]-----
j35_idbql  | 90553
j35_caract | 34
j35_dtlanc | 

```