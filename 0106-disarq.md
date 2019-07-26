# Estrutura

```sql

                         Table "caixa.disarq"
   Column   |          Type          | Collation | Nullable | Default 
------------+------------------------+-----------+----------+---------
 id_usuario | integer                |           | not null | 0
 k15_codbco | integer                |           |          | 0
 k15_codage | character(10)          |           |          | 
 codret     | integer                |           | not null | 0
 arqret     | character varying(100) |           |          | 
 textoret   | text                   |           |          | 
 dtretorno  | date                   |           |          | 
 dtarquivo  | date                   |           |          | 
 k00_conta  | integer                |           |          | 0
 autent     | boolean                |           |          | false
 instit     | integer                |           | not null | 
 md5        | character(32)          |           |          | 
Indexes:
    "disarq_codr_pk" PRIMARY KEY, btree (codret)
    "disarq_dtarquivo_in" btree (dtarquivo)
    "disarq_instit_in" btree (instit)
Foreign-key constraints:
    "disarq_conta_fk" FOREIGN KEY (k00_conta) REFERENCES saltes(k13_conta) MATCH FULL DEFERRABLE
    "disarq_instit_fk" FOREIGN KEY (instit) REFERENCES db_config(codigo) MATCH FULL DEFERRABLE
    "disarq_usuario_fk" FOREIGN KEY (id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "disbanco" CONSTRAINT "disbanco_codret_fk" FOREIGN KEY (codret) REFERENCES disarq(codret) MATCH FULL DEFERRABLE
    TABLE "discla" CONSTRAINT "discla_codret_fk" FOREIGN KEY (codret) REFERENCES disarq(codret) MATCH FULL DEFERRABLE
    TABLE "issarqsimplesdisarq" CONSTRAINT "issarqsimplesdisarq_disarq_fk" FOREIGN KEY (q43_disarq) REFERENCES disarq(codret) MATCH FULL DEFERRABLE
    TABLE "issarquivoretencaodisarq" CONSTRAINT "issarquivoretencaodisarq_disarq_fk" FOREIGN KEY (q145_disarq) REFERENCES disarq(codret)
    TABLE "retornocobrancaregistrada" CONSTRAINT "retornocobrancaregistrada_k168_codret_fkey" FOREIGN KEY (k168_codret) REFERENCES disarq(codret)
Triggers:
    tg_disarq_instit_inc BEFORE INSERT ON disarq FOR EACH ROW EXECUTE PROCEDURE fc_disarq_instit_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                    descricao                    |  dataincl  |         rotulo          
--------+------------------------------------------+-------------------------------------------------+------------+-------------------------
    213 | disarq                                   | Controle dos arquivos já processados no sistema | 2003-01-01 | Arquivos de Baixa banco

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                                  descricao                                                                                   |          rotulo          
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------
    568 | id_usuario                               | int4                                     | Código do Usuário                                                                                                                                                            | Código do Usuário
    586 | k15_codbco                               | int4                                     | codigo do banco                                                                                                                                                              | Banco
    587 | k15_codage                               | char(5)                                  | codigo da agencia                                                                                                                                                            | Agência
   1179 | codret                                   | int4                                     | Codigo para identificar o arquivo de retorno                                                                                                                                 | Código
   1180 | arqret                                   | varchar(100)                             | Nome do arquivo de retorno                                                                                                                                                   | Arquivo de retorno
   1182 | textoret                                 | text                                     | Corpo do arquivo de retorno                                                                                                                                                  | Corpo do arquivo retorno
   1183 | dtretorno                                | date                                     | data do recebimento do arquivo de retorno                                                                                                                                    | Data arquivo
   1895 | dtarquivo                                | date                                     | data do arquivo de retorno do banco                                                                                                                                          | Data Arquivo
    736 | k00_conta                                | int4                                     | Código da conta referente ao pagamento                                                                                                                                       | Conta
   4858 | autent                                   | bool                                     | Identifica se o arquivo a ser importado para a baixa de banco terá a necessidade de ser autenticado na tesouraria ou não. Opção válida apenas para inclusão de banco manual. | Autentica
   9996 | instit                                   | int4                                     | Instituição                                                                                                                                                                  | Instituição
  19304 | md5                                      | char(32)                                 | Md5 do conteudo do arquivo de retorno do banco.                                                                                                                              | Identificador do arquivo

```

# Exemplo

`select * from disarq limit 1`

```sql

-[ RECORD 1 ]--------------------------------
id_usuario | 1
k15_codbco | 409
k15_codage | 0334      
codret     | 1
arqret     | migraÃ§Ã£o SITM
textoret   | 
dtretorno  | 2009-08-21
dtarquivo  | 2009-08-21
k00_conta  | 8
autent     | t
instit     | 1
md5        | accedfee1ec7fe2a1c54c1404863e647

```