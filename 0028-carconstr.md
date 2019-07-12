# Estrutura

```sql

              Table "cadastro.carconstr"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 j48_matric | integer |           | not null | 0
 j48_idcons | integer |           | not null | 0
 j48_caract | integer |           | not null | 0
Indexes:
    "carconstr_matr_idco_cara_pk" PRIMARY KEY, btree (j48_matric, j48_idcons, j48_caract)
Foreign-key constraints:
    "carconstr_caract_idcons_fk" FOREIGN KEY (j48_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    "carconstr_matric_idcons_fk" FOREIGN KEY (j48_matric, j48_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                   descricao                    | sigla |  dataincl  
--------+------------------------------------------+------------------------------------------------+-------+------------
     31 | carconstr                                | cadastro das caracteristicas de uma construcao | j48   | 2003-01-01

```

## Campos

`select * from carconstr limit 1`

```sql

 codcam |                 nomecam                  |                 conteudo                 |           descricao           |      rotulo       
--------+------------------------------------------+------------------------------------------+-------------------------------+-------------------
    159 | j48_matric                               | int4                                     | Codigo da matricula do imovel | Matricula
    160 | j48_idcons                               | int4                                     | Codigo da construcao          | Codigo Construcao
    161 | j48_caract                               | int4                                     | Codigo da caracteristica      | Caracteristica

```

# Exemplo

`select * from carconstr limit 1`

```sql

-[ RECORD 1 ]-----
j48_matric | 70724
j48_idcons | 1
j48_caract | 100

```