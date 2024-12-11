**Nome na base de dados:** `contratos`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | INTEGER | PRIMARY KEY
paciente_id | INTEGER | FOREIGN KEY, NOT NULL
representante_id | INTEGER | FOREIGN KEY, NOT NULL
tipo | VARCHAR(16) | NOT NULL | Pode ser 'publico' ou 'particular'