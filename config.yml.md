# Como configurar

> Antes de começarmos de fato aqui vai as configurações padrões.

`Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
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
placeholders:
  afk: §9 AFK
  godmode: §9 AFK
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
`