# The Warns Subsystem

Negativity has its own warn subsystem.

**This feature is entirely v2-reserved**

## Configuration

The warn subsystem configuration is located in the main config file (`warns.yml`), and is quite simple:
- `active`: the main 'switch' of the subsystem, if `true` warn-related commands of the plugins can be used. Defaults to `false`
- `processor`: the ID of the processor to use. Processors are used to execute and fetch warns. Defaults to `file`

## Warn Inventory

In `/negativity <player>` menu, there is a compass which enable mod to warn (need permission to do /nwarn).

This inventory is a shortcut to nwarn command, which default configuration.

For example, if you want to warn player for Provocation, you just have to configure an item in this inventory and not have to write the full command.

To configure it, there is a "sanctions" section. You can check example [here](https://github.com/Elikill58/Negativity/wiki/Bans#ban-inventory-reserved-to-v2).

## Processors

Like each processor have own working system, some of them don't have some features.

### File

ID: `file`
Platform: All.

Stores warns on the local filesystem (under `warns` folder). Useful if you only have one server.

### Database

ID: `database`
Platform: All.

Stores warns in a database. Requires a valid database configuration.

### Command

ID: `command`
Platform: All.

Executes bans via custom commands. Since this one only uses commands it does not support logged bans.

Its configuration is in the main config file, under `ban.command`:
- `ban` is the list of command to execute when executing bans
- `unban` is the same than `ban`, but for revoking bans

Both lists must contain strings, the order of the commands is respected.

Each command can contain the following placeholders:
- `%uuid%`: the UUID of the player
- `%name%`: the name of the player
- `%ip%`: the IP address of the player
- `%reason%`: the reason of the ban
- `%alert%`: the number of alerts for the detected cheat that triggered the ban
- `%all_alert%`: all alerts for the detected cheat since you added Negativity on your server
- `%life%`: the health of the player at the moment the command is executed
- `%level%`: the level of the player
- `%gm%`: the gamemode of the player
- `%walk_speed%`: the speed at which the player should walk

### MaxBans

ID: `maxbans`
Platform: Spigot.

Uses [MaxBans](https://dev.bukkit.org/projects/maxbans).

### AdvancedBan

ID: `advancedban`
Platform: All.

Uses [AdvancedBan](https://www.spigotmc.org/resources/8695/).

### LiteBans

ID: `litebans`
Platform: All.

Uses [LiteBans](https://www.spigotmc.org/resources/3715/).

### DkBans

ID: `dkbans`
Platform: All.
Until: `2.5` (included)

Uses [DkBans](https://www.spigotmc.org/resources/52570/).

### UltraPunishments

ID: `ultrapunishments`
Platform: Spigot.

Uses [ProfessionalBans](https://www.spigotmc.org/resources/63657/).

## I want my own processor !

You can use [command processor](https://github.com/Elikill58/Negativity/wiki/Warns#command) if you don't have lot of time.

To make your own, follow those steps :

1) Create your own warn processor.

It should implement `com.elikill58.negativity.universal.warn.processor.WarnProcessor`'s java interface.

2) Register this processor into Negativity :
```java
WarnProcessor myProcess = ...;
WarnManager.registerProcessor("myprocessor", myProcess);
```
3) In config, change `processor: "file"` pour `processor: "myprocessor"`.

("myprocessor" is what you wrote as plugin ID in `registerProcessor`)