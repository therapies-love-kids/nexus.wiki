> [!NOTE]
> Todas as entidades possuem uma coluna `ativo`, do tipo `Boolean` e com as restrições `NOT NULL DEFAULT true`. Seu objetivo é possibilitar a ativação e inativação dos dados, tornando assim desnecessária, na maioria dos casos, a exclusão de registros.

> [!TIP]
> Os tipos dos dados mostrados correspondem àqueles das classes `@Model` Java. Para saber quais são os tipos dos dados mapeados em SQL, acesse [este link](https://www.geeksforgeeks.org/hibernate-types-of-mapping/).

- [Pacientes](https://github.com/therapies-love-kids/nexus/wiki/Pacientes)
- [Representante]()
- [Vínculo]()
- [Contrato]()

# Paciente

Atributo | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | Int | PRIMARY KEY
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

# Representante

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | Int | PRIMARY KEY
nome | String |
cpf | String | UNIQUE
rg | String | UNIQUE
contatos | String |

# Vínculo

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
fk_paciente_id | Int | FOREIGN KEY, NOT NULL
fk_representante_id | Int | FOREIGN KEY, NOT NULL
tipo | Char | NOT NULL | 'm' para mãe, 'p' para pai e 'o' para outro

# Contrato

Nome | Tipo | Restrições | Descrição
--- | --- | --- | ---
id | Int | PRIMARY KEY
fk_paciente_id | Int | FOREIGN KEY
fk_representante_id | Int | FOREIGN KEY

![diagramas-nexus drawio](https://github.com/user-attachments/assets/82f7b886-8438-4fe3-b39f-1a051d31def2)

- [Profissional](https://github.com/therapies-love-kids/nexus/wiki/Profissional)