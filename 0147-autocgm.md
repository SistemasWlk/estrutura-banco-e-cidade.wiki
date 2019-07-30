# Estrutura

```sql

                 Table "fiscal.autocgm"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 y54_codauto | integer |           | not null | 0
 y54_numcgm  | integer |           | not null | 0
Indexes:
    "autocgm_coda_pk" PRIMARY KEY, btree (y54_codauto)
Foreign-key constraints:
    "autocgm_codauto_fk" FOREIGN KEY (y54_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "autocgm_numcgm_fk" FOREIGN KEY (y54_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                           descricao                                           |  dataincl  | rotulo  
--------+------------------------------------------+-----------------------------------------------------------------------------------------------+------------+---------
    704 | autocgm                                  | Número do CGM do auto de infração, caso não tenha matrícula, inscrição ou código do sanitário | 2004-07-19 | autocgm

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                     descricao                                     |           rotulo           
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------+----------------------------
   5001 | y54_codauto                              | int4                                     | Código do Auto de Infração                                                        | Código do Auto de Infração
   5002 | y54_numcgm                               | int4                                     | Numero de Identificação do Contribuinte ou Empresa no Cadastro geral do Município | Numcgm

```

# Exemplo

`select * from cgm limit 1`

```sql

-[ RECORD 1 ]-------
y54_codauto | 4
y54_numcgm  | 125234

```