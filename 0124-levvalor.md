# Estrutura

```sql

                      Table "fiscal.levvalor"
    Column     |       Type       | Collation | Nullable | Default 
---------------+------------------+-----------+----------+---------
 y63_sequencia | integer          |           | not null | 0
 y63_codlev    | integer          |           | not null | 0
 y63_ano       | integer          |           |          | 0
 y63_mes       | integer          |           |          | 0
 y63_dtvenc    | date             |           |          | 
 y63_bruto     | double precision |           |          | 0
 y63_aliquota  | double precision |           |          | 0
 y63_pago      | double precision |           |          | 0
 y63_saldo     | double precision |           |          | 0
 y63_histor    | text             |           |          | 
Indexes:
    "levvalor_sequ_pk" PRIMARY KEY, btree (y63_sequencia)
Foreign-key constraints:
    "levvalor_codlev_fk" FOREIGN KEY (y63_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "levantanotas" CONSTRAINT "levantanotas_sequencia_fk" FOREIGN KEY (y79_sequencia) REFERENCES levvalor(y63_sequencia) MATCH FULL DEFERRABLE
    TABLE "levret" CONSTRAINT "levret_sequencia_fk" FOREIGN KEY (y64_sequencia) REFERENCES levvalor(y63_sequencia) MATCH FULL DEFERRABLE
    TABLE "levretnome" CONSTRAINT "levretnome_sequencia_fk" FOREIGN KEY (y65_sequencia) REFERENCES levvalor(y63_sequencia) MATCH FULL DEFERRABLE
    TABLE "levvalorpgtos" CONSTRAINT "levvalorpgtos_sequencia_fk" FOREIGN KEY (y68_sequencia) REFERENCES levvalor(y63_sequencia) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |            descricao             |  dataincl  |  rotulo  
--------+------------------------------------------+----------------------------------+------------+----------
    713 | levvalor                                 | Valores Lançados no Levantamento | 2004-07-20 | levvalor

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |    rotulo     
--------+------------------------------------------+------------------------------------------+------------------------+---------------
   5028 | y63_codlev                               | int4                                     | Código do Levantamento | Levantamento
   5029 | y63_ano                                  | int4                                     | Ano do Valor           | Exercicio
   5030 | y63_mes                                  | int4                                     | Mês do Valor           | Competência
   5031 | y63_dtvenc                               | date                                     | Data de Vencimento     | Vencimento
   5032 | y63_bruto                                | float8                                   | Valor Bruto do Imposto | Valor Bruto
   5033 | y63_aliquota                             | float8                                   | Alíquota               | Alíquota(%)
   5035 | y63_pago                                 | float8                                   | Valor Pago             | Valor Pago
   5036 | y63_saldo                                | float8                                   | Saldo a Pagar          | Saldo a Pagar
   5037 | y63_histor                               | text                                     | Descrição do Valor     | Descrição
   5027 | y63_sequencia                            | int4                                     | Sequencial             | Sequencial

```

# Exemplo

`select * from levvalor limit 1`

```sql

-[ RECORD 1 ]-+-----------
y63_sequencia | 285
y63_codlev    | 26
y63_ano       | 2004
y63_mes       | 10
y63_dtvenc    | 2004-10-01
y63_bruto     | 168556.63
y63_aliquota  | 5
y63_pago      | 2496.96
y63_saldo     | 5930.87
y63_histor    | 

```