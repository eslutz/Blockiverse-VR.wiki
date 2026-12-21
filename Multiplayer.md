# Multiplayer

Blockiverse VR supports two-player co-op over your local Wi-Fi network. One player hosts the shared world from their headset, and the other joins from the same network. Voice chat happens through Meta Quest party chat, so you can talk the whole time with no in-game setup.

## What You Need

- Two headsets (Meta Quest 3 or Quest 3S, in any combination) on the **same Wi-Fi network**
- The **same version** of Blockiverse VR on both headsets — a headset running an incompatible version of the game is refused when it tries to join
- Optionally, a Meta Quest **party chat** for voice — see [Voice Chat](#voice-chat)

Headset-hosted LAN sessions hold two players, the host and one guest. A dedicated server has its own player limit.

## Hosting a Session

1. From the title menu, select **LAN Multiplayer**.
2. Select **Host**.
3. The status line changes to **"Hosting LAN session. Join at &lt;address&gt;:7777."** — that address is your headset's address on your Wi-Fi network. (If your headset has more than one network connection, more than one address is listed; any of them works.)
4. Your session is announced on the network, so your friend should see it appear in their list without you reading the address out. If it does not show up, tell them the address and they can type it instead.

The first time you host, the game creates a fresh survival world just for multiplayer. It is saved separately from your single-player worlds and comes back every time you host, so your co-op progress builds up across sessions.

If the host's world uses an older layout, choose **New World** to start a separate co-op save, or **Cancel** to leave without hosting. The original stays on the host's headset. Future hosting sessions resume the new save. Everyone should use the same game version. Dedicated server operators should keep the old world directory and choose a new one in the server configuration.

## Joining a Session

Both players may see a loading screen while the game prepares the terrain. Movement and editing become available when the HUD appears.

1. From the title menu, select **LAN Multiplayer**.
2. Sessions found on your network are listed on the screen, showing the host's headset name and how many players are in. Select one to join it.
3. If nothing is listed, tap the **Host LAN IP** field, type the address shown on the host's screen, and select **Join**. You only need the address itself — the connection port is handled automatically. (To reach a server on a non-standard port, type `address:port`.)

The list updates while the LAN Multiplayer screen is open and clears out sessions that stop
being announced. Some Wi-Fi routers block headsets from seeing each other's announcements (often
called "client isolation" or "AP isolation"); on those networks the list stays empty and typing
the host's address still works normally. A session that is already full is shown but cannot be
selected.

Once connected, you are placed into the host's world automatically. The status light on the screen turns green while you are connected.

Everyone is told when someone arrives or leaves: a short sound plays and a message appears on
screen. This works the same way from every seat — as a guest you hear the other guests come and
go, not only your own connection. Players who were already in the world when you joined do not
announce themselves as arrivals, but you are told when they leave.

Two things deliberately stay quiet. A headset that is refused at the door (see
[Troubleshooting](#troubleshooting)) never counts as having joined, so nothing announces it
arriving or leaving. And when the host stops the session, nobody is announced as leaving — the
world closed, which is one event, rather than each player departing in turn.

To get back into a session you were just in, use **Reconnect** — it reuses the last address you joined so you don't have to retype it.

## Joining a Dedicated Server

If a server reports an earlier world layout, the operator should keep the old directory intact and set `world.dir` to a new, empty location before starting the server. Guests can rejoin when the new world is ready.

Someone in your group can run a **dedicated Blockiverse server** on a computer, so the world stays
up even when nobody is wearing a headset and players outside your Wi-Fi network can join. Joining
one works exactly like joining a LAN session: type the address the server's operator gives you
(add `:port` if they give you one) and select **Join**. Servers you join successfully are
remembered, most recent first, so you only type an address once.

Three extra controls on the LAN Multiplayer screen exist for servers:

- **Server password** — some servers require one. Type it once; after a successful join it is
  remembered for that server. If a join fails with a message about the server password, ask the
  operator for the current one.
- **Encrypted** — turn this on if the operator says their server uses encryption. The connection
  will not work with the switch in the wrong position, so follow what the operator tells you.
- Some servers also verify your Meta account when you join. There is nothing to set up on your
  side — if the server cannot verify you, it will say so.

The server must run the **same version** of Blockiverse VR as your headset, just like a host. If
you want to run a server yourself, the operator guide ships with the server download.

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
| "The LAN session is full." | The session has reached its player limit. Try again when someone leaves. |
| "The host is running a different version of Blockiverse VR." | Update both headsets to the same version. The game refuses mismatched builds at the door rather than letting the two worlds drift apart during play. |
| A message about blocks, items, or recipes not matching | Same cause as above — the two headsets are running different versions. Update both. |
| "The host refused the join request." | Check that both headsets are on the same Wi-Fi network and running the same build. |
| A message about the server password | The server requires a password, or the one remembered for it has changed. Type the current one into **Server password** and join again. |
| Joining an internet server never connects | Check the address and port with the operator, and check the **Encrypted** switch matches what they told you. |
| No sessions listed | Your router may block headsets from seeing each other's announcements. Type the host's address into the **Host LAN IP** field instead. |

Still stuck? See [[Known Issues and Support|Known-Issues-and-Support]].

---

See also: [[Getting Started|Getting-Started]] · [[Controls]] · [[Gameplay and Worlds|Gameplay-and-Worlds]] · [[Survival Guide|Survival-Guide]]
