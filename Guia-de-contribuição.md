# Instalação

## Back-end

Conforme descrito no artigo sobre a arquitetura do projeto, todo o ecossistema Nexus compartilha um único back-end, responsável por expor uma API RESTful.

## Front-end

### Recepção

### RH

# Commits

## Conteúdo

O ideal é que cada commit contenha modificações relacionadas a apenas um _assunto_, devendo-se assim evitar ao máximo a realização de commits com alterações não relacionadas entre si.

## Mensagens

Todas as mensagens de commit devem seguir o seguinte formato:

```<tipo>: <assunto>```

### Tipos

Um commit sempre deverá pertencer a um dos quatro tipos seguintes:

* `ADD` - Adição
* `MOD` - Modificação
* `FIX` - Correção
* `DEL` - Remoção

É essencial que o tipo atribuído ao commit corresponda à natureza geral das alterações feitas, não podendo assim ser escolhido de maneira arbitrária.

Para facilitar a leitura, é fundamental que o tipo do commit seja sempre escrito com todos os caracteres maiúsculos.

### Assuntos

Não é necessário seguir um estilo particular de escrita de assunto do commit, mas é de grande importância que haja um esforço para que uma mensagem de commit seja sempre a mais curta possível, mantendo, todavia, a possibilidade de se reconhecer o que foi feito no commit a partir da própria mensagem, sem que seja necessário olhar as alterações no código.

### Exemplos

* Criação de uma tela de atividades - `ADD: Tela de atividades`
* Alteração dos dados exigidos durante o processo de registro de um novo usuário - `MOD: Dados exigidos na tela de registrar usuário`
* Correção do redirecionamento no botão de voltar na tela de profissionais - `FIX: Redirecionamento na tela de profissionais`
* Remoção de um componente antigo de tabela, já não mais utilizado - `DEL: Componente antigo de tabela`