# Options
Options are like configs but they are set using a permissions plugin and support custom values for players and/or groups.
Options can also be defined in specific contexts (_server, world, claim, etc_) when supported by your permissions plugin.

## Available Options

| Option | Value | Description |
| ------ | ----- | ----------- |
| `stickychunk.max-personal` | **Default:** _0_<br />Accepts an integer | The maximum of personal persistent chunks a user can have at any one time. |
| `stickychunk.max-world` | **Default:** _0_<br />Accepts an integer | The maximum of world persistent chunks a user can have at any one time. |
| `stickychunk.world-duration` | **Default:** _-1_<br />Accepts an integer | The maximum amount of time, in minutes, a world-persistent chunk can remain loaded for without the user logging in. <br/>_*The default value is unlimited_  |

###Examples (LuckPerms)
- `lp group default meta set stickychunk.max-personal 32` **->** users will have 32 maximum personal-persistent chunks
- `lp group default meta set stickychunk.max-personal 64` **->** users will have 64 maximum world-persistent chunks
- `lp group default meta set stickychunk.world-duration 60` **->** user's world-persistent chunks will remain loaded after they sign out for 1 hour.