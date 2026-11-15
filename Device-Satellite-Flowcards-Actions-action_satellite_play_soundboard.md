[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Play Satellite's Soundboard Sound

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Play a sound listed by Soundboard on Satellite.

## Before you start

Install Soundboard (`com.athom.soundboard`) on the receiving Homey. Verify a sound plays locally and that the model supports audio.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `file` | **Required** autocomplete Soundboard file from Satellite. Pick an item with its `id`; it is not a Controller filename. |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Fetches autocomplete sounds from Satellite’s Soundboard API, then asks Satellite to post `/<file.id>/play` to that app. The sending listener expects true; error objects/network failures reject.

## Example

Choose a sound you already tested in Soundboard on Satellite. Pick the paired device first, then that sound in this card’s File picker. Run once and expect the same sound on the receiving speaker, not Controller.

## Limits and troubleshooting

Sounds are listed from Satellite, not Controller. Typing a filename is not selecting an autocomplete object. Installation and audible output must be checked on the receiving Homey.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>satellite_<wbr>play_<wbr>soundboard</code>. Scope: **Homey (Satellite) device action**. Display title: **Play Satellite's Soundboard Sound**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/101_action_satellite_play_soundboard.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
