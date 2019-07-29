# Estrutura

```sql

                          Table "itbi.itbinome"
    Column     |          Type          | Collation | Nullable | Default 
---------------+------------------------+-----------+----------+---------
 it03_seq      | bigint                 |           | not null | 0
 it03_guia     | bigint                 |           | not null | 0
 it03_tipo     | character(1)           |           |          | 
 it03_princ    | boolean                |           |          | false
 it03_nome     | character varying(40)  |           |          | 
 it03_sexo     | character(1)           |           |          | 
 it03_cpfcnpj  | character varying(14)  |           |          | 
 it03_endereco | character varying(100) |           |          | 
 it03_numero   | bigint                 |           |          | 0
 it03_compl    | character varying(100) |           |          | 
 it03_cxpostal | character varying(20)  |           |          | 0
 it03_bairro   | character varying(40)  |           |          | 
 it03_munic    | character varying(40)  |           |          | 
 it03_uf       | character varying(2)   |           |          | 
 it03_cep      | character varying(8)   |           |          | 
 it03_mail     | character varying(50)  |           |          | 
Indexes:
    "itbinome_seq_pk" PRIMARY KEY, btree (it03_seq)
Foreign-key constraints:
    "itbinome_guia_fk" FOREIGN KEY (it03_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "itbinomecgm" CONSTRAINT "itbinomecgm_itbinome_fk" FOREIGN KEY (it21_itbinome) REFERENCES itbinome(it03_seq) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao              |  dataincl  |     rotulo      
--------+------------------------------------------+-------------------------------------+------------+-----------------
    794 | itbinome                                 | Nome(s) da guia sem cadastro no cgm | 2014-04-09 | Nome(s) da guia

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------+------------------------
   5378 | it03_seq                                 | int8                                     | Sequencia              | Sequencia
   5400 | it03_guia                                | int8                                     | Número da guia de ITBI | Número da guia de ITBI
   8996 | it03_tipo                                | char(1)                                  | Tipo                   | Tipo
   8997 | it03_princ                               | bool                                     | Principal              | Principal
   5379 | it03_nome                                | varchar(40)                              | Nome                   | Nome 
   9009 | it03_sexo                                | char(1)                                  | Sexo                   | Sexo
   5380 | it03_cpfcnpj                             | varchar(14)                              | CNPJ/CPF               | CNPJ/CPF 
   5381 | it03_endereco                            | varchar(100)                             | Endereco               | Endereco
   5382 | it03_numero                              | int8                                     | Número do imóvel       | Número
   5383 | it03_compl                               | varchar(100)                             | Complemento            | Complemento
   5384 | it03_cxpostal                            | varchar(20)                              | Caixa postal           | Caixa postal
   5385 | it03_bairro                              | varchar(40)                              | Bairro                 | Bairro 
   5386 | it03_munic                               | varchar(40)                              | Município              | Município 
   5388 | it03_uf                                  | varchar(2)                               | Unidade Federativa     | UF
   5387 | it03_cep                                 | varchar(8)                               | CEP                    | CEP 
   5391 | it03_mail                                | varchar(50)                              | e-mail                 | e-mail

```

# Exemplo

`select * from itbinome limit 1`

```sql

-[ RECORD 1 ]-+---------------------
it03_seq      | 500000
it03_guia     | 538415
it03_tipo     | T
it03_princ    | t
it03_nome     | MATTOS E MATTOS LTDA
it03_sexo     |  
it03_cpfcnpj  | 73987596000139
it03_endereco | 
it03_numero   | 0
it03_compl    | -
it03_cxpostal | 
it03_bairro   | 
it03_munic    | 
it03_uf       | 
it03_cep      | 
it03_mail     | 

```