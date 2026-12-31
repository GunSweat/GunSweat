# How MobileScreen works

[Project](https://github.com/GunSweat/MobileScreen) · [Download](https://github.com/GunSweat/MobileScreen/releases/latest) · [Back to profile](https://github.com/GunSweat)

MobileScreen shows your PC screen on your Android phone, or your phone screen on your PC. It sends the screen as a stream of JPEG pictures over your own network. There is no server in between and no account.

## The short version

1. The phone finds your PC on the local network and connects to it.
2. You press **Accept** on the PC.
3. One side captures its screen and sends pictures, the other side shows them.
4. If the connection is slow, pictures are skipped. The stream gets less smooth, but it does not fall behind.

## Connecting

The phone always connects to the PC, in both directions of sharing.

| | |
|---|---|
| Port | 47600 (TCP for the stream, UDP for finding the PC) |
| Works over | Wi-Fi, or USB with `adb reverse tcp:47600 tcp:47600` |
| Direction 1 | The phone shows the PC screen |
| Direction 2 | The PC shows the phone screen |

The connection itself (finding the PC, Accept, message format) is handled by [PMB](pmb.md), which MobileMic uses too.

## The stream

```mermaid
sequenceDiagram
    participant S as Side that shares
    participant V as Side that watches
    S->>V: picture 1
    S->>V: picture 2
    Note over S: waits, two are unanswered
    V->>S: got one
    S->>V: newest picture
```

- Every picture is a complete JPEG. A skipped picture never damages the next one.
- At most **two** pictures may be on the way without an answer.
- While waiting, the sender keeps only the **newest** picture and drops older ones. That keeps the delay low.
- If nothing on the screen changes, the last picture is sent again every second, so the connection does not look dead.

## Where the pictures come from

| Sharing | How it is captured |
|---|---|
| Linux PC | The desktop asks which screen or window to share. PipeWire delivers it, GStreamer turns it into JPEGs. |
| Windows PC | The main monitor is captured directly, without the mouse pointer. |
| Android phone | Android's own screen capture, after you allow it. |

## Picture settings

Both sides can change these while it is running.

| Setting | Message | Range | Default |
|---|---|---|---|
| Longer side of the picture | `side` | 480 to 2560 px | 1600 |
| JPEG quality | `quality` | 20 to 95 | 70 |
| Pictures per second | `fps` | 5 to 60 | 30 |

Values outside the range are moved to the nearest allowed value.

The presets on the phone:

| Preset | Size | Quality | fps |
|---|---|---|---|
| Fast | 960 | 50 | 30 |
| Balanced | 1280 | 65 | 30 |
| Sharp | 1600 | 70 | 30 |
| Best | 2560 | 85 | 30 |

## Pausing

Pausing sends a black picture instead of the screen. Each side has its own pause button. If you pause on the PC, the phone cannot undo it.

## Safety

- Every connection needs **Accept** on the PC.
- The pictures are **not encrypted**. Only use it on networks you trust.
- There is no remote control and no sound.

## If it does not work

| Problem | Try this |
|---|---|
| The phone does not find the PC | Check that both are on the same network, or type the address shown in the PC window |
| Still nothing | Open port 47600 for TCP and UDP in the firewall |
| It stutters | Choose the Fast preset, or use a USB cable |
| Linux: capture does not start | Install GStreamer with the PipeWire and JPEG plugins |
