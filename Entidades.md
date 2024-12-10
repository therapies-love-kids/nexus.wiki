# Paciente

Atributo | Tipo (Java) | Descrição
--- | --- | ---
id (PK) | Int |
nome | String |
sexo | Char | 'm' para masculino e 'f' para feminino
data_nascimento | LocalDate |
local_nascimento | String |
certidao_nascimento | String |
cpf | String |
endereco | String |
convenio | String |
numero_convenio | String |
anotacoes | String | Outras informações relevantes sobre o paciente vindas de fora
observacoes | String | Outras informações relevantes sobre o paciente vindas de dentro

# Representante

| Nome | Tipo (Java) |
| --- | --- |
| id | Int |
| nome | String |
| cpf | String |
| rg | String |
| contatos | String |

# Vínculo

| Nome | Tipo (Java) | Descrição
| --- | --- | ---
| fk_paciente_id (FK) | Int |
| representante_id (FK) | Int |
| tipo | Char | 'm' para mãe, 'p' para pai e 'o' para outro

# Contrato

| Nome | Tipo (Java) |
| --- | --- |
| id (PK) | Int |
| fk_paciente_id (FK) | Int |
| fk_representante_id (FK) | Int |

![diagramas-nexus drawio](https://github.com/user-attachments/assets/82f7b886-8438-4fe3-b39f-1a051d31def2)


- [Profissional](https://github.com/therapies-love-kids/nexus/wiki/Profissional)