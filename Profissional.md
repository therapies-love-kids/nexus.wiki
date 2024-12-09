# Atributos

Nome | Nome (BD + Código) | Tipo
-- | -- | --
ID | id | Chave primária
Nome | nome |  
Data de nascimento | data_nascimento |  
CPF | cpf |  
Senha | senha |  
Foto | foto |  
Data de ingresso | data_ingresso |  
Data de saída ? | data_saida |  
Hora de entrada | hora_entrada |  
Hora de saída | hora_saida |  
Status | status1 |  
Departamento | fk_departamento_id | Chave estrangeira
Empresa | fk_empresa_id | Chave estrangeira
Unidade | fk_unidade_id | Chave estrangeira
Cargo / Função ? | fk_cargo_id | Chave estrangeira

> [!NOTE]
> O atributo “status1” possui tal nome devido ao fato de que “status” é uma palavra reservada do PostgreSQL e, portanto, não pode ser utilizada para nomear tabelas ou colunas.

# API

## Criar profissional

- **Método:** POST
- **Endpoint:** `/profissionais`
- **Retorno:** Profissional criado

## **Listar Todos os Profissionais**

- **Método:** GET
- **Endpoint:** `/profissionais`
- **Retorno:** Todos os profissionais

## **Obter Profissional por ID**

- **Método:** GET
- **Endpoint:** `/profissionais/{id}`
- **Retorno:** Profissional com ID informado

## **Obter Profissional por CPF**

- **Método:** GET
- **Endpoint:** `/profissionais/{cpf}`
- **Retorno:** Profissional com CPF informado

## **Atualizar Profissional por ID**

- **Método:** PUT
- **Endpoint:** `/profissionais/{id}`
- **Retorno:** Profissional com ID informado atualizado

## **Atualizar Profissional por CPF**

- **Método:** PUT
- **Endpoint:** `/profissionais/{cpf}`
- **Retorno:** Profissional com CPF informado atualizado

## **Ativar Profissional por ID**

- **Método:** PUT
- **Endpoint:** `/profissionais/{id}/ativar`
- **Retorno:** Profissional com ID informado ativado

## **Ativar Profissional por CPF**

- **Método:** PUT
- **Endpoint:** `/profissionais/{cpf}/ativar`
- **Retorno:** Profissional com CPF informado ativado

## **Inativar Profissional por ID**

- **Método:** PUT
- **Endpoint:** `/profissionais/{id}/inativar`
- **Retorno:** Profissional com ID informado inativado

## **Inativar Profissional por CPF**

- **Método:** PUT
- **Endpoint:** `/profissionais/{cpf}/inativar`
- **Retorno:** Profissional com CPF informado inativado

## **Deletar Profissional por ID**

- **Método:** DELETE
- **Endpoint:** `/profissionais/{id}`
- **Retorno:** Profissional com ID informado apagado

## **Deletar Profissional por CPF**

- **Método:** DELETE
- **Endpoint:** `/profissionais/{cpf}`
- **Retorno:** Profissional com CPF informado apagado
