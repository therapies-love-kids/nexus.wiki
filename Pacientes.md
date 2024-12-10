**Nome na base de dados:** `pacientes`

Atributo | Tipo | Restrições | Descrição
--- | --- | --- | ---
paciente_id | INTEGER | PRIMARY KEY
nome | VARCHAR(50) | NOT NULL
sexo | CHAR(1) | NOT NULL | 'm' para masculino e 'f' para feminino
data_nascimento | DATE | NOT NULL
local_nascimento | VARCHAR(25)
certidao_nascimento | VARCHAR(32) | UNIQUE
cpf | VARCHAR(11) | UNIQUE
cep | VARCHAR(8)
endereco | VARCHAR(100)
convenio | VARCHAR(25)
numero_convenio | ???
anotacoes | VARCHAR(500) || Outras informações relevantes sobre o paciente vindas de fora
observacoes | VARCHAR(500) || Outras informações relevantes sobre o paciente vindas de dentro