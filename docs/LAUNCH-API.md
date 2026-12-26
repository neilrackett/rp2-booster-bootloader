# Launch API for Atari programs

An Atari program can ask Booster to launch a microfirmware that is already installed, for
example a game that wants its accelerator. The Atari does not restart, so the program can
wait for the microfirmware and carry on.

It works while Booster is the running microfirmware, after the user has booted to GEM. It
cannot install apps, and it needs no network.

## Protocol

Booster installs an `STMD` cookie when it boots the Atari to GEM. Its value is the address of
two longs in the cartridge:

| Offset | Long     | Meaning                                                       |
| ------ | -------- | ------------------------------------------------------------- |
| `0`    | `'STM1'` | Booster is running and answers the command.                   |
| `4`    | Result   | Signed. Valid once the command's token has come back.         |

The cookie means that a Multi-device was there when the Atari booted. It stays in the jar after
Booster has launched another app, so always check for `'STM1'` as well.

Send command `2` with a 16-byte payload, the app's UUID in `D3` to `D6`, with
`send_sync 2, 16` or the C example below.

| Result   | Meaning                                                  |
| -------- | -------------------------------------------------------- |
| `1`      | Found and loading                                        |
| `0`      | Not found: its `.json` or `.uf2` is not on the SD card   |
| Negative | Reserved for errors                                      |

If the token doesn't come back, Booster is busy, and it may still launch the app later. The C
example returns `-1` for this.

## After a 1

Booster copies the app to flash and restarts the Multi-device. Until the app is up:

- Don't run code from the cartridge, and don't trust what you read from it.
- Wait for the app's own ready flag, with a timeout: the copy can still fail. Booster clears the
  cartridge's memory when it starts, so a flag from an earlier run doesn't count.

The app then starts at every power on, until the user returns to Booster.

## Example

[`examples/atarist/sidecart.c`](../examples/atarist/sidecart.c) is a complete client:

```c
if (sidecart_launch(uuid) > 0 && sidecart_wait(app_ready, 60)) {
  /* The microfirmware is running */
}
```

On a Mega STE, TT or Falcon, switch the data cache off around these calls. A read the cache
answers never reaches the cartridge.
