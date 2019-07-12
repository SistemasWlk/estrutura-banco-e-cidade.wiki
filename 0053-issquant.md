# Estrutura

```sql

                     Table "issqn.issquant"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 q30_anousu | integer          |           | not null | 0
 q30_inscr  | integer          |           | not null | 0
 q30_quant  | double precision |           |          | 0
 q30_mult   | double precision |           |          | 0
 q30_area   | double precision |           |          | 0
Indexes:
    "issquant_ae_insc_pk" PRIMARY KEY, btree (q30_anousu, q30_inscr)
Foreign-key constraints:
    "issquant_inscr_fk" FOREIGN KEY (q30_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON issquant FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                       descricao                                        | sigla |  dataincl  
--------+------------------------------------------+----------------------------------------------------------------------------------------+-------+------------
     47 | issquant                                 | quantidade utilizada para o calculo do issqn, juntamente com o multiplicador, por ano. | q30   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                         descricao                          |    rotulo     
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------+---------------
    285 | q30_anousu                               | int4                                     | ano                                                        | ano
    286 | q30_inscr                                | int4                                     | inscricao                                                  | inscricao
    287 | q30_quant                                | float8                                   | Informe nesse campo o número de funcionários da empresa.   | Empregados
    288 | q30_mult                                 | float8                                   | multiplicador utilizado para calculo                       | multiplicador
   7428 | q30_area                                 | float8                                   | Informe nesse campo a área do prédio ocupado pela empresa. | Area

```

# Exemplo

`select * from issquant limit 1`

```sql

-[ RECORD 1 ]-----
q30_anousu | 2011
q30_inscr  | 30096
q30_quant  | 1
q30_mult   | 1
q30_area   | 94

```