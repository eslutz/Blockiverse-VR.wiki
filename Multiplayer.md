# Multiplayer

Blockiverse VR supports two-player co-op over your local Wi-Fi network. One player hosts the shared world from their headset, and the other joins from the same network. Voice chat happens through Meta Quest party chat, so you can talk the whole time with no in-game setup.

## What You Need

- Two headsets (Meta Quest 3 or Quest 3S, in any combination) on the **same Wi-Fi network**
- The **same version** of Blockiverse VR on both headsets — a headset running an incompatible version of the game is refused when it tries to join
- Optionally, a Meta Quest **party chat** for voice — see [Voice Chat](#voice-chat)

Sessions hold exactly two players: the host and one guest. Anyone who tries to join a full session is turned away.

## Hosting a Session

1. From the title menu, select **LAN Multiplayer**.
2. Select **Host**.
3. The status line changes to **"Hosting LAN session. Join at &lt;address&gt;:7777."** — that address is your headset's address on your Wi-Fi network. (If your headset has more than one network connection, more than one address is listed; any of them works.)
4. Tell your friend the address. They type it on their headset to join.

The first time you host, the game creates a fresh survival world just for multiplayer. It is saved separately from your single-player worlds and comes back every time you host, so your co-op progress builds up across sessions.

## Joining a Session

1. From the title menu, select **LAN Multiplayer**.
2. Tap the **Host LAN IP** field and type the address shown on the host's screen. You only need the address itself — the connection port is handled automatically.
3. Select **Join**.

There is no automatic session discovery, so you always need the host's address. Once connected, you are placed into the host's world automatically. The status light on the screen turns green while you are connected.

To get back into a session you were just in, use **Reconnect** — it reuses the last address you joined so you don't have to retype it.

## The Host Owns the World

The hosting headset is the authority for everything in the shared world:

- The host checks and confirms every block change and survival action. Guests send requests and the host applies them — this is invisible in normal play and keeps both players' worlds perfectly in sync.
- Only the host saves the multiplayer world. It autosaves every 5 minutes while hosting, saves when the system pauses the game (for example when the headset goes to sleep), and saves again when the host stops the session.
- If the host quits or loses connection, the session ends for everyone — the guest is returned to the menu with a message and can rejoin once the host is hosting again. Progress up to the host's last save is kept.

## Your Single-Player Worlds Are Safe

Before hosting or joining, the game saves and closes whatever single-player world you have open. If that save fails for any reason, multiplayer refuses to start — your progress is never put at risk. Everything you do in co-op is stored in the host's separate multiplayer world and is never written over your own saves.

## Leaving and Rejoining

Your items are remembered. Each player carries a persistent identity that is introduced to the host on connect. If you disconnect or leave, the host holds on to your inventory and hands it back when you rejoin — this works even across separate hosting sessions, because guest inventories are stored in the host's world save.

## Stopping a Session

Select **Stop** on the LAN Multiplayer screen.

- **As the host:** the world is saved before shutting down, then the guest is disconnected with a session-ended message. If the save fails, the session stays running and the screen tells you why, so nothing is lost; selecting **Stop** again stops anyway, with a clear warning that the latest changes were not saved.
- **As the guest:** you simply disconnect. The world stays with the host.

## Voice Chat

Blockiverse VR deliberately has no built-in voice chat and never captures your microphone. To talk while playing, start a Meta Quest **party chat** with your friend from the Quest system menu — it runs alongside the game.

In the world, you see each other as your Meta avatars when they are available; otherwise the game shows a simple stand-in avatar. On accounts where Meta social features are restricted (such as child accounts), the game always uses the stand-in identity and avatar, and the LAN Multiplayer screen notes this.

## Troubleshooting

| What you see | What to try |
|---|---|
| "Unable to reach LAN session..." | Check that both headsets are on the same Wi-Fi network, that the host has already selected **Host**, and that the address was typed exactly as shown on the host's screen. |
| "LAN session ended because the host disconnected." | The host closed the game or lost connection. When they are hosting again, use **Reconnect**. |
| Join is refused | The session may already be full (two players), or the two headsets are running incompatible versions of the game — update both to the latest version. |

Still stuck? See [[Known Issues and Support|Known-Issues-and-Support]].

---

See also: [[Getting Started|Getting-Started]] · [[Controls]] · [[Gameplay and Worlds|Gameplay-and-Worlds]] · [[Survival Guide|Survival-Guide]]
