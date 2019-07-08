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