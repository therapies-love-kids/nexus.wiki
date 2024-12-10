**Nome na base de dados:** `representantes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
representante_id | INTEGER | PRIMARY KEY
nome | VARCHAR(50)
cpf | VARCHAR(11) | UNIQUE
rg | VARCHAR(7) | UNIQUE
contatos | VARCHAR(100)