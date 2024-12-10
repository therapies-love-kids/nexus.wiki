**Nome na base de dados:** `pacientes`

Atributo | Tipo | Restrições | Descrição
--- | --- | --- | ---
paciente_id | Int | PRIMARY KEY
nome | String | NOT NULL
sexo | Char | NOT NULL | 'm' para masculino e 'f' para feminino
data_nascimento | LocalDate | NOT NULL
local_nascimento | String
certidao_nascimento | String | UNIQUE
cpf | String | UNIQUE
endereco | String
convenio | String
numero_convenio | String
anotacoes | String || Outras informações relevantes sobre o paciente vindas de fora
observacoes | String || Outras informações relevantes sobre o paciente vindas de dentro