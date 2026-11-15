[Home](Home) → [Devices](Devices) → [Homey (Satellite)](Device-Satellite) → [Flowcards](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions)

# Start Flowcard (10 texts, 10 numbers, 10 yes/no values)

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Send a named event with 10 texts, 10 numbers and 10 yes/no values.

## Before you start

Pair the receiving Homey and save a **10/10/10** Homesh Satellite trigger there before opening the name picker. Use a trusted LAN.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `device` | **Required** paired Homey (Satellite). Choose the receiving Homey; filter is `driver_id=satellite`. |
| `name` | **Optional** autocomplete **Triggername**. Select a saved receiving event of this card size. A selected name overrides Tag. |
| `namebytag` | **Optional** text/Tag. Used as the event name only when no picker name is selected. Example: `WikiCheck`. Supply one of the two name fields. |
| `text1` | **Optional** text, labelled **Text 1**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text2` | **Optional** text, labelled **Text 2**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text3` | **Optional** text, labelled **Text 3**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text4` | **Optional** text, labelled **Text 4**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text5` | **Optional** text, labelled **Text 5**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text6` | **Optional** text, labelled **Text 6**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text7` | **Optional** text, labelled **Text 7**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text8` | **Optional** text, labelled **Text 8**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text9` | **Optional** text, labelled **Text 9**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `text10` | **Optional** text, labelled **Text 10**. Maps to the matching receiving text token; undefined input becomes empty text. |
| `number1` | **Optional** number, labelled **Number 1**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number2` | **Optional** number, labelled **Number 2**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number3` | **Optional** number, labelled **Number 3**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number4` | **Optional** number, labelled **Number 4**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number5` | **Optional** number, labelled **Number 5**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number6` | **Optional** number, labelled **Number 6**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number7` | **Optional** number, labelled **Number 7**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number8` | **Optional** number, labelled **Number 8**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number9` | **Optional** number, labelled **Number 9**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `number10` | **Optional** number, labelled **Number 10**. Maps to the matching numeric token; undefined input becomes 0. Match units/range to the receiving action. |
| `boolean1` | **Optional** checkbox, labelled **Yes/No 1**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean2` | **Optional** checkbox, labelled **Yes/No 2**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean3` | **Optional** checkbox, labelled **Yes/No 3**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean4` | **Optional** checkbox, labelled **Yes/No 4**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean5` | **Optional** checkbox, labelled **Yes/No 5**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean6` | **Optional** checkbox, labelled **Yes/No 6**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean7` | **Optional** checkbox, labelled **Yes/No 7**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean8` | **Optional** checkbox, labelled **Yes/No 8**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean9` | **Optional** checkbox, labelled **Yes/No 9**. Maps to the matching boolean token; undefined input becomes false (No). |
| `boolean10` | **Optional** checkbox, labelled **Yes/No 10**. Maps to the matching boolean token; undefined input becomes false (No). |


## Outputs

This card declares **no output tokens**. Its action result is not a token containing the remote Flow’s result, playback URL, or device state.

## Behavior

Select an event name or supply Tag. The action sends a `startFlow` request with `targetName: text10_number10_boolean10` and counts of 10 for each type. Missing optional values become empty text, 0 or false. The listener awaits the receiving trigger response. No output token reports remote actions completing.

## Example

On Satellite first, create this size's receiving trigger named `WikiCheck10`. Connect **Text 1** to a notification message. On Controller, use matching **Start Flowcard 10/10/10**, name `WikiCheck10`, Text 1 `Hello office`, Number 1 `42`, Yes/No 1 **Yes**. Leave other optional values unused. Save both Flows and run the sender. Expect the receiving notification **Hello office**. Change Text 1 and confirm the next notification changes.

To use every position, connect Text 2 through Text 10, Number 2 through Number 10, and Yes/No 2 through Yes/No 10 to separate receiving actions/values of the matching type. Sending position k becomes receiving position k; sizes do not auto-expand.

For the full setup/error path, see [Send your first event](Examples-Send-Event).

## Limits and troubleshooting

Use exact case and the same size on both ends. The name picker contains saved Homesh events of this size, not every Homey Flow. Current cards expose no debounce, overload, wait-option or return-value argument. Errors can occur after a request has started: avoid automatic retries for tasks that must not run twice.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>action_<wbr>_<wbr>satellite_<wbr>startflow_<wbr>_<wbr>text10_<wbr>number10_<wbr>boolean10</code>. Scope: **Homey (Satellite) device action**. Display title: **Start Flowcard**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/flow/actions/210_action__satellite_startflow__text10_number10_boolean10.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js).
