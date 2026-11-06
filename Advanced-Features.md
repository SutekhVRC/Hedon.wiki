# VibeCheck OSC API

VibeCheck has an OSC API so your avatar can control the app. The API is early in development and has a few endpoints.
To use the API, the parameter on your avatar must be a synced parameter.

Synced parameters include:
- Parameters listed in the VRCExpressionParameters script.
- Contacts and Physbones script parameters.

All addresses below are avatar parameters, so the full OSC address starts with `/avatar/parameters/`. For example, `vibecheck/state` is sent as `/avatar/parameters/vibecheck/state`.

# Endpoints

## App Specific Endpoints

Turning the app on and off uses **two different parameters**: one that works while VibeCheck is off, and one that works while it is on.

#### Turn VibeCheck on (and look for toys)

<details>
 <summary><code>State</code> <code>IN</code> <code><b>vibecheck/state</b></code> </summary>

Set this parameter to `true` while VibeCheck is **off** to turn it on. VibeCheck also starts a 10-second scan for toys.

Only `true` is used; `false` does nothing. To turn VibeCheck off, use `vibecheck/api/state` below.

##### Parameters

> bool (true = turn on and scan)

</details>

#### Turn VibeCheck off

<details>
 <summary><code>API State</code> <code>IN</code> <code><b>vibecheck/api/state</b></code> </summary>

Set this parameter to `false` while VibeCheck is **on** to turn it off. Any scan in progress stops.

Only `false` is used; `true` does nothing. To turn VibeCheck on, use `vibecheck/state` above.

##### Parameters

> bool (false = turn off)

</details>

## Toy Specific Endpoints

#### Enable or disable all toys that are assigned a specific anatomy tag.

<details>
 <summary><code>Anatomy</code> <code>IN</code> <code><b>vibecheck/api/anatomy/{ANATOMY_TYPE}/enabled</b></code> </summary>

This endpoint enables or disables every feature of all connected toys with the given anatomy tag. Set a toy's anatomy tag under [Toy settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#toy-options). There are two states: enabled (true) and disabled (false). Works while VibeCheck is on.

##### Parameters

> bool (true = enable / false = disable)

> ANATOMY_TYPE

Anatomy address parameter types (not case-sensitive):
```
Anus
Breasts
Buttocks
Chest
Clitoris
Face
Feet
FootL
FootR
HandLeft
HandRight
Hands
Labia
Mouth
NA
Nipples
Penis
Perineum
Testicles
Thighs
Vagina
Vulva
Wrist
```

</details>

#### Send the battery life of a specific toy to VRChat as the specified avatar parameter.

<details>
 <summary><code>OSC Data</code> <code>OUT</code> <code><b>vibecheck/osc_data/{toy_name}/{toy_duplicate_id}/battery</b></code> </summary>

VibeCheck sends the battery level of the toy to VRChat as an avatar parameter. Turn this on per toy with **OSC Data** in [Toy settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#toy-options).

While the toy is connected, click the clipboard icon next to *OSC Data* to copy the address. The toy name is lowercase with spaces replaced by underscores. The duplicate id increments when more than one of the same toy is connected (starting at 0), so you can use two or more of the same toy. Keep the duplicate id in mind when adding the copied parameter to your avatar!

##### Parameters

> float (battery level 0.0 - 1.0)

</details>
