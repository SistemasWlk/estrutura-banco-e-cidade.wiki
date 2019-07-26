# Estrutura

```sql

 codarq |                 nomearq                  |                            descricao                            |  dataincl  |      rotulo      
--------+------------------------------------------+-----------------------------------------------------------------+------------+------------------
    214 | disbanco                                 | Dados dos numeros de bancos que foram recebidos pelos disquetes | 2006-03-23 | Dados do Arquivo

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                            descricao                            |  dataincl  |      rotulo      
--------+------------------------------------------+-----------------------------------------------------------------+------------+------------------
    214 | disbanco                                 | Dados dos numeros de bancos que foram recebidos pelos disquetes | 2006-03-23 | Dados do Arquivo

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                  descricao                                   |        rotulo        
--------+------------------------------------------+------------------------------------------+------------------------------------------------------------------------------+----------------------
    365 | k00_numbco                               | varchar(20)                              | numero do banco                                                              | numero do banco
    586 | k15_codbco                               | int4                                     | codigo do banco                                                              | Banco
    587 | k15_codage                               | char(5)                                  | codigo da agencia                                                            | Agência
   1179 | codret                                   | int4                                     | Codigo para identificar o arquivo de retorno                                 | Código
   1184 | dtarq                                    | date                                     | Data do registro do banco                                                    | Dt. Arquivo
   1185 | dtpago                                   | date                                     | Data em que o contribuinte pagou no banco                                    | Dt Pagamento
   1186 | vlrpago                                  | float8                                   | valor pago pelo contribuinte no banco                                        | Valor pago
   1187 | vlrjuros                                 | float8                                   | valor dos juros pago pelo contribuinte no banco                              | Valor juros
   1188 | vlrmulta                                 | float8                                   | Valor da multa paga pelo contribuinte no banco                               | Valor Multa
   1189 | vlracres                                 | float8                                   | valor dos acrescimos pago pelo contribuinte no banco                         | valor dos acrescimos
   1190 | vlrdesco                                 | float8                                   | Valor do desconto no pagamento do banco                                      | Valor desconto
   1191 | vlrtot                                   | float8                                   | Soma do valor pago + acrescimos - desconto                                   | Total Pago
   1192 | cedente                                  | varchar(10)                              | Código do cedente                                                            | Cedente
   1199 | vlrcalc                                  | float8                                   | valor calculado para conferencia dos valores retornados pelo banco           | valor calculado
   1201 | idret                                    | int4                                     | Campo para identificar cada registro do arquivo de retorno do banco          | Id Ret.
   1903 | classi                                   | bool                                     | Indica se número de banco do arquivo retorno já esta classificado a receita. | Class
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito                               | Numpre
    362 | k00_numpar                               | int4                                     | Número que identifica a Parcela de um determinado débito                     | Parcela
   2401 | convenio                                 | varchar(100)                             | Codigo do convenio para gerar codigo de barras.                              | Convênio
   9996 | instit                                   | int4                                     | Instituição                                                                  | Instituição
  19219 | dtcredito                                | date                                     | Data de crédito do pagamento                                                 | Data de Crédito

```

# Exemplo

`select * from disbanco limit 1`

```sql

-[ RECORD 1 ]-----------------
k00_numbco | 00000000093278809
k15_codbco | 409
k15_codage | 0334      
codret     | 1
dtarq      | 2009-08-21
dtpago     | 2009-08-19
vlrpago    | 6000
vlrjuros   | 0
vlrmulta   | 0
vlracres   | 1
vlrdesco   | 0
vlrtot     | 6000
cedente    | 
vlrcalc    | 6000
idret      | 1
classi     | t
k00_numpre | 1222594
k00_numpar | 1
convenio   | 
instit     | 1
dtcredito  | 

```