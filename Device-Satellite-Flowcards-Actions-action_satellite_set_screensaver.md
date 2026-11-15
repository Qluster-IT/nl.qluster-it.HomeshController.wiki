[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Set Screensaver

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Select a LED-Ring Collection effect on Satellite.

## Before you start

Install LED-Ring Collection (`openmindnl.ledcollection`) on the receiving Homey and verify it supports that model. Pro 2023 is excluded by that app.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `screensaver` | **Required** autocomplete selection from Satellite’s LED-Ring Collection. Pick a real item carrying `id`, `uri`, and name; literal text is insufficient. |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Loads screensavers from Satellite’s LED-Ring Collection API. Autocomplete objects include ID, URI and name. For its recognised URI, Satellite posts `/screensaver/<id>` to LED-Ring Collection. Controller expects a true result.

## Example

Select the receiving device, then choose a known working effect in Screensaver autocomplete. Save and run. Expect that effect on the receiving older Homey’s ring. Test locally in LED-Ring Collection if the list is empty or nothing changes.

## Limits and troubleshooting

This is not an arbitrary RGB/effect editor or a speaker feature. It supports the LED-Ring Collection URI implemented in Satellite, not every LED app. Model filtering is not implemented on Controller; a visible card does not establish compatibility.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>satellite_<wbr>set_<wbr>screensaver</code>. Scope: **Homey (Satellite) device action**. Display title: **Set Screensaver**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/102_action_satellite_set_screensaver.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
