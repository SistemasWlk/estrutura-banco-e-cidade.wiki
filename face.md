# Estrutura

```sql

                        Table "cadastro.face"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j37_face   | integer               |           | not null | 0
 j37_setor  | character(4)          |           | not null | 
 j37_quadra | character(4)          |           |          | 
 j37_codigo | integer               |           | not null | 0
 j37_lado   | character(1)          |           |          | 
 j37_valor  | double precision      |           |          | 0
 j37_exten  | double precision      |           |          | 0
 j37_profr  | double precision      |           |          | 0
 j37_outros | character varying(40) |           |          | 
 j37_vlcons | double precision      |           |          | 0
 j37_zona   | integer               |           |          | 0
 j37_cep    | character varying(8)  |           |          | 
Indexes:
    "face_face_pk" PRIMARY KEY, btree (j37_face)
    "face_se_qu_co_in" UNIQUE, btree (j37_setor, j37_quadra, j37_codigo)
Foreign-key constraints:
    "face_codigo_fk" FOREIGN KEY (j37_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    "face_setor_fk" FOREIGN KEY (j37_setor) REFERENCES setor(j30_codi) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "carface" CONSTRAINT "carface_face_fk" FOREIGN KEY (j38_face) REFERENCES face(j37_face) MATCH FULL DEFERRABLE
    TABLE "facevalor" CONSTRAINT "facevalor_face_fk" FOREIGN KEY (j81_face) REFERENCES face(j37_face) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                 descricao                  | sigla |  dataincl  |     rotulo     
--------+------------------------------------------+--------------------------------------------+-------+------------+----------------
     15 | face                                     | Cadastro das faces de quadras do municipio | j37   | 2007-06-25 | Face de Quadra

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                         descricao                                         |       rotulo        
--------+------------------------------------------+------------------------------------------+-------------------------------------------------------------------------------------------+---------------------
     62 | j37_face                                 | int4                                     | Código da face de quadra que identifica um setor, quadra e rua                            | Cód. Face
     63 | j37_setor                                | char(4)                                  | Codigo do setor                                                                           | Setor
     64 | j37_quadra                               | char(4)                                  | Codigo da Quadra                                                                          | Quadra
     65 | j37_codigo                               | int4                                     | Código do logradouro onde a face está localizada.                                         | Logradouro
     66 | j37_lado                                 | char(1)                                  | Identificacao do lado da face em relacao a numeracao\r                                   +| Lado
        |                                          |                                          | I - Impar\r                                                                              +| 
        |                                          |                                          | P - Par                                                                                   | 
     67 | j37_valor                                | float8                                   | Valor do m2 da face de quadra para calculo do iptu                                        | Valor M2 terreno
     68 | j37_exten                                | float8                                   | É a distância entre as duas esquinas onde a face está localizada.                         | Extensão
     69 | j37_profr                                | float8                                   | Valor em metros lineares da profundidade da quadra                                        | Profundidade Quadra
     70 | j37_outros                               | varchar(40)                              | Identificar dados nao constantes nos arquivos.\r                                         +| Outros Dados
        |                                          |                                          | Utilizado normalmente em conversao de sistemas                                            | 
    807 | j37_vlcons                               | float8                                   | Valor do m2 a ser calculado no iptu para as construcoes de uma determinada face de quadra | Valor M2 Construção
   5086 | j37_zona                                 | int4                                     | Zona fiscal                                                                               | Zona

```

# Exemplo

`select * from face limit 1`

```sql

-[ RECORD 1 ]--------
j37_face   | 18567
j37_setor  | 9023
j37_quadra | 4333
j37_codigo | 2417
j37_lado   | I
j37_valor  | 0
j37_exten  | 0
j37_profr  | 0
j37_outros | 
j37_vlcons | 0
j37_zona   | 0
j37_cep    | 24900435

```