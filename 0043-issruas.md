# Estrutura

```sql

                        Table "issqn.issruas"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 q02_inscr  | integer               |           | not null | 0
 j14_codigo | integer               |           | not null | 0
 q02_numero | integer               |           |          | 
 q02_compl  | character varying(40) |           |          | 
 q02_cxpost | character(20)         |           |          | 
 z01_cep    | character varying(8)  |           |          | 
Indexes:
    "issruas_insc_pk" PRIMARY KEY, btree (q02_inscr)
Foreign-key constraints:
    "issruas_codigo_fk" FOREIGN KEY (j14_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON issruas FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao     | sigla |  dataincl  
--------+------------------------------------------+------------------+-------+------------
     43 | issruas                                  | rua da inscricao | q12   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                  |       rotulo        
--------+------------------------------------------+------------------------------------------+--------------------------------------------+---------------------
    203 | q02_inscr                                | int4                                     | Inscricao Municipal no cadastro de alvará  | Inscrição Municipal
     53 | j14_codigo                               | int4                                     | código do logradouro cadastrado no sistema | cód. Logradouro
    279 | q02_numero                               | int4                                     | numero do estabelecimento                  | numero
    280 | q02_compl                                | varchar(40)                              | complemento do numero                      | compl.
   2361 | q02_cxpost                               | char(20)                                 | caixa postal                               | caixa postal
    221 | z01_cep                                  | varchar(8)                               | CEP                                        | CEP

```

# Exemplo

`select * from issruas limit 1`

```sql

-[ RECORD 1 ]--------------------
q02_inscr  | 50317
j14_codigo | 1906
q02_numero | 0
q02_compl  | QD 163 LT 20
q02_cxpost |                     
z01_cep    | 24900000

```