# Roblox Instance Vanish

A "vanish" system for Roblox. When a player turns **Vanish** on, their `Player` object disappears from `Players` on every other client: they no longer show up in the player list or in `Players:GetPlayers()`. The player stays on the server and keeps playing. Turning Vanish off puts the object back.

> Test with alt accounts: you need at least one other player to observe the effect.
> Test place: https://www.roblox.com/games/84785558388119/untitleme

---

## How it works

Everything rests on one trick: **on the observer's client**, the `Player` object's `Parent` is set to `nil`, while its original parent is remembered so it can be restored. The server-side `Player` is never touched. The server only tells the other clients to hide or restore that player.

### Event flow

```
Player clicks the button
        │
        ▼
LocalScript "turn" ──FireServer──► SendToVanish / SendToVanishFF   (client → server)
                                        │
                                        ▼
                      VanishingM.SetVanishState(plr, state)         (server)
                                        │
                  for every player except plr:
                                        ▼
                      GiveTheVanish / GiveTheVanishFF:FireClient    (server → clients)
                                        │
                                        ▼
                      VanishLocal (LocalScript on each observer)
                      plr.Parent = nil   /   plr.Parent = OrigParent
```

### Components

| Object | Type | Role |
|---|---|---|
| `Vanish` | Script | Entry point. Clones the RemoteEvent folder into `ReplicatedStorage`, calls `VanishingM.Init` and runs `LocalSide`. |
| `LocalSide` | ModuleScript | When a player joins, gives every player's `PlayerGui` the `VanishLocal` client script if it isn't there yet. |
| `VanishingM` | ModuleScript | Server logic: tracks hidden players, handles requests, broadcasts commands, syncs newly joined players. |
| `VanishLocal` | ScreenGui + LocalScript | Runs on every observer: hides and restores other players' `Player` objects, keeping the original `Parent` in a `VanishedPlrs` table. |
| `Vanish` (folder) | Folder | Four RemoteEvents: `SendToVanish`, `SendToVanishFF`, `GiveTheVanish`, `GiveTheVanishFF`. |
| `vanis` | ScreenGui | Toggle button labelled `Vanish: Enabled / Disabled`, with an `Enabled` BoolValue flag. |
| `turn` | LocalScript | Button handler: updates the text and color, fires the matching event to the server. |

### RemoteEvents

- `SendToVanish`: client → server, "I want to vanish".
- `SendToVanishFF`: client → server, "I want to come back".
- `GiveTheVanish`: server → clients, "hide player X".
- `GiveTheVanishFF`: server → clients, "restore player X".

### Logic details

- **A player never hides themselves.** Both the server (`player ~= plr`) and the client (a `LocalPlayer` check) skip the vanishing player.
- **New joiners.** When someone joins, `VanishingM` sends them `GiveTheVanish` for every already hidden player so they see the same state as everyone else.
- **Leaving.** On `PlayerRemoving` the player is removed from the hidden table.
- **Restoring.** `VanishLocal` stores each hidden player's original `Parent` in `VanishedPlrs[player]` and restores it on `GiveTheVanishFF`.
- **Server API** of the `VanishingM` module:
  - `VanishingM.IsVanished(player)`: returns `true` if the player is hidden.
  - `VanishingM.GetVanedPlrs()`: returns a list of hidden players that are still in the game.

---

## Usage

1. Open `Source (1).rbxlx` in Roblox Studio for a ready-made test place, or import `VanishSystem Src.rbxmx` into your own game (Insert from File).
2. Put the `Vanish` script in `ServerScriptService`. It must contain `LocalSide`, which in turn contains `VanishLocal` and `VanishingM` (the `.rbxmx` already has the right structure).
3. The `vanis` GUI with the button should end up in `StarterGui`.
4. Start the game with at least two clients. Press **Vanish** on one: that player disappears from `Players` on the other. Pressing it again brings them back.

From your own scripts you can trigger the toggle directly: `game.ReplicatedStorage.Vanish.SendToVanish:FireServer()` (and `SendToVanishFF` to return) from the relevant player's client.

---

## Limitations and notes

- **No permission check on the server.** `SendToVanish` is handled for any client, so any player can vanish. For a real game, add a check (for example a group, game pass or admin list) inside the `OnServerEvent` handler.
- **Only the `Player` object is hidden**, not the character in the world. Hiding the character model has to be done separately.
- **The effect is client-side.** Server scripts that read `Players` still see the vanished player. They are hidden only from observing clients.
- The extra arguments in `FireServer(player.Name, "lol")` are not used by the server. The player is identified by the first argument of `OnServerEvent`, which is the sender itself.
- Besides Vanish, `Source (1).rbxlx` contains a demo panel with other tools. This README covers only the Vanish system.

---

## Repository contents

- `VanishSystem Src.rbxmx`: source model of the Vanish system, for importing.
- `Source (1).rbxlx`: full test place with the demo panel.
