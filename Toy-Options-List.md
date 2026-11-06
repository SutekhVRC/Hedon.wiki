# Toy Options List

Click a toy in the sidebar to open its page. At the top you will see the toy's name, whether it is connected, how many features (motors) it has, a **Toy settings** button, and its battery level.

Below that is a row of **feature tabs**, one per motor, such as *Vibrator 1* or *Rotator 1*. Each tab shows whether the feature is on and how many parameters it has. Click a tab to edit that feature's settings.

<!-- Screenshot needed: a toy page showing the header, the feature tabs and the feature settings box. -->

Changes save automatically. Every slider shows its value next to it; click the number to type an exact value.

### Toy Options

These apply to the whole toy. Press **Toy settings** in the toy's header to show or hide them. They can open automatically when you view a toy: switch on *Open toy settings by default* in [Settings](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings).

<details>
<summary><b>OSC Data</b></summary>

Enable or disable sending toy information to VRChat.
At the moment the only information sent with this option is the toy's battery life.
While the toy is connected, click the clipboard icon next to *OSC Data* to copy the parameter address to use on your avatar.

The address is made from the toy's name and how many of that same toy are connected:

`vibecheck/osc_data/{toy_name}/{toy_duplicate_id}/battery`

- `toy_name` is the name of the toy, lowercase, with spaces replaced by underscores.
- `toy_duplicate_id` is how you use two of the same toy with different addresses. If only one of a certain toy is connected, the duplicate id is always 0. The count starts at 0.

The value is a float from 0.0 (empty) to 1.0 (full). See [Advanced Features](https://github.com/SutekhVRC/VibeCheck/wiki/Advanced-Features#vibecheck-osc-api).

</details>

<details>
<summary><b>Anatomy</b></summary>

Assign an anatomy tag to the toy. This is helpful for users or prefabs/tools that use the [VibeCheck OSC API](https://github.com/SutekhVRC/VibeCheck/wiki/Advanced-Features#vibecheck-osc-api) to disable/enable toys based on their anatomy tag. For example: if you have multiple DPS/TPS points that toggle on and off, you can use this tag to enable all toys tagged with `Vagina` and disable all toys with `Anus` etc.

</details>

<details>
<summary><b>Update Rate</b></summary>

How many times per second (in hertz) VibeCheck sends Bluetooth updates to the toy, from 1 to 20 Hz. Many toys only handle around 10 to 20 updates per second. Higher values can feel more responsive, but contribute to toy instability and use more battery.

Use this option to help with toys that malfunction because of too many incoming commands. For example, linearly actuating toys can become confused or overwhelmed and start glitching. To fix this, try turning the update rate down.

</details>

### Toy Feature Options

These apply to the selected feature (motor). The settings box has a header, then three sections: **Input**, **Output** and **Advanced**.

#### Header

<details>
<summary><b>Enabled</b></summary>

Enable or disable the feature. A disabled feature ignores all input. The feature tab shows "On" or "Off" so you can see this at a glance.

</details>

<details>
<summary><b>Test</b></summary>

Run the feature at a chosen power to check it works. Press **Test**, switch the test on, and set the power with the slider (or type a value). The test stops when you close the panel.

Testing is only available when:

- the toy is connected, and
- the feature's **Idle Speed** is set to 0 (see Advanced below).

If it is not available, hover the greyed-out Test button to see why.

</details>

#### Input

What drives the feature.

<details>
<summary><b>Parameters</b></summary>

The avatar parameters that control the feature. Type the parameter name after the `/avatar/parameters/` prefix shown in the box. Parameters can be float or boolean. Use **Add parameter** to add more, and the X button to remove one.

You can add as many parameters as you like, but adding a very large number may cause performance issues and lag, depending on your hardware. The motor level is set from the latest input of any of the parameters; there is no priority or order between them.

Each parameter has its own **mode** dropdown (see Mode below).

</details>

<details>
<summary><b>Processor</b></summary>

The feature's input processor. These are "systems" created for VRChat avatars. It has two dropdowns:

- **System**: the input processor.
- **Mode**: the processing mode applied to the processor's output (see Mode below).

For example, if you choose `Tps` as the System and `Smooth` as the Mode, the motor's level will be smoothed TPS input.

Supported input processors:

- `None`: Do not use an input processor.
- `Tps`: Process [TPS](https://www.poiyomi.com/TPS/wizard) parameters.
- `Sps`: Process [SPS](https://vrcfury.com/sps/) parameters. (The VibeCheck SPS implementation is based on the algorithm of [OGB](https://osc.toys/), the app by SPS's creator.)

</details>

<details>
<summary><b>Input Filter</b></summary>

An input filter isolates OSC parameters for the selected input processor.

For example, with the SPS input processor, you can filter for specific sockets or penetrators. This allows one or more SPS components to be isolated to a specific toy feature. You can find filter values by checking the avatar's controller parameters in Unity play mode. If you leave the expression menu labels as generated by the SPS script, you can simply type the exact expression menu label as a filter tag.

- Type a tag and press Enter to add it. Click the X on a tag to remove it.
- You may add as many filter tags as you want.
- Filter tags match if the OSC parameter contains the tag.
- If there are no filter tags, all parameters for the input processor are used.

</details>

<details>
<summary><b>Mode</b></summary>

The processing mode. The input processor and each parameter can each have their own mode. Each feature only has one value per mode, which applies to the whole feature. For example, if two parameters on a feature both use Smooth mode, they both use the same smoothing level.

Supported modes:

- `Raw`: Set the motor to the input value directly.
- `Smooth`: Queue the set number of values and set the motor to their average. (2 is recommended for the smoothing value.)
- `Rate`: The faster the float input moves, the higher the value sent to the motor. The lower the number, the more sensitive Rate mode is to movement; the higher the number, the less sensitive.
- `Constant`: Set the motor to the constant level you choose. Constant mode is ideal for **boolean** parameters: if the boolean is true the motor runs at the constant level, if it is false the motor stops. It also works with floats: 0.5 or above runs the motor at the constant level, below 0.5 stops it.

The level for each mode is set under **Advanced**.

</details>

#### Output

<details>
<summary><b>Range</b></summary>

The minimum and maximum motor power the feature will use, from 0 to 100. Drag either end of the slider, or click the numbers to type them.

An arrows icon next to the name means **Flip Input** is on.

</details>

#### Advanced

Click **Advanced** to expand these. To have it open automatically, switch on *Expand advanced feature options* in [Settings](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings).

<details>
<summary><b>Idle Speed</b></summary>

The motor power to use when no input is being sent, from 0 to 100.

**Idle only activates after the feature has received at least one input value within the Range.**

While Idle Speed is above 0, the feature's **Test** button is unavailable.

</details>

<details>
<summary><b>Flip Input</b></summary>

Flips float inputs after processing. This helps with toys that use a flipped motor input (0 == 100% and 100 == 0%).

</details>

<details>
<summary><b>Linear Speed</b></summary>

The requested linear position movement speed, in milliseconds (10 to 1000). The toy decides the actual speed; this is only the requested speed.

**Only shown for Linear features.**

</details>

<details>
<summary><b>Smooth Level</b></summary>

The smoothing queue size (1 to 20).

**Only shown when the processor or a parameter uses Smooth mode.**

</details>

<details>
<summary><b>Rate Level</b></summary>

The declination rate (0.1 to 2). A higher number means a higher declination rate (the motor slows down faster). You want to find a good balance ;)

**Only shown when the processor or a parameter uses Rate mode.**

</details>

<details>
<summary><b>Constant Level</b></summary>

The power used in Constant mode (0.01 to 1). For example, at 0.65, when Constant mode is active (float input 0.5 or above, or boolean input true) the motor runs at 65%.

**Only shown when the processor or a parameter uses Constant mode.**

</details>
