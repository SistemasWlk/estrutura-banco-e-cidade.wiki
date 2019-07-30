# Estrutura

```sql

                       Table "configuracoes.caddocumento"
        Column         |          Type          | Collation | Nullable | Default 
-----------------------+------------------------+-----------+----------+---------
 db44_sequencial       | integer                |           | not null | 0
 db44_descricao        | character varying(255) |           |          | 
 db44_cadtipodocumento | integer                |           |          | 
Indexes:
    "caddocumento_sequ_pk" PRIMARY KEY, btree (db44_sequencial)
Referenced by:
    TABLE "plugins.beneficiodocumentos" CONSTRAINT "beneficiodocumentos_fk" FOREIGN KEY (so10_documento) REFERENCES caddocumento(db44_sequencial) DEFERRABLE
    TABLE "plugins.documentoscidadao" CONSTRAINT "beneficiodocumentos_fk" FOREIGN KEY (so11_documentos) REFERENCES caddocumento(db44_sequencial) DEFERRABLE
    TABLE "caddocumentoatributo" CONSTRAINT "caddocumentoatributo_caddocumento_fk" FOREIGN KEY (db45_caddocumento) REFERENCES caddocumento(db44_sequencial)
    TABLE "issalvaradocumento" CONSTRAINT "issalvaradocumento_caddocumento_fk" FOREIGN KEY (q122_caddocumento) REFERENCES caddocumento(db44_sequencial)
    TABLE "issatividconfdocumento" CONSTRAINT "issatividconfdocumento_caddocumento_fk" FOREIGN KEY (q119_caddocumento) REFERENCES caddocumento(db44_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao        |  dataincl  |   rotulo   
--------+------------------------------------------+-------------------------+------------+------------
   2749 | caddocumento                             | cadastro de documentos. | 2010-06-16 | Documentos

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                   |      rotulo       
--------+------------------------------------------+------------------------------------------+-----------------------------------------------+-------------------
  15676 | db44_sequencial                          | int4                                     | Sequencial.                                   | Código Documento
  15677 | db44_descricao                           | varchar(255)                             | Descrição.                                    | Descrição
  18323 | db44_cadtipodocumento                    | int4                                     | Tipo do Cadastro ao qual o Documento pertence | Tipo do Documento

```

# Exemplo

`select * from caddocumento limit 1`

```sql

-[ RECORD 1 ]---------+--------------------
db44_sequencial       | 4
db44_descricao        | AUTORIZACAO DA ANAC
db44_cadtipodocumento | 2

```