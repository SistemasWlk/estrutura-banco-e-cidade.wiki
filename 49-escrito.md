# Estrutura

```sql

                   Table "issqn.escrito"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 q10_inscr      | integer |           | not null | 0
 q10_numcgm     | integer |           | not null | 0
 q10_dtini      | date    |           |          | 
 q10_dtfim      | date    |           |          | 
 q10_sequencial | integer |           | not null | 
Indexes:
    "escrito_pkey" PRIMARY KEY, btree (q10_sequencial)
    "escrito_numcgm_in" btree (q10_numcgm)
Foreign-key constraints:
    "escrito_inscr_fk" FOREIGN KEY (q10_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
    "escrito_numcgm_fk" FOREIGN KEY (q10_numcgm) REFERENCES cadescrito(q86_numcgm) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON escrito FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao         | sigla |  dataincl  
--------+------------------------------------------+--------------------------+-------+------------
     58 | escrito                                  | escritorio por inscricao | q10   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |          descricao          |      rotulo       
--------+------------------------------------------+------------------------------------------+-----------------------------+-------------------
    308 | q10_inscr                                | int4                                     | inscricao                   | inscricao
    309 | q10_numcgm                               | int4                                     | CGM do escritório           | CGM do escritório
  14583 | q10_dtini                                | date                                     | Data Inicio de Cliente Novo | q10_dtini
  14584 | q10_dtfim                                | date                                     | Data Fim de Excliente       | q10_dtfim
  14588 | q10_sequencial                           | int4                                     | Sequencial                  | Sequencial

```

# Exemplo

`select * from escrito limit 1`

```sql

-[ RECORD 1 ]--+-------
q10_inscr      | 22
q10_numcgm     | 156537
q10_dtini      | 
q10_dtfim      | 
q10_sequencial | 1

```