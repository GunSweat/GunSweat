# How FakeHorizon works

[Project](https://github.com/GunSweat/FakeHorizon) · [Download](https://github.com/GunSweat/FakeHorizon/releases/latest) · [Back to profile](https://github.com/GunSweat)

Some Minecraft servers running Horizon only let Horizon clients in (`horizon-clients-only = true`). FakeHorizon is a client-side Fabric mod that answers the server's questions the way a Horizon client would, so your normal game can join.

## The short version

The server checks two things before you enter the world:

1. **What client are you?** It expects the answer `horizon`.
2. **Do you speak the Horizon protocol?** It asks a question and waits for the right reply.

Changing only the client name passes the first check and fails the second. FakeHorizon answers both.

## The conversation

All of this happens while joining, before you see the world.

```mermaid
sequenceDiagram
    participant S as Horizon server
    participant C as Your game with FakeHorizon
    S->>C: I am "horizon"
    C->>S: I am "horizon" too
    C->>S: Which payloads do you use?
    C->>S: I have no shared mods
    S->>C: Which payloads do you use?
    C->>S: None, but I speak version 1
    Note over S: Both checks passed
```

The exact bytes:

| Direction | Channel | Bytes | Meaning |
|---|---|---|---|
| Server to you | `minecraft:brand` | `horizon` | This is a Horizon server |
| You to server | `minecraft:brand` | `horizon` | Client name |
| You to server | `horizon:payloads` | `00 01` | Question, version 1 |
| You to server | `horizon:mod_list` | `00` | No shared mods |
| Server to you | `horizon:payloads` | `00 01` | The server's question |
| **You to server** | `horizon:payloads` | **`01 01 00`** | **The answer: version 1, nothing to declare** |

The last line is the important one. Without it the server refuses you with `missing response on horizon:payloads`.

The mod only starts this conversation after the server has said that it runs Horizon. On other servers it stays quiet.

## Installing

1. Install **Fabric Loader** 0.19.0 or newer for your Minecraft version.
2. Put **Fabric API** for the same version into the `mods` folder.
3. Download the FakeHorizon jar that matches your Minecraft version **exactly** and put it there too.

| Your version | Can it join a Horizon server? |
|---|---|
| 26.x | Yes |
| 1.21.x | No. The jars exist, but Horizon speaks the 26.x protocol and refuses older games earlier |

## Did it work?

Look for these lines in `logs/latest.log`:

```
[FakeHorizon] loaded: brand + horizon:payloads negotiation enabled
[FakeHorizon] Horizon server found: brand, query and mod list sent
[FakeHorizon] answered horizon:payloads Query with an Offer
```

| What you see | What it means |
|---|---|
| No line at all | The mod is not loaded. Check the version of the jar and Fabric API |
| Only the first line | The server did not say that it runs Horizon |
| All three, but still refused | The server needs mods or content you do not have |

## What it does not do

- It does **not** pretend to have mods. Servers that require mods on both sides still refuse you.
- It does **not** get around whitelists, bans or the account check.
- Only use it where you are welcome.

Not affiliated with Horizon, Mojang or Microsoft.
