O ecossistema **Nexus** é formado pelo **NexusCore**, que corresponde ao back-end, e diversos módulos front-end que se comunicam com ele por meio de uma API.

## Banco de dados

O Nexus utiliza um banco de dados PostgreSQL, com o qual apenas o NexusCore se comunica diretamente.

## NexusCore (back-end)

O NexusCore é uma aplicação Spring Boot dividida em 3 camadas: Repository, Service e Controller.

### Repository

Essa é a camada que se comunica diretamente com o banco de dados. Ela é responsável pelo mapeamento objeto-relacional. Também é chamada de camada "DAO".

### Service

Essa é a camada intermediária entre a API e a camada Repository. Ela é responsável pelo processamento das requisições feitas pela API.

### Controller

Essa é a camada intermediária entre o cliente e a camada Service. Ela é responsável por expor uma API RESTful.