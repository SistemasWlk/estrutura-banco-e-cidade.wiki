# Estrutura

```sql

                           Table "itbi.itbirural"
      Column      |          Type          | Collation | Nullable | Default 
------------------+------------------------+-----------+----------+---------
 it18_guia        | bigint                 |           | not null | 0
 it18_frente      | double precision       |           |          | 
 it18_fundos      | double precision       |           |          | 
 it18_prof        | double precision       |           |          | 
 it18_localimovel | character varying(100) |           |          | 
 it18_distcidade  | double precision       |           |          | 
 it18_nomelograd  | character varying(50)  |           |          | 
 it18_area        | double precision       |           |          | 
 it18_coordenadas | character varying(50)  |           |          | 
Indexes:
    "itbirural_guia_pk" PRIMARY KEY, btree (it18_guia)
Foreign-key constraints:
    "itbirural_guia_fk" FOREIGN KEY (it18_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao        |  dataincl  |         rotulo         
--------+------------------------------------------+------------------------+------------+------------------------
    935 | itbirural                                | cadastro de itbi rural | 2004-11-01 | cadastro de itbi rural

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------+------------------------
   5840 | it18_guia                                | int8                                     | Número da guia de ITBI | Número da guia de ITBI
   5843 | it18_frente                              | float8                                   | Frente                 | Frente
   5844 | it18_fundos                              | float8                                   | Fundos                 | Fundos
   5845 | it18_prof                                | float8                                   | Profundidade           | Profundidade
  13526 | it18_localimovel                         | varchar(100)                             | Localização do Imóvel  | Localização do Imóvel
  13527 | it18_distcidade                          | float4                                   | Distância da Cidade    | Distância da Cidade
  13528 | it18_nomelograd                          | varchar(50)                              | Nome do Logradouro     | Nome do Logradouro
  13529 | it18_area                                | float4                                   | Área Total             | Área Total
  15481 | it18_coordenadas                         | varchar(50)                              | Longitude/Latitude     | Longitude/Latitude

```

# Exemplo

`select * from itbirural limit 1`

```sql

-[ RECORD 1 ]----+-------
it18_guia        | 538415
it18_frente      | 
it18_fundos      | 
it18_prof        | 
it18_localimovel | 
it18_distcidade  | 
it18_nomelograd  | 
it18_area        | 
it18_coordenadas | 

```