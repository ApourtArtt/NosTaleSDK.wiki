The Stuff Manager allows creating up to one rarity (Rarity 9) and as many upgrades as you want (you can have a sword R9+147, for example)
![New glowing effect on weapon](https://user-images.githubusercontent.com/47370292/171753206-5de1648c-5bdc-472d-abf5-99ee2cbffc98.png)
This is ugly and big, but at least you know what we are going to talk about.

For the technical reason of why we are limited to rarity 9, basically it is caused by how the rarity and upgrade are retrieved from the eq packet it has no delimiter.\
If we receive 107, we know it is R7+10 (put the last character first and add a '+' after it).
If we receive 87, we know it is R7+8.
If rarity is now a 2 digits value, we can't know which part is the upgrade and which part is the rarity, example:
If we receive 127, is it R7+12 or R27+1 ? We can't - that is why there is such a limitation.

This is fixable though, but will take a lot of time for a poor benefit. This is not a project, at least for now.

# Weapon
## How to create a rarity
It is very simple. In the configuration, add this:
```cpp
.StuffConfig = {
    .AdditionalWeaponsGlow = glowsMap
    {
        { 9 /* The rarity you want to add/modify */, upgradeToGlow{}, },
    },
},
```
You are done. You created a rarity, it is useless, but it is created.\
Obviously, you are not really done, you probably want to create also some upgrades, let's see how to do it.

## How to create an upgrade
Take your config you just modified, and add this:
```cpp
.StuffConfig = {
    .AdditionalWeaponsGlow = glowsMap
    {
        { 9, upgradeToGlow
            {
                { 87 /* The upgrade you want to add */, WeaponGlow{} },
            },
        },
    },
},
```
You will be able to compile, and... You have successfully created the rarity 9 with the upgrade 87.\
You will be quite disappointed by looking at the result in game: the result is clearly not what was showing the image from the start.\
This is because the WeaponGlow has not been configured, yet.

Note: I call "glow" the graphical result of a rarity and an upgrade. R7+8 has a special glow, R7+9 another, etc.

## Add a glow to my rarity+upgrade
WeaponGlow has some parameters, 6 to be precise:
```cpp
class WeaponGlow
{
public:
    Bgra SecondaryGlowColor;
    float SecondaryGlowSize{ 0. };
    WeaponGlowingStyle SecondaryGlowStyle{ WeaponGlowingStyle::NO_GLOWING };
    Bgra PrimaryGlowColor;
    float PrimaryGlowSize{ 0. };
    WeaponGlowingStyle PrimaryGlowStyle{ WeaponGlowingStyle::NO_GLOWING };
};
```

`SecondaryGlowColor` and `PrimaryGlowColor` are colors, "Blue, Green, Red, Alpha" and will make sense really quickly. It has a range of [0;255], 0 in Alpha means transparent, 255 means opaque, 255 in Blue means it has a lot of blue.\
`SecondaryGlowSize` and `PrimaryGlowSize` are the size of the glow... I can not choose better variable names I guess. For example on the image above, it was 1.5 for secondary and 2 for primary.\
`SecondaryGlowStyle` and `PrimaryGlowStyle` are special. Think about +1, +2, +3, the glow turns around the weapon, while +8, +9, +10 are always there. This effect is handled by those two variables.\
Here are the possible values:
```cpp
enum class WeaponGlowingStyle : int8_t
{
	NO_GLOWING = 0, // +0 and negative rarity
	SLOW_CIRCULAR = 1, // +1, +2, +3, +4
	FAST_CIRCULAR = 2, // +4
	PROGRESSIVE = 3, // +5, +6, +7
	ALWAYS = 4, // +8, +9, +10
};
```
I wrote the "+" corresponding to the effect so you have a better idea, but this is not entirely true (on R7/8 stuff, it changes)

The image you saw at the beginning was using this configuration:
```cpp
.StuffConfig =
{
  .AdditionalWeaponsGlow = glowsMap
  {
      { 9, upgradeToGlow
         {
            { 100, WeaponGlow
                {
                    .SecondaryGlowColor = Bgra(255, 0, 0, 255),
                    .SecondaryGlowSize = 1.5,
                    .SecondaryGlowStyle = WeaponGlowingStyle::FAST_CIRCULAR,
                    .PrimaryGlowColor = Bgra(0, 0, 255, 255),
                    .PrimaryGlowSize = 2.,
                    .PrimaryGlowStyle = WeaponGlowingStyle::ALWAYS,
                },
             },
          },
      },
   },
},
```
And using a sword R9+100.

# Armor
Not yet implemented