**Nome na base de dados:** `vinculos`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
fk_paciente_id | Int | FOREIGN KEY, NOT NULL
fk_representante_id | Int | FOREIGN KEY, NOT NULL
tipo | Char | NOT NULL | 'm' para mãe, 'p' para pai e 'o' para outro