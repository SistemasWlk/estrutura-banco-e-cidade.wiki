# Estrutura

```sql

                 Table "divida.certid"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 v13_certid | integer |           | not null | 0
 v13_dtemis | date    |           |          | 
 v13_memo   | oid     |           |          | 
 v13_login  | integer |           |          | 
 v13_instit | integer |           | not null | 
Indexes:
    "certid_cert_pk" PRIMARY KEY, btree (v13_certid)
    "certid_dtemis_in" btree (v13_dtemis)
    "certid_instit_in" btree (v13_instit)
    "certid_login_id" btree (v13_login)
Foreign-key constraints:
    "certid_instit_fk" FOREIGN KEY (v13_instit) REFERENCES db_config(codigo) DEFERRABLE
    "certid_login_fk" FOREIGN KEY (v13_login) REFERENCES db_usuarios(id_usuario)
Referenced by:
    TABLE "certdiv" CONSTRAINT "certdiv_certid_fk" FOREIGN KEY (v14_certid) REFERENCES certid(v13_certid) MATCH FULL DEFERRABLE
    TABLE "certidmassa" CONSTRAINT "certidmassa_certid_fk" FOREIGN KEY (v13_certid) REFERENCES certid(v13_certid) MATCH FULL DEFERRABLE
    TABLE "certter" CONSTRAINT "certter_certid_fk" FOREIGN KEY (v14_certid) REFERENCES certid(v13_certid) MATCH FULL DEFERRABLE
    TABLE "desmembramentoinicialhistorico" CONSTRAINT "desmembramentoinicialhistorico_v37_cda" FOREIGN KEY (v37_cda) REFERENCES certid(v13_certid)
    TABLE "desmembramentoinicialhistorico" CONSTRAINT "desmembramentoinicialhistorico_v37_cda_old" FOREIGN KEY (v37_cda_old) REFERENCES certid(v13_certid)
    TABLE "listacda" CONSTRAINT "listacda_certid_fk" FOREIGN KEY (v81_certid) REFERENCES certid(v13_certid)
Triggers:
    tg_certid_inc BEFORE INSERT ON certid FOR EACH ROW EXECUTE PROCEDURE fc_certid_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao | sigla |  dataincl  
--------+------------------------------------------+-----------+-------+------------
    100 | certid                                   | certidoes | v13   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao       |      rotulo       
--------+------------------------------------------+------------------------------------------+-----------------------+-------------------
    527 | v13_certid                               | int4                                     | Certidão              | Certidão
    528 | v13_dtemis                               | date                                     | Data de Emissão       | Data de Emissão
    529 | v13_memo                                 | oid                                      | texto da certidao     | texto da certidao
    530 | v13_login                                | int4                                     | login do usuario      | login do usuario
  10576 | v13_instit                               | int4                                     | Código da Instituição | Cod. Instituição

```

# Exemplo

`select * from certid limit 1`

```sql

-[ RECORD 1 ]----------
v13_certid | 2136053
v13_dtemis | 2013-04-18
v13_memo   | 263
v13_login  | 263
v13_instit | 1

```