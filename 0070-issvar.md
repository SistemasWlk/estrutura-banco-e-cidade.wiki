# Estrutura

```sql

                      Table "issqn.issvar"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 q05_codigo | bigint           |           | not null | 0
 q05_numpre | integer          |           |          | 0
 q05_numpar | integer          |           |          | 0
 q05_valor  | double precision |           |          | 0
 q05_ano    | integer          |           |          | 0
 q05_mes    | integer          |           |          | 0
 q05_histor | text             |           |          | 
 q05_aliq   | double precision |           |          | 0
 q05_bruto  | double precision |           |          | 0
 q05_vlrinf | double precision |           |          | 0
Indexes:
    "issvar_codi_pk" PRIMARY KEY, btree (q05_codigo)
    "issvar_ano_mes_in" btree (q05_ano, q05_mes)
    "issvar_numpre_numpar_in" btree (q05_numpre, q05_numpar)
Referenced by:
    TABLE "issarqsimplesregissvar" CONSTRAINT "issarqsimplesregissvar_issvar_fk" FOREIGN KEY (q68_issvar) REFERENCES issvar(q05_codigo) MATCH FULL DEFERRABLE
    TABLE "issarquivoretencaoregistroissvar" CONSTRAINT "issarquivoretencaoregistroissvar_issvar_fk" FOREIGN KEY (q146_issvar) REFERENCES issvar(q05_codigo)
    TABLE "issvardiv" CONSTRAINT "issvardiv_issvar_fk" FOREIGN KEY (q19_issvar) REFERENCES issvar(q05_codigo) MATCH FULL DEFERRABLE
    TABLE "issvarlev" CONSTRAINT "issvarlev_codigo_fk" FOREIGN KEY (q18_codigo) REFERENCES issvar(q05_codigo) MATCH FULL DEFERRABLE
    TABLE "issvarnotas" CONSTRAINT "issvarnotas_codigo_fk" FOREIGN KEY (q06_codigo) REFERENCES issvar(q05_codigo) MATCH FULL DEFERRABLE
Triggers:
    tg_arrecad_informacaodebito AFTER INSERT OR UPDATE ON issvar FOR EACH ROW EXECUTE PROCEDURE fc_arrecad_informacaodebito()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                 descricao                  | sigla |  dataincl  
--------+------------------------------------------+--------------------------------------------+-------+------------
     63 | issvar                                   | informacoes sobre issqn variavel, por mes. | q05   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                 |       rotulo       
--------+------------------------------------------+------------------------------------------+-------------------------------------------+--------------------
    326 | q05_numpre                               | int4                                     | numpre                                    | numpre
    327 | q05_numpar                               | int4                                     | numero da parcela                         | Parcela
    328 | q05_valor                                | float8                                   | valor                                     | valor
    329 | q05_ano                                  | int4                                     | ano                                       | ano
    330 | q05_mes                                  | int4                                     | mes                                       | mes
    331 | q05_histor                               | text                                     | historico                                 | historico
    332 | q05_aliq                                 | float8                                   | aliquota                                  | aliquota
    333 | q05_bruto                                | float8                                   | valor bruto                               | valor bruto
    334 | q05_vlrinf                               | float8                                   | valor informado pelo contribuinte         | valor contribuinte
   4851 | q05_codigo                               | int8                                     | Código sequencial da arrecadacao de issqn | Código

```

# Exemplo

`select * from issvar limit 1`

```sql

-[ RECORD 1 ]-----------------------------------------------------------------------------------------------
q05_codigo | 15
q05_numpre | 1557235
q05_numpar | 12
q05_valor  | 7.4
q05_ano    | 2008
q05_mes    | 12
q05_histor | Simples Nacional - numero remessa serpro: 015350 - identificador guia serpro: 01071035000269126
q05_aliq   | 0
q05_bruto  | 0
q05_vlrinf | 0

```