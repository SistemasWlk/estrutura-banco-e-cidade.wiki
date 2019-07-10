# Estrutura

```sql

                   Table "issqn.issbaseparalisacao"
          Column           |  Type   | Collation | Nullable | Default 
---------------------------+---------+-----------+----------+---------
 q140_sequencial           | integer |           | not null | 0
 q140_issbase              | integer |           | not null | 0
 q140_issmotivoparalisacao | integer |           | not null | 0
 q140_datainicio           | date    |           | not null | 
 q140_datafim              | date    |           |          | 
 q140_observacao           | text    |           |          | 
Indexes:
    "issbaseparalisacao_sequ_pk" PRIMARY KEY, btree (q140_sequencial)
    "issbaseparalisacao_q140_issbase_in" btree (q140_issbase)
    "issbaseparalisacao_q140_issmotivoparalisacao" btree (q140_issmotivoparalisacao)
Foreign-key constraints:
    "issbaseparalisacao_issbase_fk" FOREIGN KEY (q140_issbase) REFERENCES issbase(q02_inscr)
    "issbaseparalisacao_issmotivoparalisacao_fk" FOREIGN KEY (q140_issmotivoparalisacao) REFERENCES issmotivoparalisacao(q141_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao         | sigla |  dataincl  |   rotulo    
--------+------------------------------------------+--------------------------+-------+------------+-------------
   3621 | issbaseparalisacao                       | Cadastro de paralisações | q140  | 2013-07-23 | Paralisação

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                descricao                |        rotulo         
--------+------------------------------------------+------------------------------------------+-----------------------------------------+-----------------------
  20173 | q140_issbase                             | int4                                     | Inscrição Municipal da empresa.         | Inscrição
  20174 | q140_issmotivoparalisacao                | int4                                     | Código do motivo da paralisação         | Motivo da Paralisação
  20175 | q140_datainicio                          | date                                     | Data de inicio da paralisação.          | Data Inicial
  20176 | q140_datafim                             | date                                     | Data final da paralisação.              | Data Final
  20177 | q140_observacao                          | text                                     | Observação da paralisação.              | Observação
  20172 | q140_sequencial                          | int4                                     | Sequencial da tabela issbaseparalisacao | Sequencial

```

# Exemplo

`select * from issbaseparalisacao limit 1`

```sql

-[ RECORD 1 ]-------------+---------------------
q140_sequencial           | 1
q140_issbase              | 30493
q140_issmotivoparalisacao | 3
q140_datainicio           | 2015-05-12
q140_datafim              | 
q140_observacao           | PROCESSO PMM 7221/15

```