# Estrutura

```sql

               Table "fiscal.procfiscalinscr"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 y103_sequencial | integer |           | not null | 0
 y103_inscr      | integer |           | not null | 0
 y103_procfiscal | integer |           | not null | 0
Indexes:
    "procfiscalinscr_sequ_pk" PRIMARY KEY, btree (y103_sequencial)
Foreign-key constraints:
    "procfiscalinscr_inscr_fk" FOREIGN KEY (y103_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
    "procfiscalinscr_procfiscal_fk" FOREIGN KEY (y103_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao    |  dataincl  |     rotulo      
--------+------------------------------------------+-----------------+------------+-----------------
   2093 | procfiscalinscr                          | procfiscalinscr | 2008-08-20 | procfiscalinscr

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                 |       rotulo        
--------+------------------------------------------+------------------------------------------+-------------------------------------------+---------------------
  12067 | y103_inscr                               | int4                                     | Inscricao Municipal no cadastro de alvará | Inscrição Municipal
  12068 | y103_procfiscal                          | int4                                     | Código sequencial                         | Processo Fiscal
  12066 | y103_sequencial                          | int4                                     | Código                                    | Código

```

# Exemplo

`select * from procfiscalinscr limit 1`

```sql
```