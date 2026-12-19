# Hardware smoke test: RFCOMM transport (WH-CH720N)

A manual check of `src/HeadphoneControl.Platform.Windows` against a real headset. The probe sends only the read-only V2
init handshake. It never sends battery (`0x22`) or SET commands.

## 1. Prepare

1. Pair the WH-CH720N in **Settings > Bluetooth & devices** and make sure it shows as *Connected* (or at least
   *Paired* and switched on, within range).
2. Close the Sony | Headphones Connect app on your phone, or turn off Bluetooth on the phone. The headset allows only
   one host to use its control channel.
3. Close any other instance of Headphone Control or other Sony tools on this PC.
4. Optional: `Get-PnpDevice | Where-Object FriendlyName -like '*WH-CH720N*'` should list a
   `BTHENUM\{956C7B26-D49A-4BA8-B03F-B17D393CB6E2}...` node (the Sony V2 service, shown as an SPP serial port).

## 2. Run the explicit hardware tests

```powershell
dotnet test --project tests/HeadphoneControl.Platform.Windows.Tests -- --treenode-filter "/*/*/RfcommHardwareTests/*" --output Detailed
```

Expected: 3 tests pass.

| Test | Proves |
| --- | --- |
| `WhenPairedWhCh720nThenV2ServiceIsFound` | Discovery lists the headset with `Generation = V2` |
| `WhenConnectingToPairedWhCh720nThenConnectionReportsV2Service` | The RFCOMM socket opens on the V2 service UUID |
| `WhenV2InitHandshakeIsSentThenHeadsetReplies` | Bytes flow both ways |

The handshake sends `3E0C000000000200000E3C`. A reply like the following (captured 2026-09-27) is good:

```
3E 01 01 00000000 02 3C                                  ACK, seq 1
3E 0C 00 00000008 01 00 03 00 10 02 00 00 2A 3C          DATA_MDR seq 0, payload 01 00 03 00 10 02 00 00
(the DATA_MDR frame repeats because the probe does not ACK it)
```

## 3. Run the app

`dotnet run --project src/HeadphoneControl`, then check `headphone-control.log` beside the executable for:

- `Found N paired Bluetooth device(s)`
- `WH-CH720N (Bluetooth#Bluetooth...) advertises the Sony V2 service`
- `Opening RFCOMM socket to WH-CH720N: host (..), service {956c7b26-...}`
- `Connected to WH-CH720N over the Sony V2 RFCOMM service`

A warning `... does not advertise the V2 service but advertises V1` means that V2 commands must not be sent. Stop and
report it.

While connected, also check the window behaviour:

- Minimize: the window disappears into the tray, and the tray tooltip shows `Connected` and the battery level.
- Click the tray icon: the window comes back in its previous state (maximized stays maximized).
- Open `⋯` → Diagnostics…, minimize, restore, then choose Diagnostics… again: the window shows.
- `⋯` → Settings… → Theme → Dark switches the colours at once and is still selected after a restart.
- Tray → Exit closes the app and releases the headset.

Power off (the `24 03 01` command comes from Gadgetbridge and is **not yet verified** on the WH-CH720N):

- Power button → Turn off headphones: the headset switches off, the app shows `Not connected` without an alert, and
  stays disconnected until the headset is switched on again. Run with `--verbose` to see whether the headset ACKs
  the command before the link drops; if it doesn't, the app reports a failure although the headset switched off.

Automatic connect (`⋯` → Settings… → Connect automatically, on by default):

- With the headset on and connected to the PC for audio, start the app: it connects by itself about 2 s later
  (`WH-CH720N connected to this PC over Bluetooth`, then `connecting automatically` in the log).
- Switch the headset off, wait for `Disconnected`, switch it on: the app reconnects once Windows has the audio back.
- Choose Disconnect: the app stays disconnected while the headset stays on.
- Turn the switch off and repeat the power cycle: the app stays disconnected.
- Play music while starting the app: the audio must not stutter (watching paired devices should not start a
  Bluetooth inquiry scan).
- With the Sony app on a phone holding the control channel, power-cycle the headset: the app fails once, then logs
  `not connecting so soon after a failed connect` instead of retrying every few seconds.

## 4. Common failures

| Message contains | Likely cause / fix |
| --- | --- |
| `Sony headsets: none` | The headset is not paired, or pairing is stale. Remove it and pair it again. |
| `not in range or is switched off` | Turn the headset on and bring it closer. |
| `did not respond` / `refused the connection` | The phone app or another device holds the control channel. Disconnect the phone. |
| `already open by another connection on this PC` | Another test, app instance or Sony tool is connected. Close it and retry. |
| `access denied` / `denied by the user` | Check **Settings > Privacy & security > Other devices** (and *Bluetooth* app access), then re-run. |
| `Bluetooth radio is off` | Turn Bluetooth on. |
| `re-pair the headset` | The SDP record is missing. Remove the device in Windows and pair it again. |
