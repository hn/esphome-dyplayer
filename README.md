# DY-Player component for ESPHome

Controls DY-SV5W, DY-SV8F, DY-SV17F, DY-HV8F and DY-HV20T audio modules over
their UART interface. Tested with a DY-SV5W and a DY-HV8F.

Requires ESPHome 2026.12.0 or newer.

## Wiring

Set the DIP switches to UART mode: `CON3` on, `CON1` and `CON2` off.

Connect the module's `IO0/TX` to the RX pin and `IO1/RX` to the TX pin of the UART.

## Configuration

```yaml
external_components:
  - source: github://hn/esphome-dyplayer
    components: [ dyplayer ]

uart:
  tx_pin: D6
  rx_pin: D5
  baud_rate: 9600

dyplayer:

on_...:
  - dyplayer.set_volume: 15
  - dyplayer.play: 1
```

- **id** (*Optional*): ID of the player, needed with more than one.
- **uart_id** (*Optional*): ID of the UART bus.
- **update_interval** (*Optional*): How often the play state is queried.
  Defaults to `1s`. Set to `never` if the RX pin is not connected.
  `on_finished_playback` is not available then, and `dyplayer.is_playing` only
  follows the last action: it stays true after playback has ended by itself.
- **on_finished_playback** (*Optional*): Automation to run when playback ends
  by itself.

The module never sends on its own and does not acknowledge commands. The
component therefore asks for the play state at every `update_interval`; this is
what `dyplayer.is_playing` and `on_finished_playback` rely on. Without an answer
the component shows a warning.

## Actions

All actions accept `id` to select the player.

| Action | Parameter | Description |
| :----- | :-------- | :---------- |
| `dyplayer.play` | `file` (1-65535) | Play a file by its number. |
| `dyplayer.select` | `file` (1-65535) | Select a file without playing it. Stops playback. |
| `dyplayer.play_path` | `device`, `path` | Play a file by its path. |
| `dyplayer.start` | | Start playback, or resume after a pause. |
| `dyplayer.pause` | | Pause playback. |
| `dyplayer.stop` | | Stop playback. |
| `dyplayer.play_next` | | Play the next file. |
| `dyplayer.play_previous` | | Play the previous file. |
| `dyplayer.previous_folder_first` | | Play the first file of the previous folder. |
| `dyplayer.previous_folder_last` | | Play the last file of the previous folder. |
| `dyplayer.interlude_file` | `device`, `file` | Interrupt playback with a file, then continue. |
| `dyplayer.interlude_path` | `device`, `path` | The same, by path. |
| `dyplayer.stop_interlude` | | End the interlude and continue. Without an interlude it stops playback. |
| `dyplayer.set_volume` | `volume` (0-30) | Set the volume. The module starts with 20. |
| `dyplayer.volume_up` | | Increase the volume by one step. |
| `dyplayer.volume_down` | | Decrease the volume by one step. |
| `dyplayer.set_eq` | `eq_preset` | `NORMAL`, `POP`, `ROCK`, `JAZZ` or `CLASSIC`. |
| `dyplayer.set_mode` | `mode` | Set the play mode, see below. |
| `dyplayer.set_repeat_count` | `count` (1-65535) | Number of repetitions in the repeat modes. |
| `dyplayer.set_device` | `device` | `USB`, `SD_CARD` or `FLASH`. Stops playback. |

Actions with a single parameter also take it directly, as in the example above.

`file`, `volume`, `eq_preset`, `mode` and `count` are templatable.

### File numbers

The number is the position of the file on the storage device, in the order the
files were copied, not a number taken from the file name. Copy the files one by
one to an empty device to get a known order.

### Paths

Write paths as usual, e.g. `/MUSIC/00001.MP3`. Folder and file names may have up
to 8 characters (letters, digits, `_` and `-`), the extension is `MP3` or `WAV`.
`*` as the file name stands for the files of a folder: `/MUSIC/*.MP3`.

### Play modes

| Mode | Description |
| :--- | :---------- |
| `REPEAT` | Play all files, then start over. |
| `REPEAT_ONE` | Repeat the current file. |
| `ONE_OFF` | Play the current file and stop. Default after power on. |
| `RANDOM` | Play files in random order. |
| `REPEAT_FOLDER` | Play the files of the current folder, then start over. |
| `RANDOM_FOLDER` | Play the files of the current folder in random order. |
| `SEQUENCE_FOLDER` | Play the files of the current folder and stop. |
| `SEQUENCE` | Play all files and stop. |

## Condition

`dyplayer.is_playing` is true while a file is being played. A play action counts
at once; the next answer of the module confirms or corrects it. After a restart
it is false until the first answer, even if the module kept playing.

```yaml
on_...:
  - if:
      condition:
        not: dyplayer.is_playing
      then:
        - dyplayer.play: 1
```

Playing a file that does not exist is ignored by the module. `is_playing` then
turns false again with the next answer, and `on_finished_playback` runs.

## Noise when nothing is being played

With the _apparently_ 10W/20W models (DY-HV20T, DY-HV8F) a quiet hiss is always audible when files are not playing.
These use an `AP2001D` amplifier (sometimes additionally labeled `DY2435` or `DY2244`),
which likely has no working `SD` pin to temporarily switch off (sleep) the chip.
In any case, this is not correctly connected to the `BUSY` pin of the audio chip on the PCB.
As no data sheet is available for the amplifier, none of this can be checked and the doubt can be raised
as to whether it really delivers as good a performance as described by the dealers.

The 5W models work with an `LTK5128D` amplifier, which is switched off correctly via the `SD` pin when not in use.

## Credits

- [Chris Snijder](https://github.com/SnijderC) for [detailed DY-Player documentation and code](https://github.com/SnijderC/dyplayer).
- [Guillermo Ruffino](https://github.com/glmnet) for the DF-Player component.
- [smoluks](https://github.com/smoluks/DY-SV17F) has [docs and schematics for DY-Players](https://github.com/smoluks/DY-SV17F).
- [Garry](https://garrysblog.com/) has done some [interesting research for the DF-Player](https://garrysblog.com/2022/06/12/mp3-dfplayer-notes-clones-noise-speakers-wrong-file-plays-and-no-library/).
