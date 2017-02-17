# StickyChunk Commands

## User Commands
| Command (Alias) | Description | Permission |
| --------------- | ----------- | ---------- |
| `stickychunk`<br />`sc` | Main command used to run other commands or display help. | `none` |
| `sc help` | Displays info on command usage, if player has permission to use a command. | `stickychunk.command.help` |
| `sc load [type]` | Used by a player to force load a chunk. | `stickychunk.command.create`<br />_*supports [argument perms](#command-arguments)_ |
| `sc loadarea [type]` | Used by a player to force load a [region](https://github.com/DevOnTheRocks/StickyChunk/blob/master/src/main/java/rocks/devonthe/stickychunk/world/Region.java). | `stickychunk.command.create`<br/>_*supports [argument perms](#command-arguments)_ |
| `sc list` | Displays a list of the users forced [region](https://github.com/DevOnTheRocks/StickyChunk/blob/master/src/main/java/rocks/devonthe/stickychunk/world/Region.java)s. | `stickychunk.command.list` |
| `sc unload` | Used to unload the [region](https://github.com/DevOnTheRocks/StickyChunk/blob/master/src/main/java/rocks/devonthe/stickychunk/world/Region.java) the user is stood in. | `stickychunk.command.delete`<br/>`stickychunk.command.delete.personal`<br/>`stickychunk.command.delete.world` |

## Command Arguments

| Command Argument | Description | Permission |
| --------------- | ----------- | ---------- |
| _world/personal_ - `[type]` | use to determine whether the chunks persists while you are offline | `stickychunk.command.create.world` <br/> `stickychunk.command.create.personal` |

## Admin Commands
Admin commands are in the works! All commands necessary should be supported before alpha 2 and the documentation will be updated as they are created.