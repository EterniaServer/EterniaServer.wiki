# Como configurar

> No fim do arquivo se encontra a cópia padrão das configurações.
# Modulos

## module
```yml
module:
  bed: true # Passar a noite sem precisar de todos jogadores dormirem.
  block-reward: true # Executar uma ação quando baseado em algo que o jogador fez.
  cash: true # Sistema de cash.
  chat: true # Sistema de chat.
  clear: true # Sistema para limpar mobs.
  commands: true # Sistema para criação de comandos personalizados.
  economy: true # Sistema de economia.
  elevator: true # Sistema de elevador com bloco.
  experience: true # Sistema de exp.
  home: true # Sistema de homesm
  kits: true # Sistema de kits.
  spawners: true # Sistema para dropar e dar spawners.
  teleports: true # Sistema de teleportes e warps.
  rewards: true # Sistema de criação de tokens.
  schedule: true # Sistema de agendamento de tarefas.
```
Os modulos são as funções do plugin, você pode desabilitar partes que não queira utilizar.
## sql
```yml
sql:
  table-kits: es_kits
  table-player: es_players
  table-rewards: es_rewards
  table-locations: es_locations
```
Define qual será o nome de cada tabela do plugin.
## server
```yml
server:
  async-check: true
  checks: 1
  schedule-threads: 1
  afk-timer: 900
  afk-kick: true
  cooldown: 4
  pvp-time: 15
  clear-range: 1
  prefix: '§8[§aE§9S§8]§7 '
```
Já aqui começamos a entrar em um local perigoso.
* **async-checks**: Define se o EterniaServer plugin irá rodar certas partes do código assincronamente, é extremamente raro a situação a qual irá valer apena desabilitar isso, somente caso seu servidor esteja rodando em somente 1 núcleo.
* **checks**: Não altere esse valor, ele controla o tick do plugin, caso altere talvez nada funcione como planejado.
* **schedule-threads**: Quantos threads será necessário para as tarefas agendadas? É extremamente raro você precisar de mais de 1.
* **afk-timer**: Tempo em segundos até o usuário ser removido por estar ausente.
* **afk-kick**: Define se deve ou não remover o jogador do jogo por ficar ausente.
* **cooldown**: Tempo em segundos de espera entre certas ações como os teleportes.
* **pvp-time**: Tempo em segundos em que o jogador irá permanecer em combate após ter causado dano a outro jogador.
* **clear-range**: A distância em chunks na qual o sistema de limpar mobs deve procurar por mobs, não coloque algo muito grande.

## elevator
```yml
elevator:
  block:
  - IRON_BLOCK
  max: 50
  min: 2
```
* **block**: Lista de blocos a qual irão servir como elevador.
* **max**: Distância máxima entre 2 elevadores.
* **min**: Distância mínima entre 2 elevadores.

# Configuração Padrão
```yml
Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
module:
  bed: true
  block-reward: true
  cash: true
  chat: true
  clear: true
  commands: true
  economy: true
  elevator: true
  experience: true
  home: true
  kits: true
  spawners: true
  teleports: true
  rewards: true
  schedule: true
sql:
  table-kits: es_kits
  table-player: es_players
  table-rewards: es_rewards
  table-locations: es_locations
server:
  async-check: true
  checks: 1
  schedule-threads: 1
  afk-timer: 900
  afk-kick: true
  cooldown: 4
  pvp-time: 15
  clear-range: 1
  prefix: '§8[§aE§9S§8]§7 '
elevator:
  block:
  - IRON_BLOCK
  max: 50
  min: 2
money:
  start: 300.0
  back: 1000.0
  nick: 500000.0
  singular: Eternia
  plural: Eternias
  blacklisted-baltop:
  - yurinogueira
bed:
  speed: 100
  blacklisted-worlds:
  - world_evento
blocked-commands:
- /op
- /deop
- /stop
spawners:
  color: 13
  drop-in-inventory: true
  drop-chance: 1.0
  prevent-anvil: true
  blacklisted-worlds:
  - world_evento
profile:
  custom-messages: []
strings:
  baltop: '&8[&2Magnata&8]'
  afk: §9 AFK
  godmode: §9 AFK
  gm:
    adventure: aventura
    creative: criativo
    spectator: espectador
    survival: sobrevivência
  cn:
    black: Preto
    darkblue: Azul Escuro
    darkgreen: Verde Escuro
    darkaqua: Ciano
    darkred: Vermelho Escuro
    darkpurple: Roxo
    gold: Laranja
    gray: Cinza
    darkgray: Cinza Escuro
    blue: Azul
    green: Verde
    aqua: Azul Claro
    red: Vermelho
    lightpurple: Rosa
    yellow: Amarelo
    white: Branco
  ch:
    local: Local
    global: Global
    staff: Staff
```