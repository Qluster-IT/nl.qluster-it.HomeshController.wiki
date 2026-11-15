[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Play Controller's Micro Web Server sound

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Play a file hosted by Micro Web Server on Controller.

## Before you start

Run Micro Web Server on Controller, with FTP browsing normally on 5081 and file delivery on HTTP 5080. Satellite must have supported audio hardware and reach Controller.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `file` | **Required** autocomplete file from Controller’s Micro Web Server FTP browser. Directories are rejected; the file object must have `isFile` true. |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Browses FTP on Controller’s local address. Rejects directory selections. Builds an HTTP URL on fixed port 5080 using the selected file ID and posts it to Satellite’s `playUrl` handler. Resolves only for a true result; failures reject.

## Example

Put a short known-good MP3 on Controller’s Micro Web Server. Select this card, the receiving Homey, and that file from autocomplete; save and run once. Expect that sound on Satellite. If the browser fails, check FTP first; if playback fails, check HTTP reachability/media type.

## Limits and troubleshooting

No FTP credential/host controls, no configurable HTTP delivery port, and no stop/volume token. Use the actual accepted [media sizes](Features-and-Limitations#audio-and-screensavers).

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>satellite_<wbr>play_<wbr>microwebserver</code>. Scope: **Homey (Satellite) device action**. Display title: **Play Controller's Micro Web Server sound**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/101_action_satellite_play_microwebserver.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
