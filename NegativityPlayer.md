# PlatformNegativityPlayer (v1)

For v1, there is SpigotNegativityPayer and SpongeNegativityPlayer.
You can get them by calling `PlatformSpigotPlayer.getNegativityPlayer(player)`;

Both have those method :
* `NegativityAccount getAccount()`
* `Object getPlayer()`
* `boolean hasDefaultPermission(String s)`
* `int getWarn(Cheat c)`
* `double getLife()`
* `String getName()`
* `String getGameMode()`
* `float getWalkSpeed()`
* `int getLevel()`
* `void kickPlayer(String reason, String time, String by, boolean def)`
* `void banEffect()`
* `void startAnalyze(Cheat c)`
* `void startAllAnalyze()`
* `void updateMinerateInFile()`
* `boolean isOp()`

# NegativityPlayer (v2)

Now, there is a common NegativityPlayer which is obtainable thanks to `NegativityPlayer.getPlayer(player)`

Some of method contained in v1 NegativityPlayer are now on the player.

(in writing)
