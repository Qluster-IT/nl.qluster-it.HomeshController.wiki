[Home](Home)

# Send your first event

**Contents:** [Before you start](#before-you-start) · [Prepare the receiver first](#prepare-the-receiver-first) · [Build the sending Flow](#build-the-sending-flow) · [Expected result](#expected-result) · [Five and ten values](#five-and-ten-values) · [Errors and next steps](#errors-and-next-steps)


## Before you start

Finish [pairing](Getting-Started) and choose your target **Homey (Satellite)** device, for example `Office Homey`. Both Homeys must be on the same trusted LAN. Use a notification test so a speaker/LED limitation cannot hide a working connection.

## Prepare the receiver first

Follow [Receive your first event](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/wiki/Examples-Receive-Event) on the receiving Homey. It creates a saved/enabled Satellite 1/1/1 **This Flowcard started** event named `WikiCheck`, with its **Text 1** token connected to a notification message.

Do not use Advanced Triggers or the Flow's display name as the destination.

## Build the sending Flow

1. On Controller, create a Flow you can start manually.
2. Add **Office Homey → Start Flowcard** with **1 text, 1 number, 1 yes/no** in **Then**.
3. Pick `WikiCheck` in **Triggername** after selecting the device.
4. Leave **Tag** empty. Fill **Text 1 = Hello office**, **Number 1 = 42**, **Yes/No 1 = Yes**.
5. Save and run the Flow.

For a name supplied by a token instead, leave the name picker empty and put that token in **Tag** (`namebytag`). Its exact string must match the receiving Triggername. A selected name overrides Tag.

## Expected result

The receiving Flow runs and notifies you with **Hello office**. Send `Second check` next and expect that exact changed text. The receiving test also shows how to connect **Number 1** and **Yes/No 1** to local Logic variables.

- `text1` → receiving **Text 1** → notification message
- `number1` → receiving **Number 1** → numeric value
- `boolean1` → receiving **Yes/No 1** → boolean value

The sending action waits for the trigger request response, not a remote device's final state. It exposes **no output tokens**.

## Five and ten values

To send five values of each kind, create the **5/5/5 receiving trigger first**, then choose Controller's **5/5/5 action**. Repeat for 10/10/10. Positions map one-to-one; they do not expand an existing 1/1/1 trigger automatically.

Example: use name `RoomStatus`, Text 1 `Office`, Text 2 `Occupied`, Number 1 `21`, Number 2 `45`, and Yes/No 1 **Yes**. Connect those matching receiving tokens to your own notification/Logic actions. Unused optional inputs default to empty text, zero and false.

## Errors and next steps

In Advanced Flow, connect the action's error path to a notification describing the failure. In a standard Flow, inspect the run/history and use your Homey client's available error handling. Do not assume an error means the remote actions never began, so avoid automatic retries for operations that should run only once.

For an empty picker, check [Trigger name missing](Troubleshooting#trigger-name-missing). For authorisation failure, repair with the target Satellite PIN rather than regenerating its token.

Next: [card inventory](Device-Satellite-Flowcards-Actions) or [more examples](Examples).
