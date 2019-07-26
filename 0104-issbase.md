# Estrutura

```sql

                        Table "issqn.issbase"
   Column    |         Type          | Collation | Nullable | Default 
-------------+-----------------------+-----------+----------+---------
 q02_inscr   | integer               |           | not null | 0
 q02_numcgm  | integer               |           | not null | 0
 q02_memo    | text                  |           |          | 
 q02_tiplic  | character varying(2)  |           |          | 
 q02_regjuc  | character varying(50) |           |          | 
 q02_inscmu  | character varying(14) |           |          | 
 q02_obs     | text                  |           |          | 
 q02_dtcada  | date                  |           |          | 
 q02_dtinic  | date                  |           |          | 
 q02_dtbaix  | date                  |           |          | 
 q02_capit   | double precision      |           |          | 0
 q02_cep     | character(8)          |           |          | 
 q02_dtjunta | date                  |           |          | 
 q02_ultalt  | date                  |           |          | 
 q02_dtalt   | date                  |           |          | 
Indexes:
    "issbase_insc_pk" PRIMARY KEY, btree (q02_inscr)
    "issbase_numcgm_in" btree (q02_numcgm)
Foreign-key constraints:
    "issbase_numcgm_fk" FOREIGN KEY (q02_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao              |  dataincl  |       rotulo        
--------+------------------------------------------+-------------------------------------+------------+---------------------
     41 | issbase                                  | informacoes das inscricoes do issqn | 2007-08-17 | Cadastro de Alvarás

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                       descricao                                                                        |          rotulo          
--------+------------------------------------------+------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------
    203 | q02_inscr                                | int4                                     | Inscricao Municipal no cadastro de alvará                                                                                                              | Inscrição Municipal
    204 | q02_numcgm                               | int4                                     | Numero do CGM para interligacao do cadastro do issqn com o cadastro geral do municipio                                                                 | Numero do CGM
    212 | q02_memo                                 | text                                     | Espaco para texto referente a inscricao para utilizacao na impressao do alvara                                                                         | Texto do Alvará
    209 | q02_tiplic                               | varchar(2)                               | Tipo de licenca da inscricao                                                                                                                           | Tipo de Licenca
    210 | q02_regjuc                               | varchar(50)                              | Registro na Junta Comercial da inscricao                                                                                                               | Reg. Junta
    208 | q02_inscmu                               | varchar(14)                              | Referência Anterior da Inscrição Municipal                                                                                                             | Inscrição Anterior
    207 | q02_obs                                  | text                                     | Observacoes gerais sobre a inscricao                                                                                                                   | Observações
    211 | q02_dtcada                               | date                                     | dia em que a inscricao foi cadastrada                                                                                                                  | Data de Cadastramento
    213 | q02_dtinic                               | date                                     | data em que a primeira atividade daquela inscricao foi lancada. Nao é utilizada para fins de calculo, da data para calculo é a da atividade lancada.   | Dt. Inicio
    214 | q02_dtbaix                               | date                                     | Caso todas as atividades desta inscricoes sejam baixadas, a data da ultima baixa é colocada aqui, para facilitar na geracao de relatorios e consultas. | Data da Baixa
    206 | q02_capit                                | float8                                   | Capital social da empresa                                                                                                                              | Capital Social
   2485 | q02_cep                                  | char(8)                                  | CEP                                                                                                                                                    | CEP
   6141 | q02_dtjunta                              | date                                     | Data da junta comercial                                                                                                                                | Data da junta comercial
   6142 | q02_ultalt                               | date                                     | Ultima alteracao                                                                                                                                       | Ultima alteracao
   6303 | q02_dtalt                                | date                                     | Data da última alteração                                                                                                                               | Data da última alteração

```

# Exemplo

'select * from issbase limit 1;'

```sql

-[ RECORD 1 ]-----------
q02_inscr   | 40026
q02_numcgm  | 141858
q02_memo    | 
q02_tiplic  | 5
q02_regjuc  | 
q02_inscmu  | AM0000027
q02_obs     | 
q02_dtcada  | 2011-04-06
q02_dtinic  | 2010-10-08
q02_dtbaix  | 
q02_capit   | 0
q02_cep     | 
q02_dtjunta | 
q02_ultalt  | 
q02_dtalt   | 

```