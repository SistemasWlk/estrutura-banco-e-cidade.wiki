# Estrutura

```sql

                            Table "fiscal.aidof"
             Column              |  Type   | Collation | Nullable | Default 
---------------------------------+---------+-----------+----------+---------
 y08_codigo                      | integer |           | not null | 0
 y08_nota                        | bigint  |           | not null | 0
 y08_inscr                       | integer |           | not null | 0
 y08_dtlanc                      | date    |           |          | 
 y08_notain                      | integer |           |          | 0
 y08_notafi                      | integer |           |          | 0
 y08_numcgm                      | integer |           |          | 0
 y08_obs                         | text    |           |          | 
 y08_login                       | bigint  |           | not null | 0
 y08_quantsol                    | bigint  |           |          | 0
 y08_quantlib                    | bigint  |           |          | 0
 y08_cancel                      | boolean |           |          | false
 y08_dataliberacaografica        | date    |           |          | 
 y08_datarecebimentocontribuinte | date    |           |          | 
 y08_datalimitesolicitada        | date    |           |          | 
 y08_datalimiteliberada          | date    |           |          | 
Indexes:
    "aidof_codi_pk" PRIMARY KEY, btree (y08_codigo)
Foreign-key constraints:
    "aidof_inscr_fk" FOREIGN KEY (y08_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
    "aidof_login_fk" FOREIGN KEY (y08_login) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
    "aidof_nota_fk" FOREIGN KEY (y08_nota) REFERENCES notasiss(q09_codigo) MATCH FULL DEFERRABLE
    "aidof_numcgm_fk" FOREIGN KEY (y08_numcgm) REFERENCES graficas(y20_grafica) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "aidofautenticidade" CONSTRAINT "aidofautenticidade_aidof_fk" FOREIGN KEY (y01_aidof) REFERENCES aidof(y08_codigo) MATCH FULL DEFERRABLE
    TABLE "aidofcanc" CONSTRAINT "aidofcanc_aidof_fk" FOREIGN KEY (y03_aidof) REFERENCES aidof(y08_codigo) MATCH FULL DEFERRABLE
    TABLE "aidofproc" CONSTRAINT "aidofproc_aidof_fk" FOREIGN KEY (y02_aidof) REFERENCES aidof(y08_codigo) MATCH FULL DEFERRABLE
    TABLE "aidofweb" CONSTRAINT "aidofweb_aidof_fk" FOREIGN KEY (y07_aidof) REFERENCES aidof(y08_codigo) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON aidof FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                   descricao                    |  dataincl  |       rotulo       
--------+------------------------------------------+------------------------------------------------+------------+--------------------
    344 | aidof                                    | Autorização de impressão de documentos fiscais | 2006-06-26 | Autorização Fiscal

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                  descricao                                  |               rotulo                
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------+-------------------------------------
   2132 | y08_codigo                               | int4                                     | código                                                                      | Código
   2133 | y08_nota                                 | int8                                     | nota                                                                        | Nota
   2134 | y08_inscr                                | int4                                     | Inscrição cadastrada no issqn                                               | Inscrição
   2135 | y08_dtlanc                               | date                                     | data de lançamento                                                          | Data de Lançamento
   2136 | y08_notain                               | int4                                     | nota inicial                                                                | Nota Inicial
   2137 | y08_notafi                               | int4                                     | nota final                                                                  | Nota Final
   2139 | y08_numcgm                               | int4                                     | Número do CGM da gráfica                                                    | Gráfica
   2140 | y08_obs                                  | text                                     | observações                                                                 | Observação
   6581 | y08_login                                | int8                                     | Login                                                                       | Login
   6589 | y08_quantsol                             | int8                                     | Quantidade Solicitada                                                       | Quantidade Solicitada
   6590 | y08_quantlib                             | int8                                     | Quantidade Liberada                                                         | Quantidade Liberada
   9112 | y08_cancel                               | bool                                     | Se aidof esta Cancelada \r                                                 +| Cancelada
        |                                          |                                          | \r                                                                         +| 
        |                                          |                                          |       t = sim, está cancelada \r                                           +| 
        |                                          |                                          |       f = não está cancelada                                                | 
  19913 | y08_dataliberacaografica                 | date                                     | Data de liberação da gráfica. Notas impressas.                              | Data de liberação da gráfica
  19914 | y08_datarecebimentocontribuinte          | date                                     | Data de recebimento da nota fiscal do contribuinte. Apos buscar na gráfica. | Data de recebimento do contribuinte
  19915 | y08_datalimitesolicitada                 | date                                     | Data limite de emissão de notas que contribuinte solicitou.                 | Data limite solicitada
  19916 | y08_datalimiteliberada                   | date                                     | Data limite liberada pelo fiscal.                                           | Data limite liberada

```

# Exemplo

`select * from aidof limit 1`

```sql
```