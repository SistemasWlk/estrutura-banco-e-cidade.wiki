# Estrutura

```sql

                        Table "cadastro.face"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j37_face   | integer               |           | not null | 0
 j37_setor  | character(4)          |           | not null | 
 j37_quadra | character(4)          |           |          | 
 j37_codigo | integer               |           | not null | 0
 j37_lado   | character(1)          |           |          | 
 j37_valor  | double precision      |           |          | 0
 j37_exten  | double precision      |           |          | 0
 j37_profr  | double precision      |           |          | 0
 j37_outros | character varying(40) |           |          | 
 j37_vlcons | double precision      |           |          | 0
 j37_zona   | integer               |           |          | 0
 j37_cep    | character varying(8)  |           |          | 
Indexes:
    "face_face_pk" PRIMARY KEY, btree (j37_face)
    "face_se_qu_co_in" UNIQUE, btree (j37_setor, j37_quadra, j37_codigo)
Foreign-key constraints:
    "face_codigo_fk" FOREIGN KEY (j37_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE
    "face_setor_fk" FOREIGN KEY (j37_setor) REFERENCES setor(j30_codi) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "carface" CONSTRAINT "carface_face_fk" FOREIGN KEY (j38_face) REFERENCES face(j37_face) MATCH FULL DEFERRABLE
    TABLE "facevalor" CONSTRAINT "facevalor_face_fk" FOREIGN KEY (j81_face) REFERENCES face(j37_face) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

