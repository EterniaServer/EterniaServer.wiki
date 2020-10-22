# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
## Como criar um comando
```yml
commands:
  olaoupei:
    description: 'Ola ou pei'
    aliases:
    - 'pei'
    command:
    - 'lp user yurinogueira permission set ola'
    text:
    - '&8[&aE&9S&8] &7Entre em nosso discord&8: &3https://discord.gg/Qs3RxMq&8.'
    console: true
```
Para criar um novo comando é bem simples, basta criar uma nova entrada com o nome desejado para o comando, nesse exemplo "olaoupei" e seguir o tutorial abaixo.
* **description**: Descrição do comando.
* **aliases**: Aliases (outros nomes) do comando.
* **command**: Comandos para serem executados ao executarem o comando que você está definindo.
* **text**: Textos que o usuário irá receber após usar o comando.
* **console**: Isso define se a lista de comandos será executada como se fosse o jogador usando ou como se fosse o console usando.
***
# Configuração Padrão
```yml
# Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
commands:
  discord:
    description: Informa o link do discord
    aliases: []
    command: []
    text:
    - '&8[&aE&9S&8] &7Entre em nosso discord&8: &3https://discord.gg/Qs3RxMq&8.'
    console: false
  facebook:
    description: Informa o link do facebook
    aliases: []
    command: []
    text:
    - '&8[&aE&9S&8] &7Entre em nosso facebook&8: &3https://facebook.com/eterniaserver&8.'
    console: false
  lojavip:
    description: Vai pra lojavipa
    aliases:
    - vipaloja
    command:
    - warp lojavipa
    text:
    - '&8[&aE&9S&8] &7Bem vindo a loja VIPA&8.'
    console: false
```