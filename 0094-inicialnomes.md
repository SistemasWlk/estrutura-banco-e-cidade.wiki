# Estrutura

```sql

             Table "juridico.inicialnomes"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 v58_inicial | integer |           | not null | 0
 v58_numcgm  | integer |           | not null | 0
Indexes:
    "inicialnomes_inic_numc_pk" PRIMARY KEY, btree (v58_inicial, v58_numcgm)
Foreign-key constraints:
    "inicialnomes_inicial_fk" FOREIGN KEY (v58_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
    "inicialnomes_numcgm_fk" FOREIGN KEY (v58_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |     descricao      | sigla |  dataincl  |       rotulo       
--------+------------------------------------------+--------------------+-------+------------+--------------------
    612 | inicialnomes                             | Nomes das iniciais | v58   | 2004-05-10 | Nomes das iniciais

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                     descricao                                     |     rotulo     
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------+----------------
   4658 | v58_inicial                              | int4                                     | Código da Inicial gerada para as certidões                                        | Inicial Numero
   4659 | v58_numcgm                               | int4                                     | Numero de Identificação do Contribuinte ou Empresa no Cadastro geral do Município | Numcgm

```

# Exemplo

`select * from inicialnomes limit 1`

```sql

-[ RECORD 1 ]------
v58_inicial | 1
v58_numcgm  | 84830

```