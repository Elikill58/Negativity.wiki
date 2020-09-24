# Custom set back

Now on V2, you have some available option to set custom back options.

# General

_(Don't forget to set the "set_back.active" to true)_

In "set_back" section of the cheat module config, there is "action", which is a list.

This is an example of action :

![](https://media.discordapp.net/attachments/380375427425763330/758798251792138270/unknown.png)

Who is works ?

2 ways :

- With Json style

`{"type":"setBackType", "key":"keyForSetback", "value":"valueForSetBack"}`

- With ":" separator

`setBackType:keyForSetback:valueForSetBack`

The type identify the name of the action

The key and values are specific of the set_back.

## Potion Effect

Type: `potion_effect`

The key have to be a potion effect, such as "Regeneration" or "Speed".

The value can be :

- Empty. To keep default config : Infinite effect, level 1.
- `Time:Amplifier` The time have to be in seconds, such as /effect command. The amplifier is also like the effect command.

Example:
- `potion_effect:speed:` : Give Speed 1 effect.
- `potion_effect:blindness:20:2` : Give 20 seconds of Blindness II


## Teleport

Type: `teleport`

The key refer to the direction of teleportation.
Now, you can set key to :
- `UP` : One block up.
- `DOWN` : One block down.
- `CUSTOM` : Set your own vector. Check below.

If you **don't** set key as `custom`, the value if the multiplicator of the vector. For example, you set the key to "UP" and multiplicator to 3, the player will be teleported 3 block upper.

When you are using **custom**, you have to set the vector yourself. You need to use `x,y,z`. For example, to do like UP, you have to set value: `0,1,0`.

Example :
- `teleport:down:5` : Teleport player 5 block below.
- `teleport:custom:0,5,8` : Teleport player 5 block up and 8 block in Z direction.