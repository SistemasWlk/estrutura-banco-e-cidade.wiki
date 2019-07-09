# Estrutura

```sql

                       Table "cadastro.iptuconstr"
     Column      |         Type          | Collation | Nullable | Default 
-----------------+-----------------------+-----------+----------+---------
 j39_matric      | integer               |           | not null | 0
 j39_idcons      | integer               |           | not null | 0
 j39_ano         | integer               |           |          | 0
 j39_area        | double precision      |           |          | 0
 j39_areap       | double precision      |           |          | 0
 j39_dtlan       | date                  |           |          | 
 j39_codigo      | integer               |           | not null | 0
 j39_numero      | integer               |           |          | 0
 j39_compl       | character varying(20) |           |          | 
 j39_dtdemo      | date                  |           |          | 
 j39_idaument    | integer               |           |          | 0
 j39_idprinc     | boolean               |           |          | false
 j39_habite      | date                  |           |          | 
 j39_pavim       | integer               |           |          | 0
 j39_obs         | text                  |           |          | 
 j39_codprotdemo | character varying(15) |           |          | 
 j39_numantigo   | integer               |           |          | 0
Indexes:
    "iptuconstr_matr_idco_pk" PRIMARY KEY, btree (j39_matric, j39_idcons)
    "iptuconstr_matric_in" btree (j39_matric)
Foreign-key constraints:
    "iptuconstr_codigo_fk" FOREIGN KEY (j39_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    "iptuconstr_matric_fk" FOREIGN KEY (j39_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "carconstr" CONSTRAINT "carconstr_matric_idcons_fk" FOREIGN KEY (j48_matric, j48_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE
    TABLE "certidaoexistencia" CONSTRAINT "certidaoexistencia_matric_iptuconstr_fk" FOREIGN KEY (j133_matric, j133_iptuconstr) REFERENCES iptuconstr(j39_matric, j39_idcons)
    TABLE "iptucalcpadraoconstr" CONSTRAINT "iptucalcpadraoconstr_matric_idcons_fk" FOREIGN KEY (j11_matric, j11_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE
    TABLE "iptucale" CONSTRAINT "iptucale_matric_idcons_fk" FOREIGN KEY (j22_matric, j22_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE
    TABLE "iptuconstrdemo" CONSTRAINT "iptuconstrdemo_matric_idcons_fk" FOREIGN KEY (j60_matric, j60_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE
    TABLE "iptuconstrhabite" CONSTRAINT "iptuconstrhabite_matric_idcons_fk" FOREIGN KEY (j131_matric, j131_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons)
    TABLE "iptuconstrobrasconstr" CONSTRAINT "iptuconstrobrasconstr_matric_idconstr_fk" FOREIGN KEY (j132_matric, j132_idconstr) REFERENCES iptuconstr(j39_matric, j39_idcons)
    TABLE "iptuconstrpontos" CONSTRAINT "iptuconstrpontos_matric_idcons_fk" FOREIGN KEY (j83_matric, j83_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE
    TABLE "issmatric" CONSTRAINT "issmatric_matric_idcons_fk" FOREIGN KEY (q05_matric, q05_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE
Triggers:
    tg_iptuconstr_exc AFTER DELETE ON iptuconstr FOR EACH ROW EXECUTE PROCEDURE fc_iptuconstr_exc()
    tg_lote_totcon_alt AFTER UPDATE ON iptuconstr FOR EACH ROW EXECUTE PROCEDURE fc_lote_totcon_alt()
    tg_lote_totcon_exc AFTER DELETE ON iptuconstr FOR EACH ROW EXECUTE PROCEDURE fc_lote_totcon_exc()
    tg_lote_totcon_inc AFTER INSERT ON iptuconstr FOR EACH ROW EXECUTE PROCEDURE fc_lote_totcon_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                         descricao                         | sigla |  dataincl  
--------+------------------------------------------+-----------------------------------------------------------+-------+------------
     30 | iptuconstr                               | Cadastro das construcoes que foram medidas pelo municipio | j39   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                              descricao                              |            rotulo             
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------------+-------------------------------
    150 | j39_matric                               | int4                                     | Número da matrícula que essa construção pertence.                   | Matrícula
    151 | j39_idcons                               | int4                                     | Código para identificar as construção                               | Cód. Construção
    152 | j39_ano                                  | int4                                     | Ano em que foi edificada a construção.                              | Ano da Construção
    153 | j39_area                                 | float8                                   | Área da construção em metros quadrados.                             | Área da Construção M2
    154 | j39_areap                                | float8                                   | Área da construção de uso privado.                                  | Área Privada da construção M2
    155 | j39_dtlan                                | date                                     | data da inclusao da construcao                                      | Data de Inclusão
    156 | j39_codigo                               | int4                                     | Informe o logradouro para onde a construção faz frente.             | Logradouro
    157 | j39_numero                               | int4                                     | Número de endereço onde a construção está localizada no logradouro. | Número
    158 | j39_compl                                | varchar(20)                              | Complemento da nuumeracao da casa                                   | Complemento
   2490 | j39_dtdemo                               | date                                     | Data da demolição da construção                                     | Data Demolição
  18437 | j39_codprotdemo                          | varchar(40)                              | Código do Processo de Protocolo                                     | Processo de Protocolo
   2491 | j39_idaument                             | int4                                     | Código da da origem da construção                                   | Origem da Construção 
   2532 | j39_idprinc                              | bool                                     | Identificador da  construção principal                              | Construção Principal
   5085 | j39_pavim                                | int4                                     | Pavimento                                                           | Pavimento
  18543 | j39_obs                                  | text                                     | Observações                                                         | Observações

```

# Exemplo

`select * from iptuconstr limit 1`

```sql

-[ RECORD 1 ]---+--------
j39_matric      | 144544
j39_idcons      | 1
j39_ano         | 0
j39_area        | 84.15
j39_areap       | 0
j39_dtlan       | 
j39_codigo      | 2533
j39_numero      | 1179
j39_compl       | CASA 11
j39_dtdemo      | 
j39_idaument    | 0
j39_idprinc     | t
j39_habite      | 
j39_pavim       | 1
j39_obs         | 
j39_codprotdemo | 
j39_numantigo   | 0

```