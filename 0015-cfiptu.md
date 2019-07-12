# Estrutura

```sql

                                Table "cadastro.cfiptu"
            Column             |         Type          | Collation | Nullable | Default 
-------------------------------+-----------------------+-----------+----------+---------
 j18_anousu                    | integer               |           | not null | 0
 j18_vlrref                    | double precision      |           |          | 0
 j18_dtoper                    | date                  |           |          | 
 j18_rterri                    | integer               |           |          | 0
 j18_rpredi                    | integer               |           |          | 0
 j18_vencim                    | integer               |           |          | 0
 j18_logradauto                | boolean               |           |          | false
 j18_segundavia                | integer               |           |          | 1
 j18_infla                     | character varying(5)  |           | not null | 
 j18_utilizasetfisc            | boolean               |           |          | false
 j18_testadanumero             | boolean               |           |          | false
 j18_excconscalc               | boolean               |           |          | false
 j18_textoprom                 | character varying(20) |           |          | 
 j18_calcvenc                  | integer               |           |          | 0
 j18_utilizaloc                | boolean               |           |          | false
 j18_permvenc                  | integer               |           |          | 0
 j18_utidadosdiver             | boolean               |           |          | false
 j18_dadoscertisen             | integer               |           |          | 0
 j18_formatsetor               | integer               |           |          | 0
 j18_formatquadra              | integer               |           |          | 0
 j18_formatlote                | integer               |           |          | 0
 j18_utilpontos                | integer               |           |          | 0
 j18_ordendent                 | integer               |           |          | 0
 j18_iptuhistisen              | bigint                |           |          | 0
 j18_db_sysfuncoes             | integer               |           | not null | 
 j18_tipoisen                  | integer               |           | not null | 
 j18_perccorrepadrao           | double precision      |           |          | 0
 j18_templatecertidaoexitencia | integer               |           |          | 
 j18_templatecertidaoisencao   | integer               |           |          | 
 j18_receitacreditorecalculo   | integer               |           |          | 
 j18_tipodebitorecalculo       | integer               |           |          | 
Indexes:
    "cfiptu_ae_pk" PRIMARY KEY, btree (j18_anousu)
Foreign-key constraints:
    "cfiptu_db_fk" FOREIGN KEY (j18_db_sysfuncoes) REFERENCES db_sysfuncoes(codfuncao) MATCH FULL DEFERRABLE
    "cfiptu_infla_fk" FOREIGN KEY (j18_infla) REFERENCES inflan(i01_codigo) MATCH FULL DEFERRABLE
    "cfiptu_j18_iptuhistisen_fk" FOREIGN KEY (j18_iptuhistisen) REFERENCES iptucalh(j17_codhis) DEFERRABLE
    "cfiptu_j18_templatecertidaoexitencia_fk" FOREIGN KEY (j18_templatecertidaoexitencia) REFERENCES db_documentotemplate(db82_sequencial)
    "cfiptu_receitacreditorecalculo_fk" FOREIGN KEY (j18_receitacreditorecalculo) REFERENCES tabrec(k02_codigo)
    "cfiptu_tipodebitorecalculo_fk" FOREIGN KEY (j18_tipodebitorecalculo) REFERENCES arretipo(k00_tipo)
    "cfiptu_tipoisen_fk" FOREIGN KEY (j18_tipoisen) REFERENCES tipoisen(j45_tipo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                descricao                | sigla |  dataincl  |   rotulo   
--------+------------------------------------------+-----------------------------------------+-------+------------+------------
    153 | cfiptu                                   | Controle dos dados para calculo do iptu | j18   | 2014-04-03 | Parametros

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                 descricao                                                 |                    rotulo                    
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------------------------------+----------------------------------------------
    808 | j18_anousu                               | int4                                     | Exercício dos dados para calulo do iptu                                                                   | Exercício
    809 | j18_vlrref                               | float8                                   | Valor de referencia do calculo do iptu                                                                    | Valor Referência
    810 | j18_dtoper                               | date                                     | Data base para correção do calculo do iptu                                                                | Data Operação
    812 | j18_rterri                               | int4                                     | Codigo da receita dos imoveis territoriais                                                                | Receita Territorial
    811 | j18_rpredi                               | int4                                     | Codigo da receita do arquivo tabrec para o iptu dos imóveis prediais                                      | Receita Predial
    813 | j18_vencim                               | int4                                     | Código da tabela de vencimento a ser utilizada no cálculo do iptu.                                        | Tabela de Vencimento
   7320 | j18_logradauto                           | bool                                     | Código do Logradouro Automático                                                                           | Código do Logradouro Automático
   7415 | j18_segundavia                           | int4                                     | Segunda Via \r                                                                                           +| Segunda Via
        |                                          |                                          | Carne                                                                                                     | 
   7623 | j18_infla                                | varchar(5)                               | Código do Inflator                                                                                        | Código do Inflator
   7870 | j18_utilizasetfisc                       | bool                                     | Utiliza Setor FIscal                                                                                      | Utiliza Setor FIscal
   7932 | j18_testadanumero                        | bool                                     | Utiliza numero na testada                                                                                 | Utiliza Número na Testada
   7979 | j18_excconscalc                          | bool                                     | Excluir construção do Cálculo                                                                             | Excluir Construção do Cálculo
   8646 | j18_textoprom                            | varchar(20)                              | Texto que aparecerá antes do nome do Promitente, caso houver, nas views PROPRIETARIO e PROPRIETARIO_NOME. | Texto Promitente
   8754 | j18_calcvenc                             | int4                                     | Campo Desabilitado                                                                                        | Perguntar Vencimentos Durante Cálculo
   8756 | j18_utilizaloc                           | bool                                     | Utilizar informações de localização                                                                       | Utilizar Informações de Localização
   8810 | j18_permvenc                             | int4                                     | Altera cadastro para Calculo Parcial.\r                                                                  +| Permite Escolher Vencimentos Durante Cálculo
        |                                          |                                          | 0 = pemite calculo para o ano; \r                                                                        +| 
        |                                          |                                          | 1 = permite selecionar dia vencimento, parcela e % desconto da parcela unica para o calculo; \r          +| 
        |                                          |                                          | 2 = permite selecionar parcela inicial e final, % desconto da parcela unica para o calculo                | 
   8980 | j18_utidadosdiver                        | bool                                     | Utiliza dados diversos no calculo de iptu(iptudiversos)                                                   | Utiliza Dados Diversos no Cálculo
   9139 | j18_dadoscertisen                        | int4                                     | Dados da Certidão de Isenção                                                                              | Dados da Certidão de Isenção
   9542 | j18_formatsetor                          | int4                                     | Tipo de validação que vai ser feita para incluir setor aceitar somente numeros ou números e letras        | Permite Digitar para Setor
   9543 | j18_formatquadra                         | int4                                     | Validação feita quando vai incluir uma quadra se aceita apenas números ou números e letras.               | Permite Digitar para Quadra
   9544 | j18_formatlote                           | int4                                     | Validação feita quando vai incluir uma quadra se aceita apenas números ou números e letras.               | Permite Digitar para o Lote
   9762 | j18_utilpontos                           | int4                                     | Utilizar pontuação por construção                                                                         | Utilizar Pontuação por Construção
   9856 | j18_ordendent                            | int4                                     | Ordem no endereco de entrega                                                                              | Ordem no Endereço de Entrega
   9858 | j18_iptuhistisen                         | int8                                     | Código do histórico de cálculo do IPTU                                                                    | Código do histórico de isenção
  10824 | j18_db_sysfuncoes                        | int4                                     | Codigo de controle para identificar a função                                                              | Código Função
  10831 | j18_tipoisen                             | int4                                     | Codigo do tipo de isencao, para isencao automatica                                                        | Código da Isenção
  11059 | j18_perccorrepadrao                      | float8                                   | Percentual de correção                                                                                    | Percentual de Correção
  18859 | j18_templatecertidaoexitencia            | int4                                     | Documento Template                                                                                        | Documento Template
  20545 | j18_templatecertidaoisencao              | int4                                     | Template da Certidão de Isenção                                                                           | Template Certidão Isenção
  21918 | j18_receitacreditorecalculo              | int4                                     | Receita de Crédito utilizada no recálculo                                                                 | Receita de Crédito
  21919 | j18_tipodebitorecalculo                  | int4                                     | Tipo de Débito utilizado no RecÃ¡lculo                                                                    | Tipo de Débito

```

# Exemplo

`select * from cfiptu limit 1`

```sql

-[ RECORD 1 ]-----------------+-----------
j18_anousu                    | 2012
j18_vlrref                    | 95.86
j18_dtoper                    | 2012-01-01
j18_rterri                    | 105
j18_rpredi                    | 105
j18_vencim                    | 16
j18_logradauto                | f
j18_segundavia                | 1
j18_infla                     | REAL
j18_utilizasetfisc            | t
j18_testadanumero             | t
j18_excconscalc               | t
j18_textoprom                 | 
j18_calcvenc                  | 0
j18_utilizaloc                | t
j18_permvenc                  | 0
j18_utidadosdiver             | f
j18_dadoscertisen             | 0
j18_formatsetor               | 0
j18_formatquadra              | 0
j18_formatlote                | 0
j18_utilpontos                | 0
j18_ordendent                 | 5
j18_iptuhistisen              | 1
j18_db_sysfuncoes             | 118
j18_tipoisen                  | 1000
j18_perccorrepadrao           | 0
j18_templatecertidaoexitencia | 
j18_templatecertidaoisencao   | 
j18_receitacreditorecalculo   | 
j18_tipodebitorecalculo       | 

```