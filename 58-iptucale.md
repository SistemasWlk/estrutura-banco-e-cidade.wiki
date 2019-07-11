# Estrutura

```sql

                   Table "cadastro.iptucale"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 j22_anousu | integer          |           | not null | 0
 j22_matric | integer          |           | not null | 0
 j22_idcons | integer          |           | not null | 0
 j22_areaed | double precision |           |          | 0
 j22_vm2    | double precision |           |          | 0
 j22_pontos | integer          |           |          | 0
 j22_valor  | double precision |           |          | 0
Indexes:
    "iptucale_ae_matr_idco_pk" PRIMARY KEY, btree (j22_anousu, j22_matric, j22_idcons)
Foreign-key constraints:
    "iptucale_matric_idcons_fk" FOREIGN KEY (j22_matric, j22_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                         descricao                         | sigla |  dataincl  
--------+------------------------------------------+-----------------------------------------------------------+-------+------------
    123 | iptucale                                 | Registra os valores venais calculados para as construcoes | j22   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    |       rotulo        
--------+------------------------------------------+------------------------------------------+------------------------------------------------+---------------------
    661 | j22_anousu                               | int4                                     | Exercício do calculo dos valores venais        | Exercicio
    662 | j22_matric                               | int4                                     | matricula do Imóvel                            | Matricula
    663 | j22_idcons                               | int4                                     | Codigo da construcao                           | Construcao
    664 | j22_areaed                               | float8                                   | Area construida e processado no calculo        | Area Construida
    665 | j22_vm2                                  | float8                                   | Valor do m2 da construcao utilizado no calculo | Valor M2 Construcao
    666 | j22_pontos                               | int4                                     | Numero de pontos processados no calculo        | Pontuacao
    667 | j22_valor                                | float8                                   | Valor venal calculado para a edificacao        | Valor venal

```

# Exemplo

`select * from iptucale limit 1`

```sql

-[ RECORD 1 ]--------
j22_anousu | 2012
j22_matric | 129779
j22_idcons | 1
j22_areaed | 84.56
j22_vm2    | 510.2
j22_pontos | 0
j22_valor  | 36671.14

```