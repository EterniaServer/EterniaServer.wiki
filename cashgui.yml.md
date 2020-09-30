# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
***
## menu
```yml
menu:
  size: 27
  '10':
    material: OAK_SIGN
    name: §7Permissões§8.
    lore:
    - §7Compre permissões
    - §7para lhe ajudar
    - §7nessa jornada§8.
    gui: Perm
```
#### Modifica a configuração da gui principal do /cash.
* **size**: Define o tamanho da gui,
#### Após isso cada chave define um item em um local da gui.
* **material**: Define qual será o material do item especificado na gui.
* **name**: Define o nome que o item irá possuir.
* **lore**: Define a lore do item.
* **gui**: Define qual gui será aberta ao clicar nesse item, abaixo possui o tutorial.
***
## guis
```yml
guis:
  Perm:
    size: 36
    '10':
      cost: 70
      material: EXPERIENCE_BOTTLE
      name: §725% Bônus de XP no McMMO!
      commands:
      - lp user %player_name% permission settemp mcmmo.perks.xp.customboost.all true
        30d
      lore:
      - §aUpe mais rápido na sua especialidade! Não acumlativos!
      - §230 dias de duração!
      - ''
      - §2Preço C§ 70
      messages:
      - §8[§aE§9S§8] §7parabéns pela aquisição§8!
```
#### Defina cada gui mencionada anteriormente em uma entrada e defina o tamanho da mesma com o **size**.
#### Cada chave que essa gui possuir será uma execução para ser executado com um certo custo em cash.
* **cost**: Define o custo em cash dessa execução.
* **material**: Define qual será o material desse mesmo item.
* **name**: Define o nome desse item.
* **commands**: Define uma lista de comandos a ser executada ao confirmar essa execução.
* **lore**: Define a lore do item.
* **messages**: Define quais mensagens serão enviadas ao usuário após confirmar essa execução.
***
# Configuração Padrão
```yml
# Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
menu:
  size: 27
  '10':
    material: OAK_SIGN
    name: §7Permissões§8.
    lore:
    - §7Compre permissões
    - §7para lhe ajudar
    - §7nessa jornada§8.
    gui: Perm
guis:
  Perm:
    size: 36
    '10':
      cost: 70
      material: EXPERIENCE_BOTTLE
      name: §725% Bônus de XP no McMMO!
      commands:
      - lp user %player_name% permission settemp mcmmo.perks.xp.customboost.all true
        30d
      lore:
      - §aUpe mais rápido na sua especialidade! Não acumlativos!
      - §230 dias de duração!
      - ''
      - §2Preço C§ 70
      messages:
      - §8[§aE§9S§8] §7parabéns pela aquisição§8!
```