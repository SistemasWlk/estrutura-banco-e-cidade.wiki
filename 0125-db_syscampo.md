# Estrutura

```sql

                   Table "configuracoes.db_syscampo"
    Column    |          Type          | Collation | Nullable | Default 
--------------+------------------------+-----------+----------+---------
 codcam       | integer                |           | not null | 0
 nomecam      | character(40)          |           |          | 
 conteudo     | character(40)          |           |          | 
 descricao    | text                   |           |          | 
 valorinicial | character varying(100) |           |          | 
 rotulo       | character varying(50)  |           |          | 
 tamanho      | integer                |           |          | 0
 nulo         | boolean                |           |          | 
 maiusculo    | boolean                |           |          | false
 autocompl    | boolean                |           |          | false
 aceitatipo   | integer                |           |          | 0
 tipoobj      | character varying(20)  |           |          | 
 rotulorel    | character varying(40)  |           |          | 
Indexes:
    "db_syscampo_codc_pk" PRIMARY KEY, btree (codcam)
    "db_syscampo_nomecam_uk" UNIQUE, btree (nomecam)
Referenced by:
    TABLE "caddocumentoatributo" CONSTRAINT "caddocumentoatributo_codcam_fk" FOREIGN KEY (db45_codcam) REFERENCES db_syscampo(codcam)
    TABLE "db_relatfiltros" CONSTRAINT "db_relatfiltros_codcam_fk" FOREIGN KEY (db94_codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_relatquebra" CONSTRAINT "db_relatquebra_codcam_fk" FOREIGN KEY (db97_codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_relatselecionados" CONSTRAINT "db_relatselecionados_codcam_fk" FOREIGN KEY (db93_codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_relatsoma" CONSTRAINT "db_relatsoma_codcam_fk" FOREIGN KEY (db96_codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_sysarqcamp" CONSTRAINT "db_sysarqcamp_codcam_fk" FOREIGN KEY (codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_syscampodef" CONSTRAINT "db_syscampodef_codcam_fk" FOREIGN KEY (codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_syscampodep" CONSTRAINT "db_syscampodep_codcam_fk" FOREIGN KEY (codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "db_sysforkey" CONSTRAINT "db_sysforkey_codcam_fk" FOREIGN KEY (codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE
    TABLE "iptutabelasconfigcampochave" CONSTRAINT "iptutabelasconfigcampochave_codcam_fk" FOREIGN KEY (j124_codcam) REFERENCES db_syscampo(codcam)
    TABLE "iptutabelasconfigcampocorrecao" CONSTRAINT "iptutabelasconfigcampocorrecao_codcam_fk" FOREIGN KEY (j123_codcam) REFERENCES db_syscampo(codcam)
    TABLE "procvar" CONSTRAINT "procvar_codcam_fk" FOREIGN KEY (p54_codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                       descricao                        |  dataincl  |       rotulo       
--------+------------------------------------------+--------------------------------------------------------+------------+--------------------
    144 | db_syscampo                              | Constrole do cadastro dos campos que o sistema utiliza | 2003-01-01 | Campos das tabelas

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                        descricao                                                        |      rotulo      
--------+------------------------------------------+------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+------------------
    752 | codcam                                   | int4                                     | Código do campo para identificar na tabela                                                                              | Código
    753 | nomecam                                  | char(40)                                 | Nome do campo                                                                                                           | Nome
    754 | conteudo                                 | char(40)                                 | Tipo do dado que será guardado na tabela                                                                                | Tipo Campo
    750 | descricao                                | text                                     | Descricao do ítem da menu do Sistema                                                                                    | Descrição
    755 | valorinicial                             | varchar(100)                             | Valor inicial do campo quando este nao for especificado no momento da inclusao de um novo dado.                         | Valor Inicial
    756 | rotulo                                   | varchar(50)                              | Descrição que será utilizada no sistema para mostrar a identificação dos campos em um determinado formulário            | Rótulo
    757 | tamanho                                  | int4                                     | Número de caracteres que o usuário poderá digitar neste campo quando estiver em um formúlário                           | Tamanho
    758 | nulo                                     | bool                                     | Se o campo estiver verdadeiro ( clicado ) o sistema aceitara este campo com conteúdo nulo, caso contrário nao aceitará. | Aceita Nulo
   2252 | maiusculo                                | bool                                     | Aceita no campo somente letras maiúsculas.                                                                              | Maiúsculo
   2253 | autocompl                                | bool                                     | Ativa a opção autocompletar dos campos nos formulários.                                                                 | Auto-completar
   2256 | aceitatipo                               | int4                                     | Verifica o tipo de dado digitado em um determinado campo do formulário.\r                                              +| Valida
        |                                          |                                          | 0 - Não verifica\r                                                                                                     +| 
        |                                          |                                          | 1 - Somente Números\r                                                                                                  +| 
        |                                          |                                          | 2 - Somente Letras\r                                                                                                   +| 
        |                                          |                                          | 3 - Numeros e letras\r                                                                                                 +| 
        |                                          |                                          | 4 - Somente Número com casa decimal\r                                                                                  +| 
        |                                          |                                          | 5 - Verdadeiro ou Falso                                                                                                 | 
   2438 | tipoobj                                  | varchar(20)                              | Este campo indica o tipo de objeto a ser utilizado para o campo na montagem do formulário                               | Obj. Formulário
   4792 | rotulorel                                | varchar(40)                              | Descrição dos campos label nos relatórios                                                                               | Rótulo relatório

```

# Exemplo

`select * from db_syscampo limit 1`

```sql

-[ RECORD 1 ]+-----------------------------------------
codcam       | 3009245
nomecam      | mo02_codigo                             
conteudo     | int8                                    
descricao    | codigo da baseescola
valorinicial | 0
rotulo       | Codigo
tamanho      | 8
nulo         | f
maiusculo    | f
autocompl    | f
aceitatipo   | 1
tipoobj      | text
rotulorel    | Codigo

```