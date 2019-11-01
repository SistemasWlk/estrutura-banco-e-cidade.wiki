# Estrutura

```sql

                        Table "cadastro.iptucalc"
     Column      |         Type         | Collation | Nullable | Default 
-----------------+----------------------+-----------+----------+---------
 j23_anousu      | integer              |           | not null | 0
 j23_matric      | integer              |           | not null | 0
 j23_testad      | double precision     |           |          | 0
 j23_arealo      | double precision     |           |          | 0
 j23_areafr      | double precision     |           |          | 0
 j23_areaed      | double precision     |           |          | 0
 j23_m2terr      | double precision     |           |          | 0
 j23_vlrter      | double precision     |           |          | 0
 j23_aliq        | double precision     |           |          | 0
 j23_vlrisen     | double precision     |           |          | 0
 j23_tipoim      | character varying(1) |           |          | 
 j23_manual      | text                 |           |          | 
 j23_tipocalculo | integer              |           |          | 
Indexes:
    "iptucalc_ae_matr_pk" PRIMARY KEY, btree (j23_anousu, j23_matric)
    "iptucalc_matric_ano_in" btree (j23_matric, j23_anousu)
Foreign-key constraints:
    "iptucalc_matric_fk" FOREIGN KEY (j23_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "iptucalcpadraoorigem" CONSTRAINT "iptucalcpadraoorigem_ae_matric_fk" FOREIGN KEY (j27_anousu, j27_matric) REFERENCES iptucalc(j23_anousu, j23_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                    descricao                                     | sigla |  dataincl  
--------+------------------------------------------+----------------------------------------------------------------------------------+-------+------------
    115 | iptucalc                                 | Dados dos calculos de iptu, onde consta o valor venal do terreno e outros dados. | j23   | 2003-01-01

```

# Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                          descricao                           |        rotulo        
--------+------------------------------------------+------------------------------------------+--------------------------------------------------------------+----------------------
    591 | j23_anousu                               | int4                                     | Exercicio do calculo                                         | Exercicio
    592 | j23_matric                               | int4                                     | Matricula do imovel do arquivo iptubase                      | Matricula
    593 | j23_testad                               | float8                                   | Testada gerada para o calculo do iptu                        | Testada do Calculo
    594 | j23_arealo                               | float8                                   | Area gerada no momento do calculo                            | Area Calculada
    598 | j23_areafr                               | float8                                   | Area fracionada gerada no momento do calculo                 | Area Fracionada
    601 | j23_areaed                               | float8                                   | Area total edificada gerada no momento do calculo            | Area Total Edificada
    602 | j23_m2terr                               | float8                                   | Valor do m2 lancado para o calculo do valor venal do terreno | Valor M2 Terreno
    605 | j23_vlrter                               | float8                                   | valor venal do terreno gerado no calculo                     | Valor Venal Terreno
    609 | j23_aliq                                 | float8                                   | Aliquota gerada para o iptu                                  | Aliquita do Iptu
    618 | j23_vlrisen                              | float8                                   | Valor gerado de isencao no calculo do iptu                   | Valor da Isencao
   6834 | j23_tipoim                               | varchar(1)                               | Tipo de imposto - P predial e T territorial                  | Tipo de imposto
   6835 | j23_manual                               | text                                     | Log do calculo                                               | Log do calculo
  11024 | j23_tipocalculo                          | int4                                     | Tipo de calculo                                              | Tipo de calculo

```

# Exemplo

`select * from iptucalc limit 1`

```sql

-[ RECORD 1 ]---+--------
j23_anousu      | 2001
j23_matric      | 1
j23_testad      | 0
j23_arealo      | 1000
j23_areafr      | 0
j23_areaed      | 0
j23_m2terr      | 0
j23_vlrter      | 2086.56
j23_aliq        | 1.2
j23_vlrisen     | 0
j23_tipoim      | T
j23_manual      | 
j23_tipocalculo | 

```