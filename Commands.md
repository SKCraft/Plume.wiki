## Parties

* `/party create <name>`
* `/party add <party> <name>`
* `/party remove <party> <name>`
* `/party rank <party> <name> <manager|member>`
* `/party leave <party>`
* `/party info <party>`

Administration:

* `/partymanage add <party> <name>`
* `/partymanage remove <party> <name>`
* `/partymanage rank <party> <name> <manager|member>`

## Claims

* `/claim [<party>]`
* `/unclaim`
* `/own` — view owner of the plot that you are in

Administration:

* `/claimmanage claim [<party>]`
* `/claimmanage unclaim`

## Invites

* `/invite <name>`

## Bans

* `/ban <name> <reason...>`
* `/pardon <name> <reason...>`

## MOTD

* `/motd`

## Broadcast

* `/broadcast <message...>`
* `/broadcast -t alert <message...>`

## Game Modes

* `/cr`
* `/su`
* `/gm <gamemode>`

## Status

* `/heal [-a <amount>] [<target>]`
* `/feed [-a <amount>] [<target>]`
* `/god [<target>]`
* `/ungod [<target>]`

## Mod Mode

* `/mod`
* `/done` — leave mod mode 

## Teleports

* `/to <player>`
* `/bring <player>, <player>, <player>, ...`

Offline players are supported. To specify use of an offline player, prefix the name with `$` and specify the **entire** length of the name.

The `*` wildcard is supported for `/bring` to select all players.

## View Inventory

* `/viewinv <target>`

Offline players are supported. To specify use of an offline player, prefix the name with `$` and specify the **entire** length of the name.

* The first row of the displayed inventory constitutes the hotbar.
* The next three rows constitutes the main inventory.
* The first four slots of the 5th row are the armor slots.
* Baubles and other inventories are not yet supported.
* Putting anything outside those aforementioned slots will cause the loss of that item.

## BackTrack

* `/bt search <parameters...>`
* `/bt near`
* `/bt page <page>`
* `/bt rollback <parameters...>`
* `/bt replay <parameters...>`
* `/bt details <parameters...>` (may also specify a record # from a previous search)
* `/bt items <parameters...>` (may also specify a record # from a previous search)
* `/bt teleport <parameters...>` (may also specify a record # from a previous search)

### Parameters

Parameters can be specified as either `p:value` or `param value` (i.e. `world 0 p:sk89q`). Player names must be printed in full.

* `world`, `w`
* `user`, `player`, `p`
* `before`, `b`
* `since`, `time`, `t`
* `area`, `radius`, `r`
* `action`, `a`
* `-action`, `-a`

It is currently not possible to negate all the parameters yet.

### Action Types

* `block-break`
* `block-place`
* `block-explode`
* `item-pickup`
* `item-drop`
* `bucket-fill`
* `entity-damage`
* `chat`
* `command`
* `player-death`

## Plume

* `/plume reload`

## Restarts

* `/restart <timeout>` or `/shutdown <timeout>`

## Spawns

* `/setspawn`
* `/spawn <player>`