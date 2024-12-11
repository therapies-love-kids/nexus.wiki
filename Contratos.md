**Nome na base de dados:** `contratos`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | INTEGER | PRIMARY KEY
paciente_id | INTEGER | FOREIGN KEY
representante_id | INTEGER | FOREIGN KEY
tipo | VARCHAR(7) | | Pode ser 'publico' ou 'privado'