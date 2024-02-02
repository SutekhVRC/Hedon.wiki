VibeCheck isn't attached to any unity prefabs/setups. You can use VibeCheck with any animator logic you want to make, VibeCheck supports boolean and float parameters. This could be a single VRChat Contact Receiver script, or a complex feature set where an animator sends different float values to different motors on a toy. This can allow fun interactions with your avatar like slapping a butt or pulling a chain etc.

## OSC

- VibeCheck can be configured so that each feature/motor of a toy is assigned to different OSC addresses.
- If you want a toy's feature/motor to use multiple OSC parameters, the best way to do this is to convert your animator logic and/or contact receiver scripts to all use the same OSC parameter and set that OSC parameter in VibeCheck.
- VibeCheck reads Float & Boolean parameters. 
- If you add a parameter to an avatar remember to refresh the OSC config. I do this by deleting the OSC configuration files for my avatars and then changing out and back in to my avatar. The button in game never works for me.

# Premade Prefabs

**When adding a prefab remember to refresh your avatar's OSC config!**

I have created some prefabs to make setup a bit more simple, if you don't want to setup your avatar completely yourself.

- [Simple Contact Receiver](https://github.com/SutekhVRC/VibeCheck/wiki/Avatar-Setup#simple-contact-receiver-simple)

## Custom setup

If you want to make your own system for VibeCheck the only requirement is just that VibeCheck receives only float parameters for the toy motor parameters.

# Supported Penetration Systems

I highly recommend using Fluff's Toolbox to setup TPS for VibeCheck!

Using TPS with VibeCheck is as easy as setting the float parameters driven by TPS in your toy OSC parameters in the VibeCheck app.

## TPS **Orifice** with VibeCheck

Use the 'TPS_Internal/Orf/0/Depth_In' orifice parameter created by the TPS wizard.

![TPS Orifice](https://github.com/SutekhVRC/VibeCheck/raw/main/docs/VC_TPS_Orifice_Parameter.png)

## TPS **Penetrator** with VibeCheck

Use the 'TPS_Internal/Pen/0/RootRoot' penetrator parameter created by the TPS wizard.

![TPS Penetrator](https://github.com/SutekhVRC/VibeCheck/raw/main/docs/VC_TPS_Penetrator_Parameter.png)
