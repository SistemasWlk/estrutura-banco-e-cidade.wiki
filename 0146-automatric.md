# Estrutura

```sql

               Table "fiscal.automatric"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 y53_codauto | integer |           | not null | 0
 y53_matric  | integer |           | not null | 0
Indexes:
    "automatric_coda_pk" PRIMARY KEY, btree (y53_codauto)
Foreign-key constraints:
    "automatric_codauto_fk" FOREIGN KEY (y53_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "automatric_matric_fk" FOREIGN KEY (y53_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                             descricao                              |  dataincl  |   rotulo   
--------+------------------------------------------+--------------------------------------------------------------------+------------+------------
    703 | automatric                               | Número da matrícula do imóvel para o qual o débito vai ser lançado | 2004-07-19 | automatric

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                               descricao                                               |           rotulo           
--------+------------------------------------------+------------------------------------------+-------------------------------------------------------------------------------------------------------+----------------------------
   4999 | y53_codauto                              | int4                                     | Código do Auto de Infração                                                                            | Código do Auto de Infração
   5000 | y53_matric                               | int4                                     | Codigo da matricula do imovel para identificar o proprietario ou proprietarios de um determinado lote | Inscrição Imóvel

```

# Exemplo

`select * from automatric limit 1`

```sql

-[ RECORD 1 ]-----
y53_codauto | 22
y53_matric  | 3196

```