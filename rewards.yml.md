# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
***
## rewards
```yml
rewards:
  cliente:
    1,0000000000:
    - lp user %player_name% parent removetemp cliente
    - lp user %player_name% parent addtemp cliente 30d
    - broadcast &3%player_name% &7virou um cliente pelos próximos &330 &7dias&8.
    0,2000000000:
    - crates givekey %player_name% farmraross
```
* Primeiro você define o nome do "grupo" e após isso a chance de cada reward ser dado **OBS: A definição da chance precisa ter 1 casa antes da virgula e 10 casas depois da virgula, sendo que 1.0000000000 = 100% do mesmo jeito que 0.1000000000 = 10%**, após isso coloque a lista de comandos.
***
# Configuração padrão

```yml
# Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
rewards:
  cliente:
    1,0000000000:
    - lp user %player_name% parent removetemp cliente
    - lp user %player_name% parent addtemp cliente 30d
    - broadcast &3%player_name% &7virou um cliente pelos próximos &330 &7dias&8.
    0,2000000000:
    - crates givekey %player_name% farmraros
```