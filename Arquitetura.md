O ecossistema Nexus é formado pelo NexusCore, que corresponde ao back-end, e diversos módulos front-end que se comunicam com ele por meio de uma API.

## Banco de dados

O Nexus utiliza um banco de dados PostgreSQL, com o qual apenas o NexusCore se comunica diretamente.

## NexusCore

O NexusCore é uma aplicação Spring Boot dividida em 3 camadas: Repository, Service e Controller. 

### Repository

Essa é a camada que se comunica diretamente com o banco de dados. Ela é responsável pelo mapeamento objeto-relacional. Também é chamada de camada "DAO".

### Service

Essa é a camada intermediária entre a API e a camada Repository. Ela é responsável pelo processamento das requisições feitas pela API.

### Controller

Essa é a camada intermediária entre o cliente e a camada Service. Ela é responsável por expor uma API RESTful.

## Front-end

O Nexus possui múltiplas aplicações front-end, chamados de "módulos", que se comunicam com o banco de dados por meio da API do NexusCore. Tratam-se, em princípio, de aplicações Web que podem ser acessadas apenas em uma rede interna, mas não há nada que realmente impeça que um módulo seja, por exemplo, uma aplicação standalone escrita em C#, desde que ele seja capaz de se comunicar com o back-end através da API.

### Recepção

O módulo da recepção é uma aplicação Web escrita em TypeScript utilizando o framework React juntamente com TailwindCSS, daisyUI e outras ferramentas.

### RH

O módulo da RH original é uma aplicação Web escrita em TypeScript utilizando os framework React e Electron.

![Arquitetura](https://github.com/therapies-love-kids/nexus/blob/main/docs/arquitetura.png?raw=true)