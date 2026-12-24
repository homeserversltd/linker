![Linker — Organize your NAS library without duplicating files](assets/hero.png)

# Linker

**Organize your NAS library without duplicating files.** Linker is a terminal browser built with Python and Textual that lets you walk your storage tree, gather files into a pocket, and drop hardlinks wherever your media apps expect them — one copy on disk, zero wasted space.

## Why Linker exists

Media servers, download clients, and personal archives rarely agree on folder layout. Copying files between folders doubles your storage bill, and moving them breaks seeding or sync paths.

Linker gives you a keyboard-first terminal browser built around hardlinks. Gather any set of files or directories with `space`, walk to the destination with `h j k l`, and press `d` to drop hardlinks. Safety-first deletion only removes directories that are empty or contain hardlinks, so pruning a view never wipes your underlying media.

## How it works

![How Linker organizes your NAS: Browse, Gather, Drop, Prune](assets/how-it-works.png)

1. **Browse** — Walk your NAS directories with `h j k l` (or mouse navigation).
2. **Gather** — Press `space` to collect files and directories into your pocket.
3. **Drop** — Press `d` (or `p` / `enter`) to create hardlinks in the target directory.
4. **Prune** — Delete hardlinks or empty link-only directories safely without losing the original data.

## Keybinds

| Key | Action | Description |
| --- | --- | --- |
| `h` / `l` | Up / Enter | Move to parent directory or enter selected directory |
| `j` / `k` | Down / Up | Move cursor down or up |
| `space` | Gather | Toggle selection into the pocket |
| `d`, `p`, `enter` | Drop | Create hardlinks for gathered items in the current folder |
| `r` | Rename | Rename the selected directory |
| `n` | New folder | Create a new directory |
| `delete` | Prune | Delete a hardlink or safe link-only directory |

## Part of the Sovereign 3

Linker is part of the **Sovereign 3** appliance suite from **HOMESERVER LLC**:

- **[Coronatio](https://github.com/HOMESERVERSLTD/coronatio)** — The Rust front-door portal for your house
- **[Harmonia](https://github.com/HOMESERVERSLTD/harmonia)** — Self-healing updates for appliances you own
- **[Caduceus](https://github.com/HOMESERVERSLTD/caduceus)** — One verified control plane across web, CLI, and desktop
- **[Keyman](https://github.com/HOMESERVERSLTD/keyman)** — Local-only credential vault with zero cloud accounts
- **[Noesis](https://github.com/HOMESERVERSLTD/noesis)** — Private AI workbench running on your own hardware
- **[Rebis](https://github.com/HOMESERVERSLTD/rebis)** — Fail-closed network posture for appliances on the road
- **[Vault](https://github.com/HOMESERVERSLTD/vault)** — Encrypted NAS storage and VPN-isolated services

Learn more at **[arpaservers.com](https://arpaservers.com)**.

## License

Linker is licensed under the **Business Source License 1.1**, converting to **GNU Affero General Public License v3.0** three years after each version's release. See [license](license) for the full terms.
