# Estrutura

```sql

                 Table "issqn.cadescrito"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 q86_numcgm     | integer |           | not null | 0
 q86_datalimite | date    |           |          | 
Indexes:
    "cadescrito_numc_pk" PRIMARY KEY, btree (q86_numcgm)
Foreign-key constraints:
    "cadescrito_numcgm_fk" FOREIGN KEY (q86_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "cadescritoresp" CONSTRAINT "cadescritoresp_cadescrito_fk" FOREIGN KEY (q84_cadescrito) REFERENCES cadescrito(q86_numcgm)
    TABLE "escrito" CONSTRAINT "escrito_numcgm_fk" FOREIGN KEY (q10_numcgm) REFERENCES cadescrito(q86_numcgm) MATCH FULL DEFERRABLE
    TABLE "isssimulacalculo" CONSTRAINT "isssimulacalculo_cadescrito_fk" FOREIGN KEY (q130_cadescrito) REFERENCES cadescrito(q86_numcgm)
    TABLE "viabilidade" CONSTRAINT "viabilidade_escrito_fk" FOREIGN KEY (q29_escrito) REFERENCES cadescrito(q86_numcgm) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                descricao                 | sigla |  dataincl  |        rotulo        
--------+------------------------------------------+------------------------------------------+-------+------------+----------------------
     52 | cadescrito                               | cadastro de escritorios de contabilidade | q86   | 2003-08-21 | Escritório Contábil 

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                             descricao                              |       rotulo        
--------+------------------------------------------+------------------------------------------+--------------------------------------------------------------------+---------------------
    303 | q86_numcgm                               | int4                                     | CGM do Escritório Contábil                                         | Escritório Contábil
  18282 | q86_datalimite                           | date                                     | Data de encerremento das atividades do escritóriode contabilidade. | Data Limite

```

# Exemplo

`select * from cadescrito limit 1`

```sql

-[ RECORD 1 ]--+-------
q86_numcgm     | 156524
q86_datalimite | 

```