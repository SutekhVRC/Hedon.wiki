VibeCheck isn't attached to any unity prefabs/setups. You can use VibeCheck with any animator logic you want to make, VibeCheck supports boolean and float parameters. This could be a single VRChat Contact Receiver script, or a complex feature set where an animator sends different float/boolean values to different motors on a toy. This can allow fun interactions with your avatar like slapping a butt or pulling a chain etc.

## OSC

- VibeCheck can be configured so that each feature/motor of a toy is assigned to different OSC addresses.
- If you want a toy's feature/motor to use multiple OSC parameters, the best way to do this is to convert your animator logic and/or contact receiver scripts to all use the same OSC parameter and set that OSC parameter in VibeCheck.
- VibeCheck reads Float & Boolean parameters. 
- If you add a parameter to an avatar remember to refresh the OSC config. Use the `Refresh OSC` button in the VibeCheck settings. The button in game never works for me.

**When adding a prefab remember to refresh your avatar's OSC config!**

## Custom setup

If you want to make your own system for VibeCheck the only requirement is just that VibeCheck receives only float parameters for the toy motor parameters.

# Supported Penetration Systems

## TPS

The VibeCheck TPS implementation is equivalent to the old way to use [TPS](https://www.poiyomi.com/TPS/wizard) it is just automatically handled in the [TPS](https://www.poiyomi.com/TPS/wizard) input processor now. This may be changed in the future.

## SPS

The VibeCheck SPS implementation for the most part, follows the [SPS](https://vrcfury.com/sps/) creator's haptics app [OGB](https://osc.toys/)'s algorithm.

## ?PS

We want to add more penetration systems! If you are making one or know of one you want added let us know in the Discord, or file an issue on the github page!

