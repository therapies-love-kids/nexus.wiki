**Nome na base de dados:** `pacientes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | INTEGER | PRIMARY KEY
nome | VARCHAR(64) | NOT NULL
sexo | CHAR(1) | NOT NULL | 'm' para masculino e 'f' para feminino
data_nascimento | DATE | NOT NULL
local_nascimento | VARCHAR(64)
certidao_nascimento | VARCHAR(32) | UNIQUE
cpf | VARCHAR(11) | UNIQUE
nome_convenio | VARCHAR(64)
numero_convenio | VARCHAR(32)
cep | VARCHAR(8)
endereco | VARCHAR(128)
anotacoes | TEXT || Outras informações relevantes sobre o paciente vindas de fora
observacoes | TEXT || Outras informações relevantes sobre o paciente vindas de dentro