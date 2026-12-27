# Launch API for Atari programs

An Atari program can have the Multi-device launch a microfirmware that is already installed,
for example a game that wants its accelerator. The Atari does not restart, so the program can
wait for the microfirmware and carry on.

Booster answers once the user has booted to GEM. So does any other microfirmware that has this
API, so a program can also replace the accelerator another game left running. The API cannot
install apps, and it needs no network.

## Protocol

Booster installs an `STMD` cookie when it boots the Atari to GEM, and so do the other
microfirmwares that have the API. Its value is the address of this block in the cartridge,
`$FAF240` in all of them:

| Offset | Size     | Meaning                                                             |
| ------ | -------- | ------------------------------------------------------------------- |
| `0`    | Long     | `'STM1'` while the running microfirmware answers the command        |
| `4`    | Long     | Result, signed. Valid once the command's token has come back        |
| `8`    | 16 bytes | UUID of the running microfirmware. Booster has none: all zeros      |

The cookie means that a Multi-device was there when the Atari booted. It stays in the jar
whatever runs after that, so always check for `'STM1'` as well. The UUID means nothing without
it.

Send command `2` with a 16-byte payload, the app's UUID in `D3` to `D6`, with
`send_sync 2, 16` or the C example below. The answer is there when the token is back and the
seed has changed.

| Result   | Meaning                                                  |
| -------- | -------------------------------------------------------- |
| `1`      | Found and loading, or already running                    |
| `0`      | Not found: its `.json` or `.uf2` is not on the SD card   |
| `-2`     | The SD card can't be read                                |
| `-3`     | The payload is not a version 4 UUID                      |

Take any other negative result as an error too.

If the token doesn't come back, the microfirmware is busy, and it may still launch the app
later. The C example returns `-1` for this.

## After a 1

The Multi-device copies the app to flash and restarts. Until `'STM1'` is back with the app's
UUID:

- Don't run code from the cartridge, and don't trust what you read from it.
- Keep a timeout: the copy can still fail, and then Booster runs instead.

A microfirmware that doesn't have this API can be launched, but it never shows its UUID. Wait
for its own ready flag instead, with a timeout. Booster clears the cartridge's memory when it
starts, so a flag from an earlier run doesn't count.

The app then starts at every power on, until the user returns to Booster or a program launches
another one.

## Example

[`examples/atarist/sidecart.c`](../examples/atarist/sidecart.c) is a complete client:

```c
if (sidecart_running(uuid) ||
    (sidecart_launch(uuid) > 0 && sidecart_wait(uuid, 60))) {
  /* The microfirmware is running */
}
```

On a Mega STE, TT or Falcon, switch the data cache off around these calls. A read the cache
answers never reaches the cartridge.

## Adding it to a microfirmware

A microfirmware with this API can be replaced by any Atari program, without asking the user. Leave
it out if that could lose data, as with a drive emulator.

1. Install the `STMD` cookie at boot, with the value `$FAF240`, if it isn't there. Booster isn't
   involved when the Multi-device powers on with an app. `boot_gem` in
   [`main.s`](../term/atarist/src/main.s) does it on every TOS.
2. When ready for commands, write the app's own UUID to the block, then `'STM1'`. The first token
   seed must differ from the token in the cartridge, zero if its memory was cleared, or the first
   command looks answered at once.
3. On command `2`, write the result before the token. Answer `1` to the app's own UUID, and do
   nothing. For another, answer `1` if its `.json` and `.uf2` are both in the apps folder, or else
   one of the other results.
4. To launch another app, give the Atari time to read the answer, about a tenth of a second.
   Then hand over to Booster:
   - Write zero over `'STM1'`.
   - Copy the 16 bytes of the command's payload after the token, as they arrived, over the UUID.
   - Write `'LNCH'` where `'STM1'` was.
   - Restart into Booster with a watchdog reset, which keeps the RAM.

Booster launches that app before it starts WiFi. If it can't, it starts as usual.
