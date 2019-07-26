# Estrutura

```sql

                Table "fiscal.aidofproc"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 y02_codigo  | integer |           | not null | 0
 y02_aidof   | integer |           | not null | 0
 y02_codproc | integer |           | not null | 0
Indexes:
    "aidofproc_codi_pk" PRIMARY KEY, btree (y02_codigo)
Foreign-key constraints:
    "aidofproc_aidof_fk" FOREIGN KEY (y02_aidof) REFERENCES aidof(y08_codigo) MATCH FULL DEFERRABLE
    "aidofproc_codproc_fk" FOREIGN KEY (y02_codproc) REFERENCES protprocesso(p58_codproc) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                   descricao                    |  dataincl  |                     rotulo                     
--------+------------------------------------------+------------------------------------------------+------------+------------------------------------------------
   1566 | aidofproc                                | Processos de protocolo para liberação de aidof | 2006-07-08 | Processos de protocolo para liberação de aidof

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |           descricao           |       rotulo       
--------+------------------------------------------+------------------------------------------+-------------------------------+--------------------
   9152 | y02_aidof                                | int4                                     | Código aidof                  | Código aidof
   9153 | y02_codproc                              | int4                                     | Código do processo            | Código do processo
   9151 | y02_codigo                               | int4                                     | Código Sequencial do registro | Cod. Sequencial

```

# Exemplo

`select * from aidofproc limit 1`

```sql
```