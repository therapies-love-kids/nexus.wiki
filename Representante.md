**Nome na base de dados:** `representantes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
estado_civil | VARCHAR(16) | NOT NULL | Pode ser "Solteiro", "Casado", "Divorciado" ou "Viúvo"
cpf | VARCHAR(16) | UNIQUE
rg | VARCHAR(32) || 
contatos | VARCHAR(128)