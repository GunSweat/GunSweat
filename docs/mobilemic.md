# How MobileMic works

[Project](https://github.com/GunSweat/MobileMic) · [Download](https://github.com/GunSweat/MobileMic/releases/latest) · [Back to profile](https://github.com/GunSweat)

MobileMic turns your Android phone into a microphone for your PC. The phone records, the PC app receives the sound and offers it to Discord, OBS and other programs as a normal microphone.

## The short version

1. The phone connects to the PC over Bluetooth, Wi-Fi or USB.
2. It records in small pieces of 10 ms and sends each one right away.
3. The PC app sets the volume and passes the sound to a virtual microphone.
4. You choose that microphone in any program.

> **Phone mic → Gain and gate → Bluetooth, Wi-Fi or USB → PC volume → Virtual microphone → Discord, OBS, ...**

## Connecting

| Way | Details | Accept needed |
|---|---|---|
| Bluetooth | The PC must be paired with the phone | No, only paired devices get in |
| Wi-Fi | Port 47601 (TCP for sound, UDP for finding the PC) | Yes, every time |
| USB | `adb reverse tcp:47601 tcp:47601`, address `127.0.0.1` | Yes, every time |

Finding the PC, Accept and the message format come from [PMB](pmb.md), which MobileScreen uses too.

## The sound

| | |
|---|---|
| Format | Uncompressed PCM, 16 bit, mono |
| Sample rate | 48,000 per second |
| Piece size | 960 bytes, which is 10 ms |
| Data rate | About 96 KB per second |

Nothing is compressed, so no quality is lost on the way.

## What the phone does

- **Recording mode:** normal, calls (echo cancelling) or unprocessed.
- **Noise suppression** and **automatic volume**, if the phone supports them.
- **Mic volume.**
- **Noise gate:** anything quieter than the limit is sent as silence. The gate stays open for 300 ms after you stop talking, so word endings are not cut off.
- **Mute and push to talk:** a muted phone keeps sending silence, so the connection stays alive.

## What the PC does

- Sets the volume from 0 to 300 %. Sound that gets too loud is capped.
- Shows the level.
- Hands the sound to the virtual microphone.

| System | Virtual microphone | Choose this in your program |
|---|---|---|
| Linux | Created by the app through PipeWire or PulseAudio, and removed again when it closes | **MobileMic** |
| Windows | Needs the free [VB-CABLE](https://vb-audio.com/Cable/) driver | **CABLE Output** |

Old sound is dropped instead of piling up, so the delay cannot keep growing. The buffer on the PC holds about 43 ms on Linux and at most 100 ms on Windows.

## Messages

| Message | Direction | Meaning |
|---|---|---|
| Data | Phone to PC | A piece of sound |
| `mute 0` or `mute 1` | Both | Mute off or on |

## Safety

- Phones on the network need **Accept** on the PC every time.
- Sound over Wi-Fi is **not encrypted**. Only use it on networks you trust.

## If it does not work

| Problem | Try this |
|---|---|
| The phone does not find the PC | Type the address shown in the PC window, and open port 47601 for TCP and UDP |
| Windows: VB-CABLE not found | Install the driver, then restart the PC and MobileMic |
| Linux: no microphone | Check that `pactl` is installed. The microphone only exists while the app is open |
| Too quiet | Raise the mic volume on the phone or the volume on the PC |
