# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
***
## blocks
```yml
blocks:
  STONE:
    0,0010000000:
    - crates givekey %player_name% minerios
    0,0000500000:
    - crates givekey %player_name% mineriosraros
```
* Primeiro você define o nome de um bloco (material) e dentro de cada definição você irá criar mais definições númericas para ser a chance de executar a lista de comandos dentro do de cada uma dessas definições númericas. **OBS: A definição precisa ter 1 casa antes da virgula e 10 casas depois da virgula, sendo que 1.0000000000 = 100% do mesmo jeito que 0.1000000000 = 10%**
***
## farm
```yml
farm:
  CARROT:
    0,0010000000:
    - crates givekey %player_name% farm
    0,0000500000:
    - crates givekey %player_name% farmraros
```
* Primeiro você define o nome de um bloco que seja obrigatoriamente um tipo de "planta" (material) e dentro de cada definição você irá criar mais definições númericas para ser a chance de executar a lista de comandos dentro do de cada uma dessas definições númericas. **OBS: A definição precisa ter 1 casa antes da virgula e 10 casas depois da virgula, sendo que 1.0000000000 = 100% do mesmo jeito que 0.1000000000 = 10%**
***
# Configuração padrão

```yml
# Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
blocks:
  STONE:
    0,0010000000:
    - crates givekey %player_name% minerios
    0,0000500000:
    - crates givekey %player_name% mineriosraros
farm:
  CARROT:
    0,0010000000:
    - crates givekey %player_name% farm
    0,0000500000:
    - crates givekey %player_name% farmraros
```