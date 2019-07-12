# Estrutura

```sql

                   Table "cadastro.iptucalv"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 j21_anousu | integer          |           |          | 0
 j21_matric | integer          |           |          | 0
 j21_receit | integer          |           |          | 0
 j21_valor  | double precision |           |          | 0
 j21_quant  | double precision |           |          | 0
 j21_codhis | bigint           |           | not null | 0
Indexes:
    "iptucalv_ano_matric_rec_in" btree (j21_anousu, j21_matric, j21_receit)
Foreign-key constraints:
    "iptucalv_codhis_fk" FOREIGN KEY (j21_codhis) REFERENCES iptucalh(j17_codhis) MATCH FULL DEFERRABLE
    "iptucalv_matric_fk" FOREIGN KEY (j21_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    "iptucalv_receit_fk" FOREIGN KEY (j21_receit) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                              descricao                              | sigla |  dataincl  
--------+------------------------------------------+---------------------------------------------------------------------+-------+------------
    119 | iptucalv                                 | Calculo dos valores gerados para o imóvel, ex: iptu, taca lixo, ... | j21   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                descricao                |       rotulo        
--------+------------------------------------------+------------------------------------------+-----------------------------------------+---------------------
    653 | j21_anousu                               | int4                                     | Exercicio do calculo dos valores        | Exercicio
    654 | j21_matric                               | int4                                     | matricula do imovel do arquivo iptubase | Matricula
    655 | j21_receit                               | int4                                     | Código da receita do tabrec             | Receita
    656 | j21_valor                                | float8                                   | Valor do débito                         | Valor
   6837 | j21_quant                                | float8                                   | Quantidade                              | Quantidade
   6836 | j21_codhis                               | int8                                     | Código do histórico de cálculo do IPTU  | Código do histórico

```

# Exemplo

`select * from iptucalv limit 1`

```sql

-[ RECORD 1 ]-----
j21_anousu | 2001
j21_matric | 1
j21_receit | 105
j21_valor  | 33.38
j21_quant  | 1
j21_codhis | 1

```