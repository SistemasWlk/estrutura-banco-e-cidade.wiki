# Estrutura

```sql

               Table "cadastro.iptunump"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 j20_anousu | integer |           | not null | 0
 j20_matric | integer |           | not null | 0
 j20_numpre | integer |           |          | 0
Indexes:
    "iptunump_ae_matr_pk" PRIMARY KEY, btree (j20_anousu, j20_matric)
    "iptunump_numpre_in" btree (j20_numpre)
Foreign-key constraints:
    "iptunump_matric_fk" FOREIGN KEY (j20_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                      descricao                                      | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------------------------------------------------------+-------+------------
    118 | iptunump                                 | Contem dados referentes aos numpres (códigos de arrecadacao) gerados para os carnês | j20   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                         descricao                          |  rotulo   
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------+-----------
    648 | j20_anousu                               | int4                                     | Exercicio do calculo.                                      | Exercício
    649 | j20_matric                               | int4                                     | Matricula do imóvel                                        | Matrícula
    650 | j20_numpre                               | int4                                     | Código de arrecadacao do gerado para identificar um débito | Numpre

```

# Exemplo

`select * from iptunump limit 1`

```sql

-[ RECORD 1 ]----
j20_anousu | 2001
j20_matric | 1
j20_numpre | 1

```