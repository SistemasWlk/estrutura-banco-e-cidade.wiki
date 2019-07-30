# Estrutura

```sql

           Table "configuracoes.db_usuacgm"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 id_usuario | integer |           | not null | 0
 cgmlogin   | integer |           | not null | 0
Indexes:
    "db_usuacgm_pkey" PRIMARY KEY, btree (id_usuario)
    "db_usuacgm_cgm_in" btree (cgmlogin)
Foreign-key constraints:
    "db_usuacgm_cgmlogin_fk" FOREIGN KEY (cgmlogin) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "db_usuacgm_usuario_fk" FOREIGN KEY (id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Triggers:
    tg_db_usuacgm_inc_alt AFTER INSERT OR UPDATE ON db_usuacgm FOR EACH ROW EXECUTE PROCEDURE fc_db_usuacgm_inc_alt()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                           descricao                           |  dataincl  |     rotulo      
--------+------------------------------------------+---------------------------------------------------------------+------------+-----------------
    640 | db_usuacgm                               | Cadastro dos usuários externos ou que podem acessar o dbpref. | 2004-06-12 | Usuário externo

```

## Campos

```sql

 codarq |                 nomearq                  |                           descricao                           |  dataincl  |     rotulo      
--------+------------------------------------------+---------------------------------------------------------------+------------+-----------------
    640 | db_usuacgm                               | Cadastro dos usuários externos ou que podem acessar o dbpref. | 2004-06-12 | Usuário externo

```

# Exemplo

`select * from db_usuacgm limit 1`

```sql

-[ RECORD 1 ]----
id_usuario | 9919
cgmlogin   | 2808

```