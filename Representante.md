**Nome na base de dados:** `representantes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | INTEGER | PRIMARY KEY
nome | VARCHAR(64) | NOT NULL
estado_civil | VARCHAR(16) | NOT NULL | Pode ser "Solteiro", "Casado", "Separado", "Divorciado" ou "Viúvo"
cpf | VARCHAR(16) | UNIQUE
rg | VARCHAR(32) || Inclui também o órgão emissor (opcional)
contatos | VARCHAR(128)