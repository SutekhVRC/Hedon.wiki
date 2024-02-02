VibeCheck isn't attached to any unity prefabs/setups. You can use VibeCheck with any animator logic you want to make, as long as you are sending a float parameter to VibeCheck. This could be a single VRChat Contact Receiver script, or a complex feature set where an animator sends different float values to different motors on a toy. This can allow fun interactions with your avatar like slapping a butt or pulling a chain etc.

## OSC

- VibeCheck can be configured so that each feature/motor of a toy is assigned to different OSC addresses.
- If you want a toy's feature/motor to use multiple OSC parameters, the best way to do this is to convert your animator logic and/or contact receiver scripts to all use the same OSC parameter and set that OSC parameter in VibeCheck.
- VibeCheck only reads Float parameters.
- If you add a parameter to an avatar remember to refresh the OSC config. I do this by deleting the OSC configuration files for my avatars and then changing out and back in to my avatar. The button in game never works for me.

# Premade Prefabs

**When adding a prefab remember to refresh your avatar's OSC config!**

I have created some prefabs to make setup a bit more simple, if you don't want to setup your avatar completely yourself.

- [Simple Contact Receiver](https://github.com/SutekhVRC/VibeCheck/wiki/Avatar-Setup#simple-contact-receiver-simple)
- [Constant system](https://github.com/SutekhVRC/VibeCheck/wiki/Avatar-Setup#constant-system-constant)

## Custom setup

If you want to make your own system for VibeCheck the only requirement is just that VibeCheck receives only float parameters for the toy motor parameters.

## Simple Contact Receiver (Simple)

The simple system is good for a quick and easy setup and uses just one contact receiver.

1. Import [VibeCheck Prefab Package](https://github.com/SutekhVRC/VibeCheck/raw/main/UnityPrefabs/VibeCheck_Prefabs.unitypackage).
2. In the "Simple" folder there is a folder for the default Simple prefab and folder for the TPS prefab.
3. Drag the prefab onto your avatar's armature wherever you want it to be.
4. Scale and move the prefab as needed. Keep in mind, the center of the sphere will be the maximum float value / motor speed.
5. If you are setting it up for a penetrator, you will want to put the center of the Contact sphere at the base of the penetrator.
6. If you are setting it up for an orifice, adjust it so the bottom of the sphere is slightly below or even with the orifice opening.
7. Add/Remove tags you want or don't want in the contact receiver.
8. Check "Allow Self" if you want to be able to activate the contact yourself.
9. Put the `vibecheck/simple/out` parameter in the VibeCheck application.
10. Once you have uploaded the avatar make sure to click the "Refresh OSC" button in VibeCheck (In settings). Then change out and back in to your avatar.

# Supported Penetration Systems

I highly recommend using Fluff's Toolbox to setup TPS for VibeCheck!

Using TPS with VibeCheck is as easy as setting the float parameters driven by TPS in your toy OSC parameters in the VibeCheck app.

## TPS **Orifice** with VibeCheck

Use the 'TPS_Internal/Orf/0/Depth_In' orifice parameter created by the TPS wizard.

![TPS Orifice](https://github.com/SutekhVRC/VibeCheck/raw/main/docs/VC_TPS_Orifice_Parameter.png)

## TPS **Penetrator** with VibeCheck

Use the 'TPS_Internal/Pen/0/RootRoot' penetrator parameter created by the TPS wizard.

![TPS Penetrator](https://github.com/SutekhVRC/VibeCheck/raw/main/docs/VC_TPS_Penetrator_Parameter.png)
