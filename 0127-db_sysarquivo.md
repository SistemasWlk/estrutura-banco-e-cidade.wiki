# Estrutura

```sql

                 Table "configuracoes.db_sysarquivo"
   Column    |         Type          | Collation | Nullable | Default 
-------------+-----------------------+-----------+----------+---------
 codarq      | integer               |           | not null | 0
 nomearq     | character(40)         |           |          | 
 descricao   | text                  |           |          | 
 sigla       | character(5)          |           |          | 
 dataincl    | date                  |           |          | 
 rotulo      | character varying(50) |           |          | 
 tipotabela  | integer               |           |          | 0
 naolibclass | boolean               |           |          | false
 naolibfunc  | boolean               |           |          | false
 naolibprog  | boolean               |           |          | false
 naolibform  | boolean               |           |          | false
Indexes:
    "db_sysarquivo_coda_pk" PRIMARY KEY, btree (codarq)
    "db_sysarquivo_nomearq_uk" UNIQUE, btree (nomearq)
Referenced by:
    TABLE "db_acount" CONSTRAINT "db_acount_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_cadattdinamicosysarquivo" CONSTRAINT "db_cadattdinamicosysarquivo_sysarquivo_fk" FOREIGN KEY (db17_sysarquivo) REFERENCES db_sysarquivo(codarq)
    TABLE "db_cadtabelacalciptu" CONSTRAINT "db_cadtabelacalciptu_sysarquivo_fk" FOREIGN KEY (db37_db_sysarquivo) REFERENCES db_sysarquivo(codarq) DEFERRABLE
    TABLE "db_processa" CONSTRAINT "db_processa_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_registrosinconsistentes" CONSTRAINT "db_registrosinconsistentes_tabela_fk" FOREIGN KEY (db136_tabela) REFERENCES db_sysarquivo(codarq)
    TABLE "db_relattabelas" CONSTRAINT "db_relattabelas_codarq_fk" FOREIGN KEY (db92_codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_sysarqcamp" CONSTRAINT "db_sysarqcamp_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) DEFERRABLE
    TABLE "db_sysarqmod" CONSTRAINT "db_sysarqmod_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) DEFERRABLE
    TABLE "db_sysclasseatualizareg" CONSTRAINT "db_sysclasseatualizareg_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_sysclasses" CONSTRAINT "db_sysclasses_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_sysforkey" CONSTRAINT "db_sysforkey_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_sysprocedarq" CONSTRAINT "db_sysprocedarq_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_systriggers" CONSTRAINT "db_systriggers_coda_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "db_viradaitemlog" CONSTRAINT "db_viradaitemlog_codarq_fk" FOREIGN KEY (c35_codarq) REFERENCES db_sysarquivo(codarq) MATCH FULL DEFERRABLE
    TABLE "iptutabelas" CONSTRAINT "iptutabelas_codarq_fk" FOREIGN KEY (j121_codarq) REFERENCES db_sysarquivo(codarq)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                     descricao                      |  dataincl  |     rotulo      
--------+------------------------------------------+----------------------------------------------------+------------+-----------------
    140 | db_sysarquivo                            | Registro das tabelas para documentação do sistema. | 2003-01-01 | Tabela de Dados

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                  descricao                                                   |     rotulo      
--------+------------------------------------------+------------------------------------------+--------------------------------------------------------------------------------------------------------------+-----------------
    759 | codarq                                   | int4                                     | Código para identificar o arquivo de dados no sistema                                                        | Codigo Arquivo
    760 | nomearq                                  | char(40)                                 | Nome do arquivo que será gerado na estrutura do sistema                                                      | Nome do Arquivo
    750 | descricao                                | text                                     | Descricao do ítem da menu do Sistema                                                                         | Descrição
    761 | sigla                                    | char(4)                                  | Sigla para identificar o sistema ( não utilizado )                                                           | Sigla
    751 | dataincl                                 | date                                     | Data da inclusão do modulo no sistema para controle de inclusão                                              | Data Inclusão
    756 | rotulo                                   | varchar(50)                              | Descrição que será utilizada no sistema para mostrar a identificação dos campos em um determinado formulário | Rótulo
   8924 | tipotabela                               | int4                                     | Tipo Tabela                                                                                                  | Tipo Tabela
   8925 | naolibclass                              | bool                                     | Não Lib. Classe                                                                                              | Não Lib. Classe
   8926 | naolibfunc                               | bool                                     | Não Lib. Função                                                                                              | Não Lib. Função
   8927 | naolibprog                               | bool                                     | Não Lib. Prog.                                                                                               | Não Lib. Prog.
   8928 | naolibform                               | bool                                     | Não Lib.. Form                                                                                               | Não Lib.. Form

```

# Exemplo

`select * from db_sysarquivo limit 1`

```sql

-[ RECORD 1 ]-------------------------------------------------------------------------------------------------------------
codarq      | 3703
nomearq     | turmacenso                              
descricao   | Vincula as turmas que utilizam a mesma sala/dependência no mesmo turno e as identifica como uma única turma.
sigla       | ed342
dataincl    | 2014-05-13
rotulo      | Turma Censo
tipotabela  | 0
naolibclass | f
naolibfunc  | f
naolibprog  | f
naolibform  | f

```