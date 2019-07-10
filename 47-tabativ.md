# Estrutura

```sql

                          Table "issqn.tabativ"
     Column     |         Type          | Collation | Nullable | Default 
----------------+-----------------------+-----------+----------+---------
 q07_inscr      | integer               |           | not null | 0
 q07_seq        | integer               |           | not null | 0
 q07_ativ       | integer               |           | not null | 0
 q07_datain     | date                  |           |          | 
 q07_datafi     | date                  |           |          | 
 q07_databx     | date                  |           |          | 
 q07_quant      | integer               |           |          | 0
 q07_tipbx      | character varying(1)  |           |          | 
 q07_perman     | boolean               |           |          | false
 q07_horaini    | character(5)          |           |          | 
 q07_horafim    | character(5)          |           |          | 
 q07_processo   | character varying(20) |           |          | 
 q07_dtprocesso | date                  |           |          | 
Indexes:
    "tabativ_insc_seq_pk" PRIMARY KEY, btree (q07_inscr, q07_seq)
    "tabativ_ativ_in" btree (q07_ativ)
Foreign-key constraints:
    "tabativ_ativ_fk" FOREIGN KEY (q07_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    "tabativ_inscr_fk" FOREIGN KEY (q07_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "ativprinc" CONSTRAINT "ativprinc_inscr_seq_fk" FOREIGN KEY (q88_inscr, q88_seq) REFERENCES tabativ(q07_inscr, q07_seq) MATCH FULL DEFERRABLE
    TABLE "tabativbaixa" CONSTRAINT "tabativbaixa_inscr_seq_fk" FOREIGN KEY (q11_inscr, q11_seq) REFERENCES tabativ(q07_inscr, q07_seq) MATCH FULL DEFERRABLE
    TABLE "tabativtipcalc" CONSTRAINT "tabativtipcalc_inscr_seq_fk" FOREIGN KEY (q11_inscr, q11_seq) REFERENCES tabativ(q07_inscr, q07_seq) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON tabativ FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao         | sigla |  dataincl  
--------+------------------------------------------+--------------------------+-------+------------
     67 | tabativ                                  | atividades por inscricao | q07   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                descricao                                                                |       rotulo        
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------+---------------------
    291 | q07_inscr                                | int4                                     | inscricao                                                                                                                               | inscricao
    292 | q07_seq                                  | int4                                     | codigo sequencial das atividades                                                                                                        | sequencia
    293 | q07_ativ                                 | int4                                     | codigo da atividade                                                                                                                     | codigo da atividade
    294 | q07_datain                               | date                                     | data de inicio da atividade                                                                                                             | Início
    295 | q07_datafi                               | date                                     | quando o usuario sabe o fim da atividade pode colocar aqui, entao naio sera mais calculado nada para esta atividade depois desta data   | Fim
    296 | q07_databx                               | date                                     | quando uma atividade é baixada esta data é preenchida                                                                                   |  Baixa
    297 | q07_quant                                | int4                                     | quantidade utilizada para calculo quando a opcao utilizar quantidade das atividades está configurada la no tipo de calculo da atividade | quantidade
    724 | q07_tipbx                                | varchar(1)                               | tipo de baixa: Normal ou Oficio\r                                                                                                      +| tipo de baixa
        |                                          |                                          | este só é preenchido se data da baixa tambem estiver preenchido                                                                         | 
   4793 | q07_perman                               | bool                                     | Se a atividade é permanente ou provisória. Provisório é utilizada para ambulantes por exemplo.                                          | Permanente
  12647 | q07_horaini                              | char(5)                                  | Hora Inicial                                                                                                                            | Hora Inicial
  12648 | q07_horafim                              | char(5)                                  | Hora Final                                                                                                                              | Hora Final

```

# Exemplo

`select * from carface limit 1`

```sql

-[ RECORD 1 ]--+-----------
q07_inscr      | 40932
q07_seq        | 1
q07_ativ       | 60080
q07_datain     | 1986-01-08
q07_datafi     | 
q07_databx     | 
q07_quant      | 1
q07_tipbx      | 
q07_perman     | t
q07_horaini    |      
q07_horafim    |      
q07_processo   | 57
q07_dtprocesso | 1986-01-08

```