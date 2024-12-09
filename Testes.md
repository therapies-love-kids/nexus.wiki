# Entidades

## Paciente

| Nome                   | Tipo (Java)  |
| ---------------------- | ------------ |
| ID                     | Int          |
| Sexo                   | String       |
| Data de nascimento     | LocalDate    |
| Local de nascimento    | String       |
| Certidão de nascimento | String       |
| Idade                  | Int          |
| Endereço               | String       |
| Convênio               | String       |
| Número do convênio     | String       |
| Anotações              | String       |

## Representante

- ID
- Nome
- CPF
- RG
- Contatos

## Vínculo

- ID (Paciente)
  - Número
- ID (Representante)
  - Número
- Tipo
  - 'M' para mãe, 'P' para pai ou 'O' outro

## Contrato

- ID
- ID (Paciente)
- ID (Representante)

![diagramas-nexus drawio](https://github.com/user-attachments/assets/82f7b886-8438-4fe3-b39f-1a051d31def2)

