# Estrutura

```sql

            Table "arrecadacao.histocorrenciamatric"
       Column        |  Type   | Collation | Nullable | Default 
---------------------+---------+-----------+----------+---------
 ar25_sequencial     | integer |           | not null | 0
 ar25_matric         | integer |           |          | 0
 ar25_histocorrencia | integer |           |          | 0
Indexes:
    "histocorrenciamatric_sequ_pk" PRIMARY KEY, btree (ar25_sequencial)
    "histocorrenciamatric_histocorrencia_in" btree (ar25_histocorrencia)
    "histocorrenciamatric_iptubase_in" btree (ar25_matric)
Foreign-key constraints:
    "histocorrenciamatric_histocorrencia_fk" FOREIGN KEY (ar25_histocorrencia) REFERENCES histocorrencia(ar23_sequencial)
    "histocorrenciamatric_matric_fk" FOREIGN KEY (ar25_matric) REFERENCES iptubase(j01_matric)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |               descricao                | sigla |  dataincl  |        rotulo        
--------+------------------------------------------+----------------------------------------+-------+------------+----------------------
   2656 | histocorrenciamatric                     | Historico de ocorrencias por matricula | ar25  | 2009-12-02 | histocorrenciamatric

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                       descricao                                       |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------------------------------+---------------------
  15103 | ar25_sequencial                          | int4                                     | Código do histórico por matricula                                                     | Código Histórico 
  15104 | ar25_matric                              | int4                                     | Codigo da matrícula do imovel para identificar o proprietário de um determinado lote. | Matrícula do Imóvel
  15105 | ar25_histocorrencia                      | int4                                     | Código do historico de ocorrencia                                                     | Código Histórico

```

# Exemplo

`select * from histocorrenciamatric limit 1`

```sql

-[ RECORD 1 ]-------+-------
ar25_sequencial     | 1
ar25_matric         | 106985
ar25_histocorrencia | 1

```