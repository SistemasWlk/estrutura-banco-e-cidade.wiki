# Estrutura

```sql

                        Table "issqn.issporte"
    Column    |         Type          | Collation | Nullable | Default 
--------------+-----------------------+-----------+----------+---------
 q40_codporte | bigint                |           | not null | 0
 q40_descr    | character varying(40) |           |          | 
 q40_fisica   | boolean               |           |          | false
Indexes:
    "issporte_codp_pk" PRIMARY KEY, btree (q40_codporte)
Referenced by:
    TABLE "dbprefempresa" CONSTRAINT "dbprefempresa_issporte_fk" FOREIGN KEY (q55_issporte) REFERENCES issporte(q40_codporte) MATCH FULL DEFERRABLE
    TABLE "issbaseporte" CONSTRAINT "issbaseporte_codporte_fk" FOREIGN KEY (q45_codporte) REFERENCES issporte(q40_codporte) MATCH FULL DEFERRABLE
    TABLE "issportetipo" CONSTRAINT "issportetipo_codporte_fk" FOREIGN KEY (q41_codporte) REFERENCES issporte(q40_codporte) MATCH FULL DEFERRABLE
    TABLE "tabativportetipcalc" CONSTRAINT "tabativportetipcalc_issporte_fk" FOREIGN KEY (q143_issporte) REFERENCES issporte(q40_codporte)
    TABLE "plugins.tle_atividade_porte_calc" CONSTRAINT "tle_atividade_porte_calc_tle01_porte_fk" FOREIGN KEY (tle01_porte) REFERENCES issporte(q40_codporte) DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao | sigla |  dataincl  | rotulo 
--------+------------------------------------------+-----------+-------+------------+--------
   1047 | issporte                                 | Portes    | q40   | 2005-03-11 | Portes

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao      |       rotulo       
--------+------------------------------------------+------------------------------------------+--------------------+--------------------
   6391 | q40_codporte                             | int8                                     | codígo do porte    | Cod. Porte
   6392 | q40_descr                                | varchar(40)                              | Descrição do Porte | Descrição do Porte
   6494 | q40_fisica                               | bool                                     | Tipo de pessoa     | Pessoa

```

# Exemplo

`select * from issporte limit 1`

```sql

-[ RECORD 1 ]+---------
q40_codporte | 14
q40_descr    | AUTONOMO
q40_fisica   | t

```