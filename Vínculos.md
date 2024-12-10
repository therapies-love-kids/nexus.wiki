**Nome na base de dados:** `vinculos`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
paciente_id | INTEGER | FOREIGN KEY, NOT NULL
representante_id | INTEGER | FOREIGN KEY, NOT NULL
tipo | CHAR(1) | NOT NULL | 'm' para mãe, 'p' para pai e 'o' para outro