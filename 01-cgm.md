# Estrutura

```sql

                            Table "protocolo.cgm"
      Column       |          Type          | Collation | Nullable | Default 
-------------------+------------------------+-----------+----------+---------
 z01_numcgm        | integer                |           | not null | 0
 z01_nome          | character varying(40)  |           |          | 
 z01_ender         | character varying(100) |           |          | 
 z01_numero        | integer                |           |          | 0
 z01_compl         | character varying(100) |           |          | 
 z01_bairro        | character varying(40)  |           |          | 
 z01_munic         | character varying(40)  |           |          | 
 z01_uf            | character varying(2)   |           |          | 
 z01_cep           | character varying(8)   |           |          | 
 z01_cxpostal      | character varying(20)  |           |          | 
 z01_cadast        | date                   |           |          | 
 z01_telef         | character varying(20)  |           |          | 
 z01_ident         | character varying(20)  |           |          | 
 z01_login         | integer                |           |          | 0
 z01_incest        | character varying(15)  |           |          | 
 z01_telcel        | character varying(20)  |           |          | 
 z01_email         | character varying(100) |           |          | 
 z01_endcon        | character varying(100) |           |          | 
 z01_numcon        | integer                |           |          | 0
 z01_comcon        | character varying(20)  |           |          | 
 z01_baicon        | character varying(40)  |           |          | 
 z01_muncon        | character varying(40)  |           |          | 
 z01_ufcon         | character varying(2)   |           |          | 
 z01_cepcon        | character varying(8)   |           |          | 
 z01_cxposcon      | character varying(20)  |           |          | 
 z01_telcon        | character varying(20)  |           |          | 
 z01_celcon        | character varying(20)  |           |          | 
 z01_emailc        | character varying(100) |           |          | 
 z01_nacion        | integer                |           |          | 0
 z01_estciv        | integer                |           |          | 0
 z01_profis        | character varying(40)  |           |          | 
 z01_tipcre        | integer                |           |          | 0
 z01_cgccpf        | character varying(14)  |           |          | 
 z01_fax           | character varying(20)  |           |          | 
 z01_nasc          | date                   |           |          | 
 z01_pai           | character varying(40)  |           |          | 
 z01_mae           | character varying(40)  |           |          | 
 z01_sexo          | character varying(1)   |           |          | 
 z01_ultalt        | date                   |           |          | 
 z01_contato       | character varying(40)  |           |          | 
 z01_hora          | character varying(5)   |           |          | 
 z01_nomefanta     | character varying(100) |           |          | 
 z01_cnh           | character varying(20)  |           |          | 
 z01_categoria     | character varying(2)   |           |          | 
 z01_dtemissao     | date                   |           |          | 
 z01_dthabilitacao | date                   |           |          | 
 z01_nomecomple    | character varying(100) |           |          | 
 z01_dtvencimento  | date                   |           |          | 
 z01_dtfalecimento | date                   |           |          | 
 z01_escolaridade  | character varying(50)  |           |          | 
 z01_naturalidade  | character varying(100) |           |          | 
 z01_identdtexp    | date                   |           |          | 
 z01_identorgao    | character varying(50)  |           |          | 
 z01_trabalha      | boolean                |           |          | false
 z01_renda         | double precision       |           |          | 
 z01_localtrabalho | character varying(100) |           |          | 
 z01_pis           | character varying(11)  |           |          | 
 z01_obs           | text                   |           |          | 
Indexes:
    "cgm_numc_pk" PRIMARY KEY, btree (z01_numcgm)
    "cgm_cgccpf_in" btree (z01_cgccpf)
    "cgm_nome2_in" btree (z01_nome)
    "cgm_nome_in" btree (z01_nome varchar_pattern_ops)
Triggers:
    tg_cgm_altexc AFTER DELETE OR UPDATE ON cgm FOR EACH ROW EXECUTE PROCEDURE fc_cgm_altexc()
    tg_cgmendereco_incalt AFTER INSERT OR UPDATE ON cgm FOR EACH ROW EXECUTE PROCEDURE fc_cgmendereco_incalt()

```

# Dados sobre Estrutura

## Tabela

```sql
 codarq |                 nomearq                  |                                                                descricao                                                                 | sigla |  dataincl  |             rotulo             
--------+------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------+-------+------------+--------------------------------
     42 | cgm                                      | Cadastro geral do municipio, nesta tabela sao cadastradas todas as pessoas fisicas e juridicas que tenham algum vínculo com o município. | z01   | 2014-02-27 | Cadastro Geral de Contribuinte

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                     descricao                                     |        rotulo         
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------+-----------------------
    216 | z01_numcgm                               | int4                                     | Numero de Identificação do Contribuinte ou Empresa no Cadastro geral do Município | Numcgm
    217 | z01_nome                                 | varchar(40)                              | Nome da pessoa ou Razao Social se for Empresa                                     | Nome/Razão Social
    218 | z01_ender                                | varchar(100)                             | Endereço                                                                          | Endereço
    732 | z01_numero                               | int4                                     | Numero do endereco                                                                | Número
    733 | z01_compl                                | varchar(100)                             | Complemento do numero do endereco                                                 | Complemento
    227 | z01_bairro                               | varchar(40)                              | Bairro                                                                            | Bairro
    219 | z01_munic                                | varchar(40)                              | Município                                                                         | Município
    220 | z01_uf                                   | varchar(2)                               | Unidade Federativa (estado)                                                       | UF
    221 | z01_cep                                  | varchar(8)                               | CEP                                                                               | CEP
    738 | z01_cxpostal                             | varchar(20)                              | Caixa postal do contribuinte cadastrado                                           | Caixa Postal
    222 | z01_cadast                               | date                                     | Dia em que este registro foi cadastrado                                           | Data do cadastramento
    223 | z01_telef                                | varchar(20)                              | Telefone                                                                          | Telefone
    224 | z01_ident                                | varchar(20)                              | Identidade (pessoa fisica)                                                        | Identidade
    226 | z01_login                                | int4                                     | Login do usuario que cadastrou este registro                                      | Login
    228 | z01_incest                               | varchar(15)                              | Inscrição Estadual (pessoa juridica)                                              | Inscrição Estadual
    229 | z01_telcel                               | varchar(20)                              | Telefone Celular                                                                  | Celular
    230 | z01_email                                | varchar(100)                             | email                                                                             | email
    231 | z01_endcon                               | varchar(100)                             | Endereco Comercial                                                                | Endereco Comercial
    734 | z01_numcon                               | int4                                     | Numero do endereco comercial                                                      | Numero
    735 | z01_comcon                               | varchar(20)                              | Complemento do numero do endereco comercial                                       | Complemento
    233 | z01_baicon                               | varchar(40)                              | Bairro do endereco comercial                                                      | Bairro
    232 | z01_muncon                               | varchar(40)                              | Municipio do endereco comercial                                                   | Municipio Comercial
    234 | z01_ufcon                                | varchar(2)                               | Estado do endereco comercial para localização do contribuinte                     | Estado Comercial
    235 | z01_cepcon                               | varchar(8)                               | CEP do endereco comercial                                                         | CEP 
    739 | z01_cxposcon                             | varchar(20)                              | caixa postal do endereco comercial do contribuinte                                | Caixa Postal
    236 | z01_telcon                               | varchar(20)                              | Telefone comercial                                                                | Telefone comercial
    237 | z01_celcon                               | varchar(20)                              | Celular comercial                                                                 | Celular comercial
    238 | z01_emailc                               | varchar(100)                             | email comercial                                                                   | email comercial
    239 | z01_nacion                               | int4                                     | Codigo da nacionalidade                                                           | Nacionalidade
    240 | z01_estciv                               | int4                                     | Estado civil (pessoa fisica)                                                      | Estado civil
    241 | z01_profis                               | varchar(40)                              | Profissao (pessoa fisica)                                                         | Profissão
    242 | z01_tipcre                               | int4                                     | 1=administracao publica\r                                                        +| Tipo de credor
        |                                          |                                          | 2=privada                                                                         | 
   1126 | z01_cgccpf                               | varchar(14)                              | Código do CNPJ quando empresa ou Código do CPF quando pessoa física               | CNPJ/CPF
   6736 | z01_fax                                  | varchar(20)                              | Fax                                                                               | Fax
   6737 | z01_nasc                                 | date                                     | Data de Nascimento                                                                | Nascimento
   6738 | z01_pai                                  | varchar(40)                              | Pai                                                                               | Pai
   6739 | z01_mae                                  | varchar(40)                              | Mãe                                                                               | Mãe
   6740 | z01_sexo                                 | varchar(1)                               | Sexo                                                                              | Sexo
   6741 | z01_ultalt                               | date                                     | Última Alteração                                                                  | Última Alteração
   6742 | z01_contato                              | varchar(40)                              | Contato,nome do responsavel.                                                      | Contato
   6743 | z01_hora                                 | varchar(5)                               | Hora do Cadastramento                                                             | Hora do Cadastramento
   6749 | z01_nomefanta                            | varchar(100)                             | Nome Fantasia da empresa                                                          | Nome Fantasia
   7294 | z01_cnh                                  | varchar(20)                              | Número da carteira de motorista                                                   | CNH
   7295 | z01_categoria                            | varchar(2)                               | Categoria da carteira de motorista                                                | Categoria CNH
   7296 | z01_dtemissao                            | date                                     | Data emissao da carteira de motorista                                             | Emissão CNH
   7297 | z01_dthabilitacao                        | date                                     | Data da primeira CNH                                                              | Primeira CNH
   7309 | z01_nomecomple                           | varchar(100)                             | Nome Completo                                                                     | Nome Completo
   7344 | z01_dtvencimento                         | date                                     | Data Vencimento CNH                                                               | Vencimento CNH
  14490 | z01_dtfalecimento                        | date                                     | Falecimento                                                                       | Falecimento
  17088 | z01_escolaridade                         | varchar(50)                              | Escolaridade                                                                      | Escolaridade
  17087 | z01_naturalidade                         | varchar(100)                             | Naturalidade                                                                      | Naturalidade
  17086 | z01_identdtexp                           | date                                     | Data de Expedição                                                                 | Data Expedição
  17085 | z01_identorgao                           | varchar(50)                              | Orgao emisso                                                                      | Orgão Emissor
  17101 | z01_localtrabalho                        | varchar(100)                             | Local de Trabalho                                                                 | Local de Trabalho
  17100 | z01_renda                                | float4                                   | Renda                                                                             | Renda
  17099 | z01_trabalha                             | bool                                     | Trabalha                                                                          | Trabalha
  17520 | z01_pis                                  | varchar(11)                              | Pis/Pasep/CI                                                                      | Pis/Pasep/CI
  18201 | z01_obs                                  | text                                     | Observações                                                                       | Observações


```

# Exemplo

`select * from cgm limit 1`

```sql
-[ RECORD 1 ]-----+-------------------------------------
z01_numcgm        | 114028
z01_nome          | BERARDO ASSESSORIA CONTABIL LTDA
z01_ender         | JOAO DOS SANTOS LEAL
z01_numero        | 64
z01_compl         | 
z01_bairro        | CENTRO
z01_munic         | MARICA
z01_uf            | RJ
z01_cep           | 24900760
z01_cxpostal      | 
z01_cadast        | 2011-10-12
z01_telef         | (21) 2637-3037t
z01_ident         | 
z01_login         | 23252
z01_incest        | 
z01_telcel        | 
z01_email         | neamotta@berardocontabilidade.com.br
z01_endcon        | 
z01_numcon        | 0
z01_comcon        | 
z01_baicon        | 
z01_muncon        | 
z01_ufcon         | 
z01_cepcon        | 
z01_cxposcon      | 
z01_telcon        | 
z01_celcon        | 
z01_emailc        | lberardo@berardocontabilidade.com.br
z01_nacion        | 0
z01_estciv        | 0
z01_profis        | 
z01_tipcre        | 0
z01_cgccpf        | 08602127000192
z01_fax           | 
z01_nasc          | 
z01_pai           | 
z01_mae           | 
z01_sexo          | 
z01_ultalt        | 2019-03-08
z01_contato       | 
z01_hora          | 10:38
z01_nomefanta     | BERARDO CONTABILIDADE
z01_cnh           | 
z01_categoria     | 
z01_dtemissao     | 
z01_dthabilitacao | 
z01_nomecomple    | BERARDO ASSESSORIA CONTABIL LTDA
z01_dtvencimento  | 
z01_dtfalecimento | 
z01_escolaridade  | 
z01_naturalidade  | 
z01_identdtexp    | 
z01_identorgao    | 
z01_trabalha      | f
z01_renda         | 
z01_localtrabalho | 
z01_pis           | 
z01_obs           | HORÁRIO COMERCIAL (DE 8H ATÉ 18H)

```