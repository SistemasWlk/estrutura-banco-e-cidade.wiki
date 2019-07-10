# Estrutura

```sql

                Table "issqn.isscadsimples"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 q38_sequencial | integer |           | not null | 0
 q38_inscr      | integer |           | not null | 0
 q38_dtinicial  | date    |           |          | 
 q38_categoria  | integer |           |          | 0
Indexes:
    "isscadsimples_sequ_pk" PRIMARY KEY, btree (q38_sequencial)
    "isscadsimples_q38_inscr_fk" btree (q38_inscr)
Foreign-key constraints:
    "isscadsimples_inscr_fk" FOREIGN KEY (q38_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "isscadsimplesbaixa" CONSTRAINT "isscadsimplesbaixa_isscadsimples_fk" FOREIGN KEY (q39_isscadsimples) REFERENCES isscadsimples(q38_sequencial) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON isscadsimples FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |             descricao             | sigla |  dataincl  |              rotulo               
--------+------------------------------------------+-----------------------------------+-------+------------+-----------------------------------
   1821 | isscadsimples                            | cadastro de optantes pelo Simples | q38   | 2007-10-02 | Cadastro de Optantes pelo Simples

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao      |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------+---------------------
  10558 | q38_inscr                                | int4                                     | Número da Inscrição | Número da Inscrição
  10559 | q38_dtinicial                            | date                                     | Data Inicial        | Data Inicial
  10560 | q38_categoria                            | int4                                     | Categoria           | Categoria
  10557 | q38_sequencial                           | int4                                     | Código Sequencial   | Código Sequencial

```

# Exemplo

`select * from carface limit 1`

```sql

-[ RECORD 1 ]--+-----------
q38_sequencial | 1
q38_inscr      | 22
q38_dtinicial  | 2010-01-01
q38_categoria  | 1

```