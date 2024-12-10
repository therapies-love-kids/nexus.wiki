**Nome na base de dados:** `representantes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
representante_id | Int | PRIMARY KEY
nome | String
cpf | String | UNIQUE
rg | String | UNIQUE
contatos | String