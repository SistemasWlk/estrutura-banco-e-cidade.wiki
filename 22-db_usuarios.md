# Estrutura

```sql

                    Table "configuracoes.db_usuarios"
    Column     |          Type          | Collation | Nullable | Default 
---------------+------------------------+-----------+----------+---------
 id_usuario    | integer                |           | not null | 0
 nome          | character varying(60)  |           |          | 
 login         | character varying(20)  |           | not null | 
 senha         | character varying(40)  |           | not null | 
 usuarioativo  | integer                |           |          | 1
 email         | character varying(200) |           |          | 
 usuext        | integer                |           |          | 0
 administrador | integer                |           |          | 
 datatoken     | date                   |           | not null | 
 dataexpira    | date                   |           |          | 
Indexes:
    "db_usuarios_usua_pk" PRIMARY KEY, btree (id_usuario)
    "db_usuarios_login_un" UNIQUE, btree (login)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao       |  dataincl  
--------+------------------------------------------+----------------------+------------
    109 | db_usuarios                              | cadastro de usuarios | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                   descricao                                   |          rotulo          
--------+------------------------------------------+------------------------------------------+-------------------------------------------------------------------------------+--------------------------
  20639 | datatoken                                | date                                     | Data da criação do token enviado para o e-mail do usuário                     | Data de Criação do token
  21606 | dataexpira                               | date                                     | Data de expiração do usuário                                                  | Data de Expiração
    568 | id_usuario                               | int4                                     | Código do Usuário                                                             | Código do Usuário
    570 | nome                                     | varchar(40)                              | nome do usuario                                                               | Nome do Usuário
    571 | login                                    | varchar(20)                              | Login do Usuário                                                              | Login do Usuário
    572 | senha                                    | varchar(20)                              | senha                                                                         | senha
    573 | usuarioativo                             | char(1)                                  | Tipos de situação 0 - Inativo 1 - Ativo 2 - Bloqueado 3 - Aguardando ativação | Situação
    574 | email                                    | varchar(200)                             | email                                                                         | email
   3598 | usuext                                   | int4                                     | Define se usuário poderá acessar o dbportal pela internet.                    | Utiliza DBPortal
  12093 | administrador                            | int4                                     | Administrador                                                                 | Administrador

```

# Exemplo

`select * from db_usuarios limit 1`

```sql

-[ RECORD 1 ]-+-----------------------------------------
id_usuario    | 1039
nome          | MARCOS AURELIO RIBEIRO DA SILVA
login         | 5273
senha         | 1fbe258907fb82269d5ac67d9d74de05101e8d74
usuarioativo  | 1
email         | 
usuext        | 1
administrador | 0
datatoken     | 2011-03-25
dataexpira    | 

```