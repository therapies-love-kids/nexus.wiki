**Nome na base de dados:** `vinculos`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
paciente_id | INTEGER | FOREIGN KEY, NOT NULL
representante_id | INTEGER | FOREIGN KEY, NOT NULL
tipo | VARCHAR(5) | NOT NULL | Pode ser 'mae', 'pai' ou 'outro'