# Estrutura

```sql

                         Table "cadastro.lote"
       Column       |       Type       | Collation | Nullable | Default 
--------------------+------------------+-----------+----------+---------
 j34_idbql          | integer          |           | not null | 0
 j34_setor          | character(4)     |           | not null | 
 j34_quadra         | character(4)     |           |          | 
 j34_lote           | character(4)     |           |          | 
 j34_area           | double precision |           |          | 0
 j34_bairro         | integer          |           | not null | 0
 j34_areal          | double precision |           |          | 0
 j34_totcon         | double precision |           |          | 0
 j34_zona           | bigint           |           | not null | 0
 j34_quamat         | integer          |           |          | 0
 j34_areapreservada | double precision |           |          | 
Indexes:
    "lote_idbq_pk" PRIMARY KEY, btree (j34_idbql)
    "lote_lote_in" btree (j34_lote)
    "lote_quadra_in" btree (j34_quadra)
    "lote_setor_in" btree (j34_setor)
Foreign-key constraints:
    "lote_bairro_fk" FOREIGN KEY (j34_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    "lote_setor_fk" FOREIGN KEY (j34_setor) REFERENCES setor(j30_codi) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "bensimoveis" CONSTRAINT "bensimoveis_idbql_fk" FOREIGN KEY (t54_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "carlote" CONSTRAINT "carlote_idbql_fk" FOREIGN KEY (j35_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "contlot" CONSTRAINT "contlot_idbql_fk" FOREIGN KEY (d05_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "habitprogramalote" CONSTRAINT "habitprogramalote_idbql_fk" FOREIGN KEY (ht05_idbql) REFERENCES lote(j34_idbql)
    TABLE "iptubase" CONSTRAINT "iptubase_idbql_fk" FOREIGN KEY (j01_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "lotedist" CONSTRAINT "lotedist_idbql_fk" FOREIGN KEY (j54_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "loteloc" CONSTRAINT "loteloc_idbql_fk" FOREIGN KEY (j06_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "loteloteam" CONSTRAINT "loteloteam_idbql_fk" FOREIGN KEY (j34_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "lotenumero" CONSTRAINT "lotenumero_idbql_fk" FOREIGN KEY (j12_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "lotesetorfiscal" CONSTRAINT "lotesetorfiscal_idbql_fk" FOREIGN KEY (j91_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "obraslote" CONSTRAINT "obraslote_idbql_fk" FOREIGN KEY (ob05_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "tesinter" CONSTRAINT "tesinter_idbql_fk" FOREIGN KEY (j39_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "tesinterlote" CONSTRAINT "tesinterlote_idbql_fk" FOREIGN KEY (j69_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE
    TABLE "testada" CONSTRAINT "testada_idbql_fk" FOREIGN KEY (j36_idbql) REFERENCES lote(j34_idbql) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

-[ RECORD 1 ]-----------------------------------------
codarq      | 19
nomearq     | lote                                    
descricao   | cadastro de Lotes do Municipio
sigla       | j34  
dataincl    | 2003-01-01
rotulo      | Lotes

```

## Campos

```sql

-[ RECORD 1 ]---------------------------------------------------
codcam    | 79
nomecam   | j34_idbql                               
conteudo  | int4                                    
descricao | Código de identificação do lote
rotulo    | Cód. Lote
-[ RECORD 2 ]---------------------------------------------------
codcam    | 80
nomecam   | j34_setor                               
conteudo  | char(4)                                 
descricao | Código do setor onde o lote está localizado
rotulo    | Setor
-[ RECORD 3 ]---------------------------------------------------
codcam    | 81
nomecam   | j34_quadra                              
conteudo  | char(4)                                 
descricao | Identificação da Quadra onde o lote está localizado
rotulo    | Quadra
-[ RECORD 4 ]---------------------------------------------------
codcam    | 82
nomecam   | j34_lote                                
conteudo  | char(4)                                 
descricao | Número Identificação do Lote
rotulo    | Lote
-[ RECORD 5 ]---------------------------------------------------
codcam    | 83
nomecam   | j34_area                                
conteudo  | float8                                  
descricao | Área do lote em metros quadrados
rotulo    | Área m2
-[ RECORD 6 ]---------------------------------------------------
codcam    | 84
nomecam   | j34_bairro                              
conteudo  | int4                                    
descricao | Código do bairro onde o lote está localizado.
rotulo    | Cód. Bairro
-[ RECORD 7 ]---------------------------------------------------
codcam    | 85
nomecam   | j34_areal                               
conteudo  | float8                                  
descricao | Área medida pela prefeitura. Diferente da escritura.
rotulo    | Área Medida
-[ RECORD 8 ]---------------------------------------------------
codcam    | 2379
nomecam   | j34_totcon                              
conteudo  | float8                                  
descricao | Total construído no lote
rotulo    | Total Construído
-[ RECORD 9 ]---------------------------------------------------
codcam    | 2380
nomecam   | j34_zona                                
conteudo  | int8                                    
descricao | Zona Fiscal de enquadramento do lote
rotulo    | Zona Fiscal
-[ RECORD 10 ]--------------------------------------------------
codcam    | 2533
nomecam   | j34_quamat                              
conteudo  | int4                                    
descricao | Número de matrículas cadastradas para este lote.
rotulo    | Matrículas cadastradas
-[ RECORD 11 ]--------------------------------------------------
codcam    | 15148
nomecam   | j34_areapreservada                      
conteudo  | float8                                  
descricao | Area Preservada
rotulo    | Area Preservada

```

# Exemplo

`select * from lote limit 1`

```sql

-[ RECORD 1 ]------+-----
j34_idbql          | 9699
j34_setor          | 9023
j34_quadra         | 4107
j34_lote           | 0639
j34_area           | 735
j34_bairro         | 2
j34_areal          | 0
j34_totcon         | 0
j34_zona           | 35
j34_quamat         | 0
j34_areapreservada | 

```