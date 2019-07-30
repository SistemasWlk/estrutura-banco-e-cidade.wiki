# Estrutura

```sql

                Table "fiscal.procfiscalcgm"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 y101_sequencial | integer |           | not null | 0
 y101_numcgm     | integer |           | not null | 0
 y101_procfiscal | integer |           | not null | 0
Indexes:
    "procfiscalcgm_sequ_pk" PRIMARY KEY, btree (y101_sequencial)
Foreign-key constraints:
    "procfiscalcgm_numcgm_fk" FOREIGN KEY (y101_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "procfiscalcgm_procfiscal_fk" FOREIGN KEY (y101_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao   |  dataincl  |    rotulo     
--------+------------------------------------------+---------------+------------+---------------
   2090 | procfiscalcgm                            | procfiscalcgm | 2008-08-20 | procfiscalcgm

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                     descricao                                     |     rotulo      
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------+-----------------
  12058 | y101_numcgm                              | int4                                     | Numero de Identificação do Contribuinte ou Empresa no Cadastro geral do Município | Numcgm
  12059 | y101_procfiscal                          | int4                                     | Código sequencial                                                                 | Processo Fiscal
  12057 | y101_sequencial                          | int4                                     | codigo                                                                            | Codigo

```

# Exemplo

`select * from procfiscalcgm limit 1`

```sql
```