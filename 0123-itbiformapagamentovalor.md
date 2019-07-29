# Estrutura

```sql

                      Table "itbi.itbiformapagamentovalor"
           Column           |       Type       | Collation | Nullable | Default 
----------------------------+------------------+-----------+----------+---------
 it26_sequencial            | integer          |           | not null | 0
 it26_itbitransacaoformapag | integer          |           | not null | 0
 it26_guia                  | integer          |           | not null | 0
 it26_valor                 | double precision |           |          | 0
Indexes:
    "itbiformapagamentovalor_sequ_pk" PRIMARY KEY, btree (it26_sequencial)
    "itbiformapagamentovalor_guia_in" btree (it26_guia)
    "itbiformapagamentovalor_transformpag_in" btree (it26_itbitransacaoformapag)
Foreign-key constraints:
    "itbiformapagamentovalor_guia_fk" FOREIGN KEY (it26_guia) REFERENCES itbi(it01_guia) DEFERRABLE
    "itbiformapagamentovalor_itbitransacaoformapag_fk" FOREIGN KEY (it26_itbitransacaoformapag) REFERENCES itbitransacaoformapag(it25_sequencial) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao        |  dataincl  |         rotulo          
--------+------------------------------------------+-------------------------+------------+-------------------------
   2363 | itbiformapagamentovalor                  | itbiformapagamentovalor | 2009-03-24 | itbiformapagamentovalor

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |         descricao         |          rotulo           
--------+------------------------------------------+------------------------------------------+---------------------------+---------------------------
  13513 | it26_itbitransacaoformapag               | int4                                     | Forma Pagamento Transação | Forma Pagamento Transação
  13514 | it26_guia                                | int4                                     | Guia                      | Guia
  13515 | it26_valor                               | float4                                   | Valor                     | Valor
  13512 | it26_sequencial                          | int4                                     | Sequencial                | Sequencial

```

# Exemplo

`select * from itbiformapagamentovalor limit 1`

```sql

-[ RECORD 1 ]--------------+-------
it26_sequencial            | 500000
it26_itbitransacaoformapag | 6
it26_guia                  | 538415
it26_valor                 | 200000

```