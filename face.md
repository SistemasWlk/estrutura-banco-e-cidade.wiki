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

-[ RECORD 1 ]-------------------------------------------
codarq      | 15
nomearq     | face                                    
descricao   | Cadastro das faces de quadras do municipio
sigla       | j37  
dataincl    | 2007-06-25
rotulo      | Face de Quadra

```

## Campos

```sql

-[ RECORD 1 ]----------------------------------------------------------------------------------------
codcam    | 62
nomecam   | j37_face                                
conteudo  | int4                                    
descricao | Código da face de quadra que identifica um setor, quadra e rua
rotulo    | Cód. Face
-[ RECORD 2 ]----------------------------------------------------------------------------------------
codcam    | 63
nomecam   | j37_setor                               
conteudo  | char(4)                                 
descricao | Codigo do setor
rotulo    | Setor
-[ RECORD 3 ]----------------------------------------------------------------------------------------
codcam    | 64
nomecam   | j37_quadra                              
conteudo  | char(4)                                 
descricao | Codigo da Quadra
rotulo    | Quadra
-[ RECORD 4 ]----------------------------------------------------------------------------------------
codcam    | 65
nomecam   | j37_codigo                              
conteudo  | int4                                    
descricao | Código do logradouro onde a face está localizada.
rotulo    | Logradouro
-[ RECORD 5 ]----------------------------------------------------------------------------------------
codcam    | 66
nomecam   | j37_lado                                
conteudo  | char(1)                                 
descricao | Identificacao do lado da face em relacao a numeracao\r                                   +
          | I - Impar\r                                                                              +
          | P - Par
rotulo    | Lado
-[ RECORD 6 ]----------------------------------------------------------------------------------------
codcam    | 67
nomecam   | j37_valor                               
conteudo  | float8                                  
descricao | Valor do m2 da face de quadra para calculo do iptu
rotulo    | Valor M2 terreno
-[ RECORD 7 ]----------------------------------------------------------------------------------------
codcam    | 68
nomecam   | j37_exten                               
conteudo  | float8                                  
descricao | É a distância entre as duas esquinas onde a face está localizada.
rotulo    | Extensão
-[ RECORD 8 ]----------------------------------------------------------------------------------------
codcam    | 69
nomecam   | j37_profr                               
conteudo  | float8                                  
descricao | Valor em metros lineares da profundidade da quadra
rotulo    | Profundidade Quadra
-[ RECORD 9 ]----------------------------------------------------------------------------------------
codcam    | 70
nomecam   | j37_outros                              
conteudo  | varchar(40)                             
descricao | Identificar dados nao constantes nos arquivos.\r                                         +
          | Utilizado normalmente em conversao de sistemas
rotulo    | Outros Dados
-[ RECORD 10 ]---------------------------------------------------------------------------------------
codcam    | 807
nomecam   | j37_vlcons                              
conteudo  | float8                                  
descricao | Valor do m2 a ser calculado no iptu para as construcoes de uma determinada face de quadra
rotulo    | Valor M2 Construção
-[ RECORD 11 ]---------------------------------------------------------------------------------------
codcam    | 5086
nomecam   | j37_zona                                
conteudo  | int4                                    
descricao | Zona fiscal
rotulo    | Zona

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