**Nome na base de dados:** `pacientes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
codigo | VARCHAR(16) | UNIQUE | Gerado automaticamente, é uma espécie de "segundo ID", semelhante ao número de uma carteirinha, que segue o formato 'YYMMDD-CCCCCC", onde YY é o ano de geração, MM o mês, DD o dia e CCCCCC o ID "real" do paciente, precedido por quantos zeros for necessário.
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
anotacoes | TEXT || Informações extras relevantes sobre o paciente vindas de fora
observacoes | TEXT || Informações extras relevantes sobre o paciente vindas de dentro