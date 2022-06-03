It is easy to replace wings by a new one you just created. But it is impossible to add wings without removing another.\
With this module, it is possible.\
Since the configuration is rather straight forward, this will be the first point discussed.\
The second point will be how to add wings into NSeffData.NOS/NStpeData.NOS.

![image](https://user-images.githubusercontent.com/47370292/171806525-f85e72a9-2191-4068-82aa-e65b20d2d483.png)

# Technically, what are wings
Wings are just like emotes, it is a texture stored in NStpeData.NOS, a configuration (position relative to the character, colors, etc.) in NSeffData.NOS.\
If on your character you have a command such has $eff, $effect or something related, you would be able to add normal +15 wings by doing $eff 1209.\
It means that when you are wearing those wings through an SP, your character has, somewhere, 1209 stored. This happens in `TNTSpecialWingFx`, at offset 0x10.

# Add a new wing
This is a 3 steps process:
1) Add it in the configuration
2) Add a texture
3) Add an effect

## Add a wing in the configuration
First we need to add the wing through coding, else we will only able to make it appears through a command such as $eff, $effect.\
As written earlier, it is pretty straight forward and is self described:
```cpp
.WingsConfig =
{
    .AdditionalWings = wingsMap
    {
        { 25 /* The wing Style */, levelToId
            {
                { 1 /* The wing upgrade (+1) */, 11111 /* The NSeffData.NOS entry file */ },
                { 2, 11111 },
                { 3, 11111 },
                { 4, 11111 },
                { 5, 11111 },
                { 6, 11111 },
                { 7, 11111 },
                { 8, 11111 },
                { 9, 11111 },
                { 10, 11111 },
                { 11, 11111 },
                { 12, 11111 },
                { 13, 11111 },
                { 14, 11111 },
                { 15, 11111 },
                { 16, 11111 },
                { 17, 11111 },
                { 18, 11111 },
                { 19, 11111 },
                { 20, 11111 },
            },
        },
    },
    .AdditionalAuras = levelToId
    {
        { 20 /* Upgrade */, 7907 /* The NSeffData.NOS entry file */ },
    },
},
```
Note: I did not talk about Auras. It is the same idea, but there is no wings style to {upgrade, aura id} mapping. Every auras are common for every wing style.

## Add wings texture
Rather easy, unarchive NStpeDataXX.NOS (you can use [OnexExplorer]https://github.com/Pumba98/OnexExplorer for that), choose an ID for your texture, let's say 1336955346.\
The texture can not be stored in whichever NStpeDataXX.NOS file. We need to calculate in which one it will be stored.
The calculus is rather simple though: ID % 8. In our case, 1336955346 % 8 = 2, so it will be NStpeData__02__.NOS.
For the sake of simplicity, I duplicated 1336934936.png which is in NStpeData00.NOS (obvious, since it is divisable by 8!)
After creating the new NStpeData.NOS, you are done with this step. Don't forget to move the file in NostaleData directory.

## Add the corresponding effect
TODO