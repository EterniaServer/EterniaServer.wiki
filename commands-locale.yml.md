# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
***
## Comando
```yml
TP_TPA:
  name: tpa
  syntax: ' <jogador>'
  description: ' Envie um pedido de tpa a um jogador'
  perm: eternia.tpa
```
* Cada entrada inicial é um comando, ele irá possuir mais 3 ou 4 chaves as quais;
* **name**: Nome do comando.
* **syntax**: Syntax do comando.
* **description**: Descrição do comando.
* **perm**: Permissão do comando.
***
# Configuração padrão

```yml
CASH:
  name: cash
  description: '  Abre a GUI da loja de Cash'
  perm: eternia.cash
CASH_HELP:
  name: help
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Cash'
  perm: eternia.cash.admin
CASH_GIVE:
  name: give
  syntax: ' <jogador> <quantia>'
  description: ' Dá uma quantia de cash a um jogador'
  perm: eternia.cash.admin
CASH_REMOVE:
  name: remove
  syntax: ' <jogador> <quantia>'
  description: ' Remove uma quantia de cash de um jogador'
  perm: eternia.cash
CASH_BALANCE:
  name: balance
  syntax: ' <jogador>'
  description: ' Mostra o saldo atual de cash de um jogador'
  perm: eternia.cash
CASH_ACCEPT:
  name: accept
  description: ' Aceita uma compra da loja de cash'
  perm: eternia.cash
CASH_DENY:
  name: deny
  description: ' Recusa uma compra da loja de cash'
  perm: eternia.cash
CASH_PAY:
  name: pay
  syntax: ' <jogador> <quantia>'
  description: ' Paga uma quantia de cash a um jogador'
  perm: eternia.cash
CHANNEL:
  name: ch|channel
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Canais'
  perm: eternia.chat.channel
CHANNEL_LOCAL:
  name: local
  syntax: ' <msg>'
  description: ' Fale ou vá para o canal local'
  perm: eternia.chat.local
  aliases: l|local
CHANNEL_GLOBAL:
  name: global
  syntax: ' <msg>'
  description: ' Fale ou vá para o canal global'
  perm: eternia.chat.global
  aliases: g|global
CHANNEL_STAFF:
  name: staff
  syntax: ' <msg>'
  description: ' Fale ou vá para o canal de staffs'
  perm: eternia.chat.staff
  aliases: s|a|staff
CHAT:
  name: chat
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Chat'
  perm: eternia.chat.help
CHAT_CLEAR:
  name: clear
  description: ' Limpa todo o chat'
  perm: eternia.chat.clear
  aliases: clearchat|limparchat
CHAT_BROADCAST:
  name: broadcast
  syntax: ' <msg>'
  description: ' Envie uma mensagem para todo o servidor'
  perm: eternia.broadcast
  aliases: broadcast|advice|aviso
CHAT_VANISH:
  name: vanish
  description: ' Se esconda dos jogadores'
  perm: eternia.vanish
  aliases: chupadadimensional|vanish
CHAT_IGNORE:
  name: ignore
  syntax: ' <jogador>'
  description: ' Pare de receber mensagens de um jogador'
  perm: eternia.ignore
  aliases: ignore
CHAT_SPY:
  name: spy
  description: ' Ative o spy de todos os chats'
  perm: eternia.spy
  aliases: spy
CHAT_REPLY:
  name: reply
  syntax: ' <msg>'
  description: ' Responde um jogador'
  perm: eternia.tell
  aliases: r|w|reply
CHAT_TELL:
  name: tell
  syntax: ' <jogador> <msg>'
  description: ' Envia uma mensagem privada a um jogador'
  perm: eternia.tell
  aliases: tell|msg|whisper
ECO:
  name: eco
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Economia'
  perm: eternia.money.user
ECO_SET:
  name: set
  syntax: ' <jogador> <quantia>'
  description: ' Define o saldo de um jogador'
  perm: eternia.money.admin
ECO_TAKE:
  name: take
  syntax: ' <jogador> <quantia>'
  description: ' Retira uma quantia de saldo de um jogador'
  perm: eternia.money.admin
ECO_GIVE:
  name: take
  syntax: ' <jogador> <quantia>'
  description: ' Dar uma quantia de saldo a um jogador'
  perm: eternia.money.admin
ECO_MONEY:
  name: money
  syntax: ' <jogador>'
  description: ' Verifica o saldo de um jogador'
  perm: eternia.money.user
  aliases: money|balance
ECO_PAY:
  name: pay
  syntax: ' <jogador> <quantia>'
  description: ' Paga uma quantia a um jogador'
  perm: eternia.money.user
  aliases: pay
ECO_BALTOP:
  name: baltop
  description: ' Verifica a lista de mais ricos'
  perm: eternia.money.user
  aliases: baltop
XP:
  name: xp
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Experiência'
  perm: eternia.xp.user
XP_SET:
  name: set
  syntax: ' <jogador> <quantia>'
  description: ' Define o nível do jogador'
  perm: eternia.xp.admin
XP_TAKE:
  name: take
  syntax: ' <jogador> <quantia>'
  description: ' Retira uma quantidade de nível do jogador'
  perm: eternia.xp.admin
XP_GIVE:
  name: give
  syntax: ' <jogador> <quantia>'
  description: ' Dá uma quantidade de nível do jogador'
  perm: eternia.xp.admin
XP_CHECK:
  name: check
  description: ' Verifica quantos leveis você possui guardado'
  perm: eternia.xp.user
XP_BOTTLE:
  name: bottle
  syntax: ' <quantia>'
  description: ' Converte uma quantia de nível para uma garra de EXP'
  perm: eternia.xp.user
XP_WITHDRAW:
  name: withdraw
  syntax: ' <quantia>'
  description: ' Retira uma quantia de nível'
  perm: eternia.xp.user
XP_DEPOSIT:
  name: deposit
  syntax: ' <quantia>'
  description: ' Guarda uma quantia de nível'
  perm: eternia.xp.user
GAMEMODE:
  name: gamemode|gm
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Gamemode'
  perm: eternia.gamemode
GAMEMODE_SURVIVAL:
  name: survival|s|0
  syntax: ' <jogador>'
  description: ' Define o modo de jogo seu ou de alguém para survival'
  perm: eternia.gamemode
GAMEMODE_CREATIVE:
  name: creative|c|1
  syntax: ' <jogador>'
  description: ' Define o modo de jogo seu ou de alguém para criativo'
  perm: eternia.gamemode
GAMEMODE_ADVENTURE:
  name: adventure|a|2
  syntax: ' <jogador>'
  description: ' Define o modo de jogo seu ou de alguém para aventura'
  perm: eternia.gamemode
GAMEMODE_SPECTATOR:
  name: spectator|spec|3
  syntax: ' <jogador>'
  description: ' Define o modo de jogo seu ou de alguém para espectador'
  perm: eternia.gamemode
SPEED:
  name: speed
  syntax: ' <valor>'
  description: ' Define a velocidade do jogador'
  perm: eternia.speed
GOD:
  name: god
  syntax: ' <jogador>'
  description: ' Ativa o modo deus para você ou para um joador'
  perm: eternia.god
PROFILE:
  name: profile
  syntax: ' <jogador>'
  description: ' Veja o seu perfil ou o de outro jogador'
  perm: eternia.profile
MEM:
  name: mem
  description: ' Veja informações do servidor'
  perm: eternia.mem
MEM_ALL:
  name: memall
  description: ' Mostre globalmente as informações do servidor'
  perm: eternia.mem.all
FLY:
  name: fly
  syntax: ' <jogador>'
  description: ' Ative o seu ou o fly de outro jogador'
  perm: eternia.fly
FLY_DEBUG:
  name: flydebug
  description: ' Desativa o fly de todos jogadores'
  perm: eternia.admin
FEED:
  name: feed
  syntax: ' <jogador>'
  description: ' Se sacie ou sacie um jogador'
  perm: eternia.feed
CONDENSER:
  name: blocks|condenser
  description: ' Comprima seus minérios em blocos para liberar espaço'
  perm: eternia.blocks
THOR:
  name: thor
  syntax: ' <jogador>'
  description: ' Solte um raio ou puna um jogador'
  perm: eternia.thor
SUICIDE:
  name: suicide
  syntax: ' <mensagem>'
  description: ' Se mate e envie uma mensagem após isso'
  perm: eternia.suicide
AFK:
  name: afk
  description: ' Fique ausente'
  perm: eternia.afk
GLOW:
  name: glow
  description: ' Brilhe como você merece'
  perm: eternia.glow
GLOW_COLOR:
  name: color
  syntax: ' <cor>'
  description: ' Escolha a cor que você deseja brilhar'
  perm: eternia.glow
HOME:
  name: home
  syntax: ' <home> <jogador>'
  description: ' Vá até sua home ou a de outro jogador'
  perm: eternia.home
HOME_DELETE:
  name: delhome
  syntax: ' <home>'
  description: ' Delete uma home sua'
  perm: eternia.delhome
HOME_CREATE:
  name: sethome
  syntax: ' <home>'
  description: ' Defina uma nova home ou uma bússula de teleporte'
  perm: eternia.sethome
HOME_LIST:
  name: homes
  syntax: ' <jogador>'
  description: ' Veja a sua lista de homes ou a de outro jogador'
  perm: eternia.homes
HAT:
  name: hat
  description: ' Coloque seu caçapete'
  perm: eternia.hat
WORKBENCH:
  name: workbench
  description: ' Abra uma bancada de trabalho virtual'
  perm: eternia.workbench
ENDERCHEST:
  name: enderchest
  syntax: ' <jogador>'
  description: ' Abra o seu enderchest ou o de um jogador'
  perm: eternia.enderchest
OPENINV:
  name: openinv
  syntax: ' <jogador>'
  description: ' Abra o inventário de um jogador'
  perm: eternia.openinv
ITEM:
  name: item
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Items'
  perm: eternia.item
ITEM_NBT:
  name: nbt
  syntax: ' <página>'
  description: ' Ajuda para o sistema de NBT de Items'
  perm: eternia.item.nbt
ITEM_NBT_ADDSTRING:
  name: addstring
  syntax: ' <chave> <valor>'
  description: ' Adiciona uma chave e um valor NBT ao item'
  perm: eternia.item.nbt
ITEM_NBT_ADDINT:
  name: addint
  syntax: ' <chave> <valor>'
  description: ' Adiciona uma chave e um valor NBT ao item'
  perm: eternia.item.nbt
ITEM_CLEAR:
  name: clear
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Clear de Items'
  perm: eternia.item
ITEM_CLEAR_LORE:
  name: lore
  description: ' Remove a lore de um item'
  perm: eternia.item
ITEM_CLEAR_NAME:
  name: name
  description: ' Remove o nome de um item'
  perm: eternia.item
ITEM_ADD_LORE:
  name: add lore
  syntax: ' <lore>'
  description: ' Adiciona uma nova linha de lore ao item'
  perm: eternia.item
ITEM_SET:
  name: set
  syntax: ' <página>'
  description: ' Ajuda para o sistema de Set de Items'
  perm: eternia.item
ITEM_SET_LORE:
  name: lore
  syntax: ' <lore>'
  description: ' Define a lore do item'
  perm: eternia.item
ITEM_SET_NAME:
  name: name
  syntax: ' <nome>'
  description: ' Define o nome do item'
  perm: eternia.item
KIT:
  name: kit
  syntax: ' <kit>'
  description: ' Escolha um kit para pegar'
  perm: eternia.kit
KIT_LIST:
  name: kits
  description: ' Veja a lista de kits disponíveis'
  perm: eternia.kits
MUTE:
  name: mute
  syntax: ' <página>'
  description: ' Receba ajuda para o sistema de Mute'
  perm: eternia.mute
MUTE_CHANNELS:
  name: channels|muteall
  description: ' Muta todos os canais'
  perm: eternia.mute
MUTE_PERMA:
  name: perma
  syntax: ' <jogador> <mensagem>'
  description: ' Muta um jogador permanentemente'
  perm: eternia.mute.perma
MUTE_UNDO:
  name: unmute
  syntax: ' <jogador>'
  description: ' Desmuta um jogador'
  perm: eternia.mute
MUTE_TEMP:
  name: temp
  syntax: ' <jogador> <tempo> <mensagem>'
  description: ' Muta um jogador temporariamente'
  perm: eternia.mute
NICKNAME:
  name: nick
  syntax: ' <novo nome> ou <novo nome> <jogador>'
  description: ' Altera o seu apelido ou de um jogador'
  perm: eternia.nickname
NICKNAME_DENY:
  name: deny
  description: ' Nega uma mudança de nick'
  perm: eternia.nickname
NICKNAME_ACCEPT:
  name: accept
  description: ' Aceita uma mudança de nick'
  perm: eternia.nickname
KEY_USE:
  name: usekey
  syntax: ' <chave>'
  description: ' Ative uma key de rewards'
  perm: eternia.usekey
KEY_GEN:
  name: genkey
  syntax: ' <reward>'
  description: ' Crie uma key de rewards'
  perm: eternia.genkey
SPAWNERGIVE:
  name: spawnergive
  syntax: ' <mob> <quantia> <jogador>'
  description: ' Dá uma quantia de spawners para um jogador'
  perm: eternia.spawnergive
TP_ALL:
  name: tpall
  description: ' Teleporte todos jogadores até você'
  perm: eternia.tpall
TP_BACK:
  name: back
  description: ' Volte ao seu ultimo local'
  perm: eternia.back
TP_TPA:
  name: tpa
  syntax: ' <jogador>'
  description: ' Envie um pedido de tpa a um jogador'
  perm: eternia.tpa
TP_TPA_DENY:
  name: deny
  description: ' Negue um pedido de tpa'
  perm: eternia.tpa
TP_TPA_ACCEPT:
  name: accept
  description: ' Aceite um pedido de tpa'
  perm: eternia.tpa
SPAWN:
  name: spawn
  syntax: ' <jogador>'
  description: ' Vá ou leve alguém até o spawner'
  perm: eternia.spawn
SPAWN_SET:
  name: setspawn
  description: ' Defina a localização do spawn'
  perm: eternia.setspawn
SHOP:
  name: shop
  syntax: ' <jogador>'
  description: ' Vá até a loja geral ou a de alguém'
  perm: eternia.shop.player
SHOP_SET:
  name: setshop|setloja
  description: ' Defina a sua loja'
  perm: eternia.setshop
SHOP_DELETE:
  name: delshop|delloja
  description: ' Delete a sua loja'
  perm: eternia.setshop
WARP:
  name: warp
  syntax: ' <warp>'
  description: ' Vá até uma warp'
  perm: eternia.warp
WARP_SET:
  name: setwarp
  syntax: ' <warp>'
  description: ' Define uma nova warp'
  perm: eternia.setwarp
WARP_DELETE:
  name: delwarp
  syntax: ' <warp>'
  description: ' Delete uma warp'
  perm: eternia.delwarp
WARP_LIST:
  name: listwarp
  description: ' Veja todas as warps disponíveis'
  perm: eternia.listwarp

```