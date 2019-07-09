# Estrutura

```sql

                   Table "cadastro.carface"
       Column       |  Type   | Collation | Nullable | Default 
--------------------+---------+-----------+----------+---------
 j38_face           | integer |           | not null | 0
 j38_caract         | integer |           | not null | 0
 j38_datalancamento | date    |           |          | 
Indexes:
    "carface_face_cara_pk" PRIMARY KEY, btree (j38_face, j38_caract)
Foreign-key constraints:
    "carface_caract_fk" FOREIGN KEY (j38_caract) REFERENCES caracter(j31_codigo) MATCH FULL DEFERRABLE
    "carface_face_fk" FOREIGN KEY (j38_face) REFERENCES face(j37_face) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                            descricao                             | sigla |  dataincl  |         rotulo         
--------+------------------------------------------+------------------------------------------------------------------+-------+------------+------------------------
     18 | carface                                  | Cadastro das caracteristicas que identificam uma face de quadra. | j38   | 2003-01-01 | Caracteristica da Face

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |        descricao         |       rotulo       
--------+------------------------------------------+------------------------------------------+--------------------------+--------------------
  20929 |  j38_datalancamento                      | date                                     | Date de Lançamento       | Date de Lançamento
     77 | j38_face                                 | int4                                     | Codigo da Face de Quadra | Face
     78 | j38_caract                               | int4                                     | Codigo da caracteristica | Caracteristica

```

# Exemplo

`select * from carface limit 1`

```sql

-[ RECORD 1 ]------+------
j38_face           | 17765
j38_caract         | 815
j38_datalancamento | 

```