# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
***
## format
```yml
format:
  local: §8[§eL§8] %vault_suffix% §e%player_displayname%§8 ➤ §e%message%
  global: '{canal}{clan}{sufix}{prefix}{player}{marry}{separator}'
  staff: §8[§bS§8] %vault_prefix%%player_displayname%§8 ➤ §b%message%
  local-range: 64
```
* **local**: Define o formato padrão do chat local.
* **global**: Define o formato padrão do chat global, necessita utilizar placeholders. (será visto mais em baixo)
* **staff**: Define o formato padrão do chat da staff.
* **local-range**: Define a distância em blocos em que dois players conseguem se comunicar pelo chat local.
***
## placeholders
```yml
placeholders:
  exemplo:
    perm: exemplo.exemplo
    value: 'exemplo test'
    hover-text: 'isso é um exemplo'
    suggest-command: ''
    priority: 55
```
#### Você pode criar quantas placeholders quiser e elas possuem suporte a PAPI.
* **perm**: Define a permissão que o usuário precisa ter para a placeholder ser exibida quando aquele jogador conversar no global.
* **value**: É o texto que é exibido como placeholder.
* **hover-text**: Define uma mensagem em json para quando o usuário passar o mouse em cima do texto.
* **suggest-command**: Define qual comando será sugerido ao jogador clicar na placeholder.
* **priority**: Define a ordem em que essa placeholder irá ser exibida. (ordem crescente)
***
# Configuração Padrão
```yml
# Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
format:
  local: §8[§eL§8] %vault_suffix% §e%player_displayname%§8 ➤ §e%message%
  global: '{canal}{clan}{sufix}{prefix}{player}{marry}{separator}'
  staff: §8[§bS§8] %vault_prefix%%player_displayname%§8 ➤ §b%message%
  local-range: 64
placeholders:
  prefix:
    perm: eternia.chat.global
    value: '%vault_prefix%'
    hover-text: ''
    suggest-command: ''
    priority: 3
  sufix:
    perm: eternia.chat.global
    value: '%vault_suffix% '
    hover-text: '&7Clique para enviar uma mensagem&8.'
    suggest-command: '/msg %player_name% '
    priority: 2
  clan:
    perm: eternia.chat.global
    value: '%simpleclans_tag_label%'
    hover-text: '&7Clan&8: &3%simpleclans_clan_name%&8.'
    suggest-command: ''
    priority: 1
  marry:
    perm: eternia.chat.global
    value: '%eterniamarriage_statusheart%'
    hover-text: '&7Casado(a) com&8: &3%eterniamarriage_partner%&8.'
    suggest-command: ''
    priority: 5
  canal:
    perm: eternia.chat.global
    value: '&8[&fG&8] '
    hover-text: '&7Clique para entrar no &fGlobal&8.'
    suggest-command: '/global '
    priority: 0
  separator:
    perm: eternia.chat.global
    value: ' &8➤ '
    hover-text: ''
    suggest-command: ''
    priority: 6
  player:
    perm: eternia.chat.global
    value: '%player_displayname% '
    hover-text: '&7Nome real&8: &3%player_name%&8.'
    suggest-command: /profile %player_name%
    priority: 4
```