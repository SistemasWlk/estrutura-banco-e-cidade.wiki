# Estrutura

```sql

                                Table "issqn.ativid"
          Column          |          Type          | Collation | Nullable | Default 
--------------------------+------------------------+-----------+----------+---------
 q03_ativ                 | integer                |           | not null | 0
 q03_descr                | character varying(200) |           |          | 
 q03_atmemo               | text                   |           |          | 
 q03_limite               | date                   |           |          | 
 q03_horaini              | character(5)           |           |          | 
 q03_horafim              | character(5)           |           |          | 
 cod116                   | character varying(10)  |           |          | 
 q03_deducao              | boolean                |           |          | false
 q03_tributacao_municipio | boolean                |           |          | false
Indexes:
    "ativid_ativ_pk" PRIMARY KEY, btree (q03_ativ)
    "ativ_descr_in" btree (q03_descr)
Referenced by:
    TABLE "atinota" CONSTRAINT "atinota_ativ_fk" FOREIGN KEY (q14_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "atividcbo" CONSTRAINT "atividcbo_ativid_fk" FOREIGN KEY (q75_ativid) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "atividcnae" CONSTRAINT "atividcnae_ativid_fk" FOREIGN KEY (q74_ativid) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "ativtipo" CONSTRAINT "ativtipo_ativ_fk" FOREIGN KEY (q80_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "clasativ" CONSTRAINT "clasativ_ativ_fk" FOREIGN KEY (q82_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "issatividconfdocumento" CONSTRAINT "issatividconfdocumento_ativid_fk" FOREIGN KEY (q119_ativid) REFERENCES ativid(q03_ativ)
    TABLE "issgruposervicoativid" CONSTRAINT "issgruposervicoativid_ativid_fk" FOREIGN KEY (q127_ativid) REFERENCES ativid(q03_ativ)
    TABLE "saniatividade" CONSTRAINT "saniatividade_ativ_fk" FOREIGN KEY (y83_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "tabativ" CONSTRAINT "tabativ_ativ_fk" FOREIGN KEY (q07_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    TABLE "tabativportetipcalc" CONSTRAINT "tabativportetipcalc_ativid_fk" FOREIGN KEY (q143_ativid) REFERENCES ativid(q03_ativ)
    TABLE "plugins.tle_atividade_porte_calc" CONSTRAINT "tle_atividade_porte_calc_tle01_atividade_fk" FOREIGN KEY (tle01_atividade) REFERENCES ativid(q03_ativ) DEFERRABLE
    TABLE "plugins.tle_fator_risco_atividade" CONSTRAINT "tle_fator_risco_atividade_tle03_atividade_fk" FOREIGN KEY (tle03_atividade) REFERENCES ativid(q03_ativ) DEFERRABLE
    TABLE "viabilidade" CONSTRAINT "viabilidade_ativ_fk" FOREIGN KEY (q29_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao              | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------+-------+------------
     48 | ativid                                   | cadastro de atividades do issqn.\r +| q03   | 2003-08-21
        |                                          | toda inscricao tem suas atividades. |       | 

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                  descricao                                   |                 rotulo                  
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------------------------+-----------------------------------------
    243 | q03_ativ                                 | int4                                     | Codigo da atividade                                                          | Codigo da atividade
    244 | q03_descr                                | varchar(200)                             | descricao da atividade                                                       | Descricao
    245 | q03_atmemo                               | text                                     | observacoes referentes a atividade                                           | observacoes
   6853 | q03_limite                               | date                                     | Data Limite                                                                  | Data Limite
  12649 | q03_horaini                              | char(5)                                  | Hora Inicial                                                                 | Hora Inicial
  12650 | q03_horafim                              | char(5)                                  | Hora Final                                                                   | Hora Final
  20501 | q03_deducao                              | bool                                     | Campo que define se há dedução no valor da nota                              | Deduz Valor Nota
  20585 | q03_tributacao_municipio                 | bool                                     | Campo responsável pelo geração de guia segundo tributação fora do município. | Retenção p/ Prestação Fora do Município

```

# Exemplo

`select * from ativid limit 1`

```sql

-[ RECORD 1 ]------------+----------------------------------------------------------------------------------------
q03_ativ                 | 468939914
q03_descr                | COMÉRCIO ATACADISTA DE PEÇAS E ACESSÓRIO
q03_atmemo               | COMÉRCIO ATACADISTA DE PEÇAS E ACESSÓRIOS PARA APARELHOS ELETRODOMÉSTICOS E ELETRÔNICOS
q03_limite               | 
q03_horaini              |      
q03_horafim              |      
cod116                   | 00000
q03_deducao              | f
q03_tributacao_municipio | f

```