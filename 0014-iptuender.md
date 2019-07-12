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

 codarq |                 nomearq                  |                     descricao                      | sigla |  dataincl  
--------+------------------------------------------+----------------------------------------------------+-------+------------
     32 | iptuender                                | Cadastro de endereco de entrega dos carnes de iptu | j43   | 2006-07-27


```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                        descricao                         |      rotulo       
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------+-------------------
    162 | j43_matric                               | int4                                     | Código da matrícula do imóvel                            | Matricula
    167 | j43_dest                                 | varchar(40)                              | Nome do destinatário do carnê                            | Nome Destinatário
    164 | j43_ender                                | varchar(40)                              | Nome do logradouro para onde quer enviar o carnê de IPTU | Logradouro
   2358 | j43_numimo                               | int4                                     | numero do imóvel para enviar o carnê de IPTU             | Número
   2360 | j43_comple                               | char(20)                                 | complemento do endereço                                  | complemento
   3587 | j43_bairro                               | varchar(40)                              | Código do bairro                                         | Bairro
    163 | j43_munic                                | varchar(20)                              | Nome da cidade do endereço de entrega.                   | Cidade
    166 | j43_uf                                   | char(2)                                  | Identificacao do estado                                  | UF
    165 | j43_cep                                  | char(8)                                  | Numero do cep no correio                                 | Cep
   2359 | j43_cxpost                               | int4                                     | caixa postal                                             | caixa postal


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