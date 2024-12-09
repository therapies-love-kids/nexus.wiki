# Entidades

## Paciente

| Nome                   | Tipo (Java)  |
| ---------------------- | ------------ |
| ID                     | Int          |
| Sexo                   | Char         |
| Data de nascimento     | LocalDate    |
| Local de nascimento    | String       |
| Certidão de nascimento | String       |
| Idade                  | Int          |
| Endereço               | String       |
| Convênio               | String       |
| Número do convênio     | String       |
| Anotações              | String       |

## Representante

| Nome     | Tipo (Java)  |
| -------- | ------------ |
| ID       | Int          |
| Nome     | String       |
| CPF      | String       |
| RG       | String       |
| Contatos | String       |

## Vínculo

| Nome                   | Tipo (Java)  |
| ---------------------- | ------------ |
| ID_Paciente            | Int          |
| ID_Representante       | Int          |
| Tipo                   | Char         |

## Contrato

| Nome                   | Tipo (Java)  |
| ---------------------- | ------------ |
| ID                     | Int          |
| ID_Paciente            | Int          |
| ID_Representante       | Int          |# 

![diagramas-nexus drawio](https://github.com/user-attachments/assets/82f7b886-8438-4fe3-b39f-1a051d31def2)
