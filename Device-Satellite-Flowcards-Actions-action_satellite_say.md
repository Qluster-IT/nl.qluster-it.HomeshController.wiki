[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Start TTS (Google)

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Ask Satellite to speak Google-generated audio.

## Before you start

Use an audio-capable Satellite with internet access. Set this Controller device’s Language first (default en-GB). No separate Google Services app or Google account is required.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `text` | **Required** text to speak. Keep under 200 characters. Uses the device Language setting; do not send private text to Google. |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Generates a Google text-to-speech audio URL and posts `playUrl` to Satellite. The listener does not await that post before reporting success. Empty text returns false; an over-200-character branch returns an Error object, not normal rejection.

## Example

Set Language to en-GB. Choose the receiving device and text `Please check the front door`. Run once and listen on Satellite. Expect speech in the selected language. Use a harmless short phrase and check Satellite logs if the sending card succeeds but stays silent.

## Limits and troubleshooting

Keep text under 200 characters. Text/language are sent to Google; do not use private text. The remote model and external voice service must support playback. The card exposes no generated URL/token and does not prove speech finished.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>satellite_<wbr>say</code>. Scope: **Homey (Satellite) device action**. Display title: **Start TTS (Google)**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/102_action_satellite_say.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
