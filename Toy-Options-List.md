### Toy Options

<details>
<summary><b>OSC Data</b></summary>

Enable or disable toy information to VRChat.
At the moment the only information sent with this option is the toy's battery life.
Click the clipboard to copy the parameter to use on your avatar.
VibeCheck will send the associated data to their respective endpoints.

The OSC data parameters are created based on the toy's name and how many of that same toy are connected.
- `toy_name` is the name of the toy lowercase and spaces replaced with underscores.
- `toy_duplicate_id` is how you use two of the same toy with different endpoints. If there is only one of a certain toy connected the duplicate id is always 0. The count starts at 0.

`vibecheck/osc_data/{toy_name}/{toy_duplicate_id}/battery`

</details>