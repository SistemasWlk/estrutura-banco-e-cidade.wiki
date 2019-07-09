# Estrutura

```sql

                  Table "cadastro.promitente"
    Column     |     Type     | Collation | Nullable | Default 
---------------+--------------+-----------+----------+---------
 j41_matric    | integer      |           | not null | 0
 j41_numcgm    | integer      |           | not null | 0
 j41_tipopro   | boolean      |           |          | false
 j41_promitipo | character(1) |           |          | 
Indexes:
    "promitente_matr_numc_pk" PRIMARY KEY, btree (j41_matric, j41_numcgm)
Foreign-key constraints:
    "promitente_matric_fk" FOREIGN KEY (j41_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    "promitente_numcgm_fk" FOREIGN KEY (j41_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
Triggers:
    tg_promitente_numcgm_alt AFTER UPDATE ON promitente FOR EACH ROW EXECUTE PROCEDURE fc_promitente_numcgm_inc()
    tg_promitente_numcgm_exc AFTER DELETE ON promitente FOR EACH ROW EXECUTE PROCEDURE fc_promitente_numcgm_exc()
    tg_promitente_numcgm_inc AFTER INSERT ON promitente FOR EACH ROW EXECUTE PROCEDURE fc_promitente_numcgm_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                                                         descricao                                                                          | sigla |  dataincl  | rotulo 
--------+------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+-------+------------+--------
     33 | promitente                               | Cadastro dos promitente compradores. Identificacao dos contribuintes que compram imoveis financiados e so averbam em seu nome apos o termino do pagamento. | j41   | 2003-01-01 | 

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                  descricao                   |       rotulo       
--------+------------------------------------------+------------------------------------------+----------------------------------------------+--------------------
    168 | j41_matric                               | int4                                     | Matricula do imovel                          | Matricula
    169 | j41_numcgm                               | int4                                     | Numero do constribuinte no CGM               | Numcgm
   2363 | j41_tipopro                              | bool                                     | Tipo do promitente, principal ou secundario. | Responsável
   2531 | j41_promitipo                            | char(1)                                  | C- com contrato\r                           +| Tipo do promitente
        |                                          |                                          | S- Sem contrato                              | 

```

# Exemplo

`select * from promitente limit 1`

```sql

```