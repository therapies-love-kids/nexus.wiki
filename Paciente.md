**Nome na base de dados:** `pacientes`

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
codigo | VARCHAR(16) | NOT NULL, UNIQUE | Utilizado para facilitar a identificação do paciente, utiliza o formato 'UUUYYMMDDHHNNZ', onde UUU correspone à unidade onde foi cadastrado, YY o ano, MM o mês, DD o dia, HH a hora, NN o minuto e Z o dígito mais à esquerda do milissegundo
nome | VARCHAR(64) | NOT NULL
nome_curto | VARCHAR(32) | UNIQUE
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