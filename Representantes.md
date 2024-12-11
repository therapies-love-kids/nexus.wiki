**Nome na base de dados:** `representantes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | INTEGER | PRIMARY KEY
nome | VARCHAR(64) | NOT NULL
cpf | VARCHAR(11) | UNIQUE
rg | VARCHAR(32) || Inclui também o órgão emissor (opcional)
contatos | VARCHAR(128)