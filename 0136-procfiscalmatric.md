# Estrutura

```sql

              Table "fiscal.procfiscalmatric"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 y102_sequencial | integer |           | not null | 0
 y102_procfiscal | integer |           | not null | 0
 y102_matric     | integer |           | not null | 0
Indexes:
    "procfiscalmatric_sequ_pk" PRIMARY KEY, btree (y102_sequencial)
Foreign-key constraints:
    "procfiscalmatric_matric_fk" FOREIGN KEY (y102_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    "procfiscalmatric_procfiscal_fk" FOREIGN KEY (y102_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao     |  dataincl  |      rotulo      
--------+------------------------------------------+------------------+------------+------------------
   2091 | procfiscalmatric                         | procfiscalmatric | 2008-08-20 | procfiscalmatric

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                       descricao                                       |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------------------------------+---------------------
  12061 | y102_procfiscal                          | int4                                     | Código sequencial                                                                     | Processo Fiscal
  12062 | y102_matric                              | int4                                     | Codigo da matrícula do imovel para identificar o proprietário de um determinado lote. | Matrícula do Imóvel
  12060 | y102_sequencial                          | int4                                     | Codigo                                                                                | Codigo

```

# Exemplo

`select * from cgm limit 1`

```sql
```