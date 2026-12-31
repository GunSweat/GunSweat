# How EasyMic works

[Project](https://github.com/GunSweat/EasyMic) · [Download](https://github.com/GunSweat/EasyMic/releases/latest) · [Back to profile](https://github.com/GunSweat)

EasyMic cleans up your microphone on Linux. It takes the sound from your real microphone, removes noise and offers the result as a second microphone called **EasyMic-Virtual-Mic**. Choose that one in Discord, OBS or any other program.

## The short version

1. A small background program, `easymicd`, listens to your real microphone.
2. It runs the sound through a chain of effects.
3. The result comes out of the virtual microphone.
4. You control it with `easymic`, in the terminal. You can close that at any time, the sound keeps running.

## The effect chain

The order matters, and it is always this:

> **Real mic → Denoise → Mix → Gate → Tone → Volume → Pitch → Limiter → Virtual mic**

| Step | What it does |
|---|---|
| **Denoise** | Learns what your background sounds like over about 2 seconds and removes it, even while you talk |
| **Mix** | Blends the cleaned sound with the original. 0 % means no denoise |
| **Gate** | Turns the sound down when you are not talking |
| **Tone** | Tilts the sound towards bass or treble, up to 12 dB |
| **Volume** | 0 to 200 % |
| **Pitch** | Shifts your voice up or down by up to one octave |
| **Limiter** | Catches loud peaks so nothing clips |

Denoise comes before the gate on purpose. With a closed gate in front of it, it would only hear silence and learn the wrong background.

The sound is 48 kHz, 16 bit, mono. The whole chain adds around 50 ms of delay.

## Settings

| Name | Range | Default | Meaning |
|---|---|---|---|
| `pitch` | -1 to 1 octaves | 0 | Voice higher or lower |
| `volume` | 0 to 200 % | 100 % | Loudness |
| `tone` | -12 to +12 dB | 0 | Bass or treble |
| `gate` | 0 to 100 % | 30 % | How strongly the gate works |
| `threshold` | -80 to -10 dB | -45 dB | How loud you must be to open the gate |
| `denoise` | 0 to 100 % | 50 % | How strongly noise is removed |
| `reduction` | 6 to 40 dB | 24 dB | The most that denoise may turn down |
| `mix` | 0 to 100 % | 100 % | Cleaned sound against original |

Fine tuning:

| Name | Range | Default |
|---|---|---|
| `gate-attack` | 1 to 200 ms | 10 ms |
| `gate-release` | 20 to 2000 ms | 150 ms |
| `gate-hold` | 0 to 1000 ms | 100 ms |
| `gate-damping` | 0 to 60 dB | 30 dB |
| `denoise-floor` | -80 to -20 dB | -55 dB |
| `denoise-smoothing` | 0 to 95 % | 70 % |

`gate-on`, `denoise-on` and `limiter-on` switch the effects on or off.

```sh
easymic set volume 120
easymic set threshold -48
easymic set limiter-on off
easymic monitor on      # hear yourself
easymic reset           # back to the defaults
```

## Talking to the background program

`easymic` is only a remote control. You can write your own: `easymicd` listens on a Unix socket and speaks JSON, one message per line.

**Socket:** `$XDG_RUNTIME_DIR/easymic.sock`

Send:

```json
{"command":"set","name":"volume","value":"1.2"}
```

Get back:

```json
{"type":"response","response":{"ok":true,"message":"VOLUME: 120 %"}}
```

The real answer also contains the current status and settings. `value` is always text. The socket uses raw numbers, so 120 % is `1.2` and full treble is `1`.

| Command | Needs | What it does |
|---|---|---|
| `status` | | Current status and settings |
| `subscribe` | | Like `status`, then live updates about 30 times a second |
| `set` | `name`, `value` | Change a setting |
| `get` | `name`, optional | Read settings |
| `toggle` | `name` | Flip a switch |
| `monitor` | `value`: `on`, `off` or nothing | Hear yourself |
| `devices` | `name`: `source` (default), `sink` or `all` | List audio devices |
| `source`, `sink` | `value` | Choose the microphone or the output |
| `latency` | `value` in ms, 5 to 500 | Delay for monitoring |
| `reset` | | Effects back to the defaults |
| `reload` | | Read the settings file again |
| `stop` | | End the background program |

## Where things are

| Path | Content |
|---|---|
| `~/.config/easymic/settings.json` | Your settings, saved automatically |
| `$XDG_RUNTIME_DIR/easymic.sock` | The control socket |
| `~/.local/state/easymic/daemon.log` | Log when started by hand |

## If it does not work

| Problem | Try this |
|---|---|
| No virtual microphone | `systemctl --user status easymicd` |
| You hear nothing while monitoring | Monitoring is off after every login. Press `M` or run `easymic monitor on` |
| People hear you twice in a screen share | Turn monitoring off while sharing |
| Your voice gets cut off | Lower `threshold` or `gate` |

EasyMic needs Linux with PipeWire or PulseAudio. The Windows download only proves that the code builds there, it does not process sound.
