[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Play URL

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Request audio from a URL; see the current missing-method limitation.

## Before you start

You need a real audio URL reachable by Satellite and supported audio hardware. Check the known source limitation below before using this as your connection test.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `url` | **Required** text containing a complete HTTP/HTTPS audio-file URL accessible from Satellite. Not a web player/login page. The current sending path may fail before download. |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

The current listener calls `this.playUrl(args)`, but SatelliteDriver defines no such method. The catch rejects with “Something went wrong with the play url.” It may therefore never contact Satellite. The receiving API itself does have a `playUrl` handler.

## Example

For a future/runtime-fixed sending path, choose the paired device and a short MP3 URL from a server you control; the expected result would be that file playing on Satellite. In the checked source, expect the missing-method path to be a blocker. Instead, start a receiving Flow that uses its own already-working media app, or use the separate Micro Web Server card with its required server setup.

## Limits and troubleshooting

This is a documented source defect, not a reason to rotate a PIN. Audio needs accepted MIME types and current size limits; a successful converter response is not proof of sound. No stop or volume argument exists.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>satellite_<wbr>play_<wbr>url</code>. Scope: **Homey (Satellite) device action**. Display title: **Play URL**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/101_action_satellite_play_url.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
