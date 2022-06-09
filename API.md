# General

Negativity has an API. You can check javadoc [here](https://javadoc.negativity.fr/) (old = v1.10 or older).

There is 2 major versions of API. Check below for more.

But, there is common API for both major version.

## Permission

You can check if the player have a permission thanks to `Perm.hasPerm(entity, perm)`.

To use your specific permission checker, you have to use `Perm.registerChecker(checkerId, checker)`. Then, set your checker ID to "Permissions.checker" in config.

## Banishment

To edit the current ban processor, you have to use `BanManager.registerProcessor(id, processor)`, then set the ID to `ban.processor`.

You can manage ban thanks to `BanManager`. It automatically get information about ban processor currently used. You can get logged or active ban and edit ban like execute or revoke ban.

To check if the player should be banned, you can use `BanUtils.shouldBan(cheat, np, reliability)`.

## Translated messages

To use your own translation system, you have to use `TranslatedMessages.registerTranslationProviderFactory(id, factory)`.

Then, edit `Translation.provider` in config, set your own factory ID. Now, it will works !


# API for V1 (1.X.X - free)

At the beginnning, like they wasn't any API, I just create some events to enable other people to manage Negativity's action.

So, now there is [events](https://github.com/Elikill58/Negativity/wiki/Events-(v1)) and [NegativityPlayer](https://github.com/Elikill58/Negativity/wiki/NegativityPlayer#platformnegativityplayer-v1) which enable you to get and edit Negativity data.

The API is according to the platform. For example, you have to call the good NegativityPlayer like SpigotNP or SpongeNP.

You can also use Universal options.

# API for V2 (2.X.X - premium)

V2 have a big internal change :

Platform as Spigot and Sponge, just call the Negativity API.

Me, I made all detection on my own API.

This custom API use own events, entity, player ...

So, there is interface for everything.

For example, you have the event `PlayerMoveEvent`, which have location and player, which available for both platform.
This allow me to edit a common section which automatically edit both platform.