# Vídeo explicativo
[Link do vídeo](https://drive.google.com/file/d/1pdrYPpEUvvvvXEV2taPRch11ONYAOqdU/view?usp=sharing)
# Informações da entrega

- Criação da página de login e uma home para usuario comum e outra para adminstrador
- Mensagens de Feedback ao usuário
- Autenticação do usuário (login)
- Áreas restritas da aplicação
- Testes das funcionalidades implementadas

# Link das PR's

[Criação da tela de Login e home de usuário](https://github.com/pedrozampier/smart_cert/pull/1)

[Criação da tela de home para administrador](https://github.com/pedrozampier/smart_cert/pull/2)

[BackEnd para toda autenticação](https://github.com/pedrozampier/smart_cert/pull/3)

[Criação de testes e midleware para guest](https://github.com/pedrozampier/smart_cert/pull/4)

# Dados dos usuários
Para os dados de usuários foi criado um populate, neste populate é criado dois usuários, um administrador e um usuário comum.
Para popular o banco de dados execute os seguintes comandos:

`./run db:reset`

`./run db:populate`

# Dados de Login Admin

## Email:

`admin@example.com`

## Senha:

`admin*1212`

# Dados de login Usuário comum:

## Email:

`user@example.com`

## Senha:

`user*1212`

# Testes:

`docker-compose exec php_test ./vendor/bin/codecept run acceptance`

    
