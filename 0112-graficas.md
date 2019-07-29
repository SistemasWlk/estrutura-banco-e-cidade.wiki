# Estrutura

```sql

                      Table "fiscal.graficas"
         Column          |  Type   | Collation | Nullable | Default 
-------------------------+---------+-----------+----------+---------
 y20_grafica             | integer |           | not null | 0
 y20_id_usuario          | integer |           | not null | 0
 y20_data                | date    |           |          | 
 y20_datalimiteimpressao | date    |           |          | 
Indexes:
    "graficas_graf_pk" PRIMARY KEY, btree (y20_grafica)
Foreign-key constraints:
    "graficas_grafica_fk" FOREIGN KEY (y20_grafica) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
    "graficas_id_fk" FOREIGN KEY (y20_id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "aidof" CONSTRAINT "aidof_numcgm_fk" FOREIGN KEY (y08_numcgm) REFERENCES graficas(y20_grafica) MATCH FULL DEFERRABLE
    TABLE "requisicaoaidof" CONSTRAINT "requisicaoaidof_codigografica_fk" FOREIGN KEY (y116_codigografica) REFERENCES graficas(y20_grafica)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                     descricao                     |  dataincl  |             rotulo              
--------+------------------------------------------+---------------------------------------------------+------------+---------------------------------
    613 | graficas                                 | Gráficas autorizadas para emissão de notas ficais | 2005-12-15 | Gráficas Cadastradas no Sistema

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                      descricao                      |             rotulo              
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------+---------------------------------
   4668 | y20_grafica                              | int4                                     | Código da gráfica                                   | Código Gráfica
   4670 | y20_id_usuario                           | int4                                     | Código do usuário que incluiu                       | Usuário
   4669 | y20_data                                 | date                                     | Data da inclusão no sistema                         | Data Inclusão
  19929 | y20_datalimiteimpressao                  | date                                     | Data limite para gráfica imprimir documento fiscal. | Data limite de impressão fiscal

```

# Exemplo

`select * from graficas limit 1`

```sql

-[ RECORD 1 ]-----------+-----------
y20_grafica             | 156741
y20_id_usuario          | 1
y20_data                | 2011-10-12
y20_datalimiteimpressao | 

```