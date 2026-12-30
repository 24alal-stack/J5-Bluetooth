# J5 Bluetooth

I built this Windows app to read Bluetooth diagnostics from the T-Box in my Australian JAECOO J5 EV. I used it to check SIM details and 4G activity. Live battery, range and odometer readings remain unconfirmed on my car.

## Download for Windows x64

[Download J5 Bluetooth 3.1 for Windows](https://github.com/24alal-stack/J5-Bluetooth/releases/download/v3.1/J5-Bluetooth-EN-Portable.zip) · [Release notes](https://github.com/24alal-stack/J5-Bluetooth/releases/tag/v3.1)

Sign in with the GitHub account that accepted the invitation. Extract the ZIP, then run **J5-Bluetooth-EN.exe**. You don't need Python, Codex or a CarLinko account.

## Check your own car

1. Turn on Bluetooth on a Windows PC or laptop with Bluetooth Low Energy support. Keep it awake and close to your parked vehicle.
2. Close other apps connected to the T-Box. Select your own CHR device in the list. If you're unsure which device belongs to you, stop before connecting.
3. Click **Watch 77 02**. The reader enables notifications and sends a single operating mode query per connection.
4. Click **View 77 02** to review incoming diagnostic messages. **Stop & analyse** saves and checks the recording. **Saved 77 02** lets you review previous results.

The reader does not issue vehicle controls or change SIM settings. The diagnostic messages can describe past events. Available information varies by vehicle and firmware.

## Sharing a result

Full SIM identifiers are visible by default. Click **Hide private IDs** before taking a screenshot and check that your device name and numbers are covered. Keep raw recordings private. Use **Save redacted report** and review the text before sharing it.

If you try the reader, I'd be interested to hear which model, market and firmware you have and how many diagnostic messages you received.

## Acknowledgements

This is an independent owner project. I used the [ha-carlinko integration](https://github.com/jebentancour/ha-carlinko) as a reference for the Bluetooth messages. See its [license](ha-carlinko-LICENSE.txt) and the third-party notices in the portable ZIP.
