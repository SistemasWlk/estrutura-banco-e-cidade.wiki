# Estrutura

```sql

                              Table "cadastro.iptuender"
    Column     |         Type          | Collation | Nullable |        Default         
---------------+-----------------------+-----------+----------+------------------------
 j43_matric    | integer               |           | not null | 0
 j43_dest      | character varying(40) |           |          | 
 j43_ender     | character varying(40) |           |          | 
 j43_numimo    | integer               |           |          | 0
 j43_comple    | character(20)         |           |          | 
 j43_bairro    | character varying(40) |           |          | '0'::character varying
 j43_munic     | character varying(20) |           |          | 
 j43_uf        | character(2)          |           |          | 
 j43_cep       | character(8)          |           |          | 
 j43_cxpost    | integer               |           |          | 0
 j43_codbairro | integer               |           |          | 
 j43_codigo    | integer               |           |          | 
Indexes:
    "iptuender_matr_pk" PRIMARY KEY, btree (j43_matric)
Foreign-key constraints:
    "iptuender_matric_fk" FOREIGN KEY (j43_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

-[ RECORD 1 ]---------------------------------------------------
codarq      | 32
nomearq     | iptuender                               
descricao   | Cadastro de endereco de entrega dos carnes de iptu
sigla       | j43  
dataincl    | 2006-07-27

```

## Campos

```sql

-[ RECORD 1 ]-------------------------------------------------------
codcam    | 162
nomecam   | j43_matric                              
conteudo  | int4                                    
descricao | Código da matrícula do imóvel
rotulo    | Matricula
-[ RECORD 2 ]-------------------------------------------------------
codcam    | 167
nomecam   | j43_dest                                
conteudo  | varchar(40)                             
descricao | Nome do destinatário do carnê
rotulo    | Nome Destinatário
-[ RECORD 3 ]-------------------------------------------------------
codcam    | 164
nomecam   | j43_ender                               
conteudo  | varchar(40)                             
descricao | Nome do logradouro para onde quer enviar o carnê de IPTU
rotulo    | Logradouro
-[ RECORD 4 ]-------------------------------------------------------
codcam    | 2358
nomecam   | j43_numimo                              
conteudo  | int4                                    
descricao | numero do imóvel para enviar o carnê de IPTU
rotulo    | Número
-[ RECORD 5 ]-------------------------------------------------------
codcam    | 2360
nomecam   | j43_comple                              
conteudo  | char(20)                                
descricao | complemento do endereço
rotulo    | complemento
-[ RECORD 6 ]-------------------------------------------------------
codcam    | 3587
nomecam   | j43_bairro                              
conteudo  | varchar(40)                             
descricao | Código do bairro
rotulo    | Bairro
-[ RECORD 7 ]-------------------------------------------------------
codcam    | 163
nomecam   | j43_munic                               
conteudo  | varchar(20)                             
descricao | Nome da cidade do endereço de entrega.
rotulo    | Cidade
-[ RECORD 8 ]-------------------------------------------------------
codcam    | 166
nomecam   | j43_uf                                  
conteudo  | char(2)                                 
descricao | Identificacao do estado
rotulo    | UF
-[ RECORD 9 ]-------------------------------------------------------
codcam    | 165
nomecam   | j43_cep                                 
conteudo  | char(8)                                 
descricao | Numero do cep no correio
rotulo    | Cep
-[ RECORD 10 ]------------------------------------------------------
codcam    | 2359
nomecam   | j43_cxpost                              
conteudo  | int4                                    
descricao | caixa postal
rotulo    | caixa postal

```

# Exemplo

`select * from iptuender limit 1`

```sql

-[ RECORD 1 ]-+-----------------------
j43_matric    | 106985
j43_dest      | 
j43_ender     | RUA DES. LIMA E CASTRO
j43_numimo    | 85
j43_comple    | APT. 1102           
j43_bairro    | FONSECA
j43_munic     | NITEROI
j43_uf        | RJ
j43_cep       | 24120350
j43_cxpost    | 0
j43_codbairro | 
j43_codigo    | 

```