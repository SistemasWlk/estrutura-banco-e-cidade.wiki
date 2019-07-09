# Estrutura

```sql

                 Table "cadastro.iptubaixa"
   Column    |     Type     | Collation | Nullable | Default 
-------------+--------------+-----------+----------+---------
 j02_matric  | integer      |           | not null | 0
 j02_dtbaixa | date         |           |          | 
 j02_motivo  | text         |           |          | 
 j02_usuario | integer      |           | not null | 0
 j02_data    | date         |           |          | 
 j02_hora    | character(5) |           |          | 
Indexes:
    "iptubaixa_matr_pk" PRIMARY KEY, btree (j02_matric)
Foreign-key constraints:
    "iptubaixa_matric_fk" FOREIGN KEY (j02_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
    "iptubaixa_usuario_fk" FOREIGN KEY (j02_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "iptubaixaproc" CONSTRAINT "iptubaixaproc_matric_fk" FOREIGN KEY (j03_matric) REFERENCES iptubaixa(j02_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |           descricao            | sigla |  dataincl  |             rotulo             
--------+------------------------------------------+--------------------------------+-------+------------+--------------------------------
   1693 | iptubaixa                                | Tabela das baixas de matricula | j02   | 2007-01-31 | Tabela das baixas de matricula

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                       descricao                                       |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------------------------------+---------------------
   9868 | j02_matric                               | int4                                     | Codigo da matrícula do imovel para identificar o proprietário de um determinado lote. | Matrícula do Imóvel
   9870 | j02_dtbaixa                              | date                                     | Data da baixa                                                                         | Data
   9869 | j02_motivo                               | text                                     | Motivo da baixa                                                                       | Motivo da baixa
   9871 | j02_usuario                              | int4                                     | codigo do usuario                                                                     | Cod. Usuário
   9872 | j02_data                                 | date                                     | Data que foi efetuado o procedimento no sistema                                       | Data
   9873 | j02_hora                                 | char(5)                                  | Hora                                                                                  | Hora

```

# Exemplo

`select * from iptubaixa limit 1`

```sql

j02_matric  | 106989
j02_dtbaixa | 2011-01-01
j02_motivo  | baixa automÃ¡tica migraÃ§Ã£o - status SITM desativado
j02_usuario | 1
j02_data    | 2011-01-01
j02_hora    | 00:00

```