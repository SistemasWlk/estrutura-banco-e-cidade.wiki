# Estrutura

```sql

              Table "juridico.inicialcert"
    Column    |  Type   | Collation | Nullable | Default 
--------------+---------+-----------+----------+---------
 v51_inicial  | integer |           | not null | 0
 v51_certidao | integer |           | not null | 0
Indexes:
    "inicialcert_cert_inic_pk" PRIMARY KEY, btree (v51_certidao, v51_inicial)
    "inicialcert_inicial_in" btree (v51_inicial)
Foreign-key constraints:
    "inicialcert_inicial_fk" FOREIGN KEY (v51_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE
Triggers:
    tg_inicialcert_inc AFTER INSERT ON inicialcert FOR EACH ROW EXECUTE PROCEDURE fc_inicialcert_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |         descricao         | sigla |  dataincl  |      rotulo      
--------+------------------------------------------+---------------------------+-------+------------+------------------
    111 | inicialcert                              | certidoes de cada inicial | v51   | 2005-05-25 | Inicial Certidão

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |         descricao         |     rotulo     
--------+------------------------------------------+------------------------------------------+---------------------------+----------------
   2567 | v51_inicial                              | int4                                     | Número da inicial gerada  | Inicial Numero
    575 | v51_certidao                             | int4                                     | Código da Certidão gerada | Certidão

```

# Exemplo

`select * from inicialcert limit 1`

```sql

-[ RECORD 1 ]+-----
v51_inicial  | 1
v51_certidao | 6218

```