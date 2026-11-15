[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Start Flowcard (1 text, 1 number, 1 yes/no value)

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Send a named event with 1 text, 1 number and 1 yes/no value.

## Before you start

Pair the receiving Homey and save a **1/1/1** Homesh Satellite trigger there before opening the name picker. Use a trusted LAN.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `name` | **Optional** autocomplete **Triggername**. Select a saved receiving event of this card size. A selected name overrides Tag. |
| `namebytag` | **Optional** text/Tag. Used as the event name only when no picker name is selected. Example: `WikiCheck`. Supply one of the two name fields. |
| `text1` | **Optional** text, labelled **Text 1**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `number1` | **Optional** number, labelled **Number 1**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `boolean1` | **Optional** checkbox, labelled **Yes/No 1**. Maps to the matching boolean token; undefined input becomes false (No). |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Select an event name or supply Tag. The action sends a `startFlow` request with `targetName: text1_number1_boolean1` and counts of 1 for each type. Missing optional values become empty text, 0 or false. The listener awaits the receiving trigger response. No output token reports remote actions completing.

## Example

On Satellite first, create this size's receiving trigger named `WikiCheck1`. Connect **Text 1** to a notification message. On Controller, use matching **Start Flowcard 1/1/1**, name `WikiCheck1`, Text 1 `Hello office`, Number 1 `42`, Yes/No 1 **Yes**. Leave other optional values unused. Save both Flows and run the sender. Expect the receiving notification **Hello office**. Change Text 1 and confirm the next notification changes.

Connect Number 1 to a numeric receiving action and Yes/No 1 to a boolean value/condition when you need them.

For the full setup/error path, see [Send your first event](Examples-Send-Event).

## Limits and troubleshooting

Use exact case and the same size on both ends. The name picker contains saved Homesh events of this size, not every Homey Flow. Current cards expose no debounce, overload, wait-option or return-value argument. Errors can occur after a request has started: avoid automatic retries for tasks that must not run twice.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>_<wbr>satellite_<wbr>startflow_<wbr>_<wbr>text1_<wbr>number1_<wbr>boolean1</code>. Scope: **Homey (Satellite) device action**. Display title: **Start Flowcard**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/201_action__satellite_startflow__text1_number1_boolean1.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
