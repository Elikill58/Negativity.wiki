This is a tutorial about the installation of Negativity.

# Requirements

Download the latest Negativity version ([Free (v1)](https://www.spigotmc.org/resources/48399/) | [Premium (v2)](https://www.spigotmc.org/resources/86874/)).

The same jar is used for __ALL platforms__. You just have to copy/paste the same file.

# Install on Spigot (or fork like Paper/Purpur/...)

1) Put the jar on the `plugins` folder.

2) Restart the server. The folder `plugins/Negativity` should appear, with all config files.

3) Now you can follow [Configurations instructions](https://github.com/Elikill58/Negativity/wiki/Installation#configuration-instructions)

# Install on Sponge

1) Put the jar on the `mods` folder.

2) Restart the server. The folder `config/Negativity` should appear, with all config files.

### If it doesn't
(server crash at startup):

- Open `Negativity.jar` as archive ZIP
- Remove all `com/elikill58/spigot<Number>` folder such as `com/elikill58/spigot17`, `com/elikill58/spigot18`...
- Restart the server

3) Now you can follow [Configurations instructions](https://github.com/Elikill58/Negativity/wiki/Installation#configuration-instructions)

# Install on Bungeecord

1) Put the jar on the `plugins` folder of your bungeecord

2) Restart the server. The folder `plugins/BungeeNegativity` should appear, with all config files.

3) Now, go all all connected servers **which have to detect cheat** and, for all of them, follow [Spigot installation](https://github.com/Elikill58/Negativity/wiki/Installation#install-on-spigot-or-fork-like-paperpurpur) or [Sponge installation](https://github.com/Elikill58/Negativity/wiki/Installation#Install-on-sponge). For servers where you don't want to detect cheater, you can just ignore it.

4) Finally, you can follow [Proxy configurations instructions](https://github.com/Elikill58/Negativity/wiki/Installation#proxy-configuration-instructions)

# Install on Velocity

1) Put the jar on the `plugins` folder.

2) Restart the server. The folder `plugins/Negativity` should appear, with all config files.

3) Now, go all all connected servers **which have to detect cheat** and, for all of them, follow [Spigot installation](https://github.com/Elikill58/Negativity/wiki/Installation#install-on-spigot-or-fork-like-paperpurpur) or [Sponge installation](https://github.com/Elikill58/Negativity/wiki/Installation#Install-on-sponge). For servers where you don't want to detect cheater, you can just ignore it.

4) Finally, you can follow [Proxy configurations instructions](https://github.com/Elikill58/Negativity/wiki/Installation#proxy-configuration-instructions)

# Proxy configuration instructions

To show alert, people need the permission `negativity.alert` by default (you can change it in config ([wiki of permissions](https://github.com/Elikill58/Negativity/wiki/Permissions))). You can config it with plugin like [LuckPerms](https://www.spigotmc.org/resources/28140/)

Negativity has a ban system. To use it, you have to set `processor: "proxy"` on the configuration of all connected server of your proxy. Then, you will be able to config it such as explain in the [ban wiki](https://github.com/Elikill58/Negativity/wiki/Bans)

# Configuration instructions

By default, you will create alert without kick/cancellation of your cheat. To manage of all them, you can check the [config wiki](https://github.com/Elikill58/Negativity/wiki/Configurations).

For ban, if you are on proxy, you have to set `processor: "proxy"`. Else, you have to check the [ban wiki](https://github.com/Elikill58/Negativity/wiki/Bans)

Finally, you can check permission to manage player, change config or just see alert in the [permissions wiki](https://github.com/Elikill58/Negativity/wiki/Permissions)