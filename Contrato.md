**Nome na base de dados:** `contratos`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
paciente_id | INTEGER | FOREIGN KEY, NOT NULL
representante_id | INTEGER | FOREIGN KEY, NOT NULL
convenio | BOOLEAN | NOT NULL