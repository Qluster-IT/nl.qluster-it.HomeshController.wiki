[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Start TTS (Athom)

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Ask Satellite to speak through Athom speech.

## Before you start

Verify Athom speech works locally on the receiving Homey. Satellite requests speech-output permission; unsupported hardware does not gain a speaker.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `text` | **Required** text to speak with the receiving Homey’s Athom speech output. |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Posts `sayAthom` with the supplied text. Satellite calls `homey.speechOutput.say(text)`. Controller does not await the request before resolving, so sending success is not a remote completion signal.

## Example

Pick the paired device and text `Please check the front door`. Save and run. Expect speech on Satellite using its own speech output, not the Controller Language setting. If silent, run the receiving Homey’s own speech action first.

## Limits and troubleshooting

Device Language is for Google only. No output token, voice selector, speed, volume, stop or completion argument is published. Check the receiving Homey rather than relying on the sending result.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>satellite_<wbr>say_<wbr>athom</code>. Scope: **Homey (Satellite) device action**. Display title: **Start TTS (Athom)**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/103_action_satellite_say_athom.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
