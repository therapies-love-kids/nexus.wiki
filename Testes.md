# Entidades

## Paciente

Nome                   | Tipo (Java)  | Descrição
---------------------- | ------------ | ----------
id                     | Int          | 
sexo                   | Char         |
data_nascimento        | LocalDate    |
local_nascimento       | String       |
certidao_nascimento    | String       |
cpf                    | String       |
endereco               | String       |
convenio               | String       |
numero_convenio        | String       |
anotacoes              | String       | Outras informações relevantes sobre o paciente vindas de fora
observacoes            | String       | Outras informações relevantes sobre o paciente vindas de dentro

## Representante

| Nome     | Tipo (Java)  |
| -------- | ------------ |
| id       | Int          |
| nome     | String       |
| cpf      | String       |
| rg       | String       |
| contatos | String       |

## Vínculo

| Nome                   | Tipo (Java)  |
| ---------------------- | ------------ |
| paciente_id            | Int          |
| representante_id       | Int          |
| tipo                   | Char         |

## Contrato

| Nome                   | Tipo (Java)  |
| ---------------------- | ------------ |
| id                     | Int          |
| paciente_id            | Int          |
| representante_id       | Int          |

![diagramas-nexus drawio](https://github.com/user-attachments/assets/82f7b886-8438-4fe3-b39f-1a051d31def2)
