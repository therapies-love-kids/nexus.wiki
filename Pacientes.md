**Nome na base de dados:** `pacientes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | INTEGER | PRIMARY KEY
nome | VARCHAR(64) | NOT NULL
sexo | VARCHAR(16) | NOT NULL | Pode ser 'Masculino' ou 'Feminino'
data_nascimento | DATE | NOT NULL
local_nascimento | VARCHAR(64)
certidao_nascimento | VARCHAR(32) | UNIQUE
cpf | VARCHAR(16) | UNIQUE
convenio | VARCHAR(32)
numero_convenio | VARCHAR(32)
cep | VARCHAR(8)
endereco | VARCHAR(128)
anotacoes | TEXT || Outras informações relevantes sobre o paciente vindas de fora
observacoes | TEXT || Outras informações relevantes sobre o paciente vindas de dentro