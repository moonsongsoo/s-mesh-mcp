# S-Mesh MCP

Let Claude (or any MCP client) drive **S-Mesh**, the web 3D pre-processor and viewer at <https://s-mesh.com/home/>: open
LS-DYNA k decks (with includes), STEP and `.cae3d` models, show / hide / select / colour parts, read and change `*PART`, `*MAT`
and `*SECTION` cards, find parts by values (`t1<1`, `mid=2000001`, `sigy>300`), section views, tags, results (d3plot), pictures
and movies — on the S-Mesh page you have open, while you watch.

It is a **remote MCP server**: there is nothing to install or run. Claude talks to `https://s-mesh.com/mcp` with your token, and the
server passes each command to your own S-Mesh page in your browser.

## Set up

1. Sign in at <https://s-mesh.com/> (an S-Mesh account is needed).
2. On the S-Mesh page (`/home/`), open the account menu at the top left → **MCP Tokens…**, type a name (for example
   *MacBook Claude Code*) and press **New Token**.
3. Copy the line it shows (the token is shown only once) and run it in a terminal:

   ```sh
   claude mcp add --transport http s-mesh https://s-mesh.com/mcp --header "Authorization: Bearer smesh_…"
   ```

   Other MCP clients: a Streamable HTTP server at `https://s-mesh.com/mcp` with the header `Authorization: Bearer <token>`.
4. Keep an S-Mesh page open and signed in, with **Claude Control: On** in the account menu (the default).
5. In Claude Code, `/mcp` should show `s-mesh` connected. Ask, for example: *"Open my seat model from My Files in S-Mesh and show
   only the parts thinner than 1 mm."*

## What a token can do

- It reaches **only your own S-Mesh pages** (signed in as you, Claude Control on). It cannot see or drive anyone else's.
- While Claude drives a page, its top bar shows **Claude**; press it to stop Claude, or turn Claude Control off in the account menu.
- Revoke a token any time in **MCP Tokens…** (×): sessions using it stop at once. Up to 20 tokens per account.
- The server keeps only a hash of each token. Treat the token like a password; do not put it in shared files or repositories.

## How it works

| Tool | |
|---|---|
| `live_pages` | your open S-Mesh pages (device, size, model, state) |
| `target` | which page the other tools drive: `latest` (the default) or a page id |
| `screenshot` | a picture of the 3D view on that page |
| `upload_file` | hand a file from your computer to S-Mesh (base64, in pieces for a big one) |
| all S-Mesh commands | `open_files`, `parts`, `find_parts`, `color`, `hide`, `show_only`, `view`, `camera`, `section`, `part_card`, `set_ref_card`, `capture`, `save`, `movie`, `my_files` … |

The full list with parameters is [TOOLS.md](TOOLS.md), generated from the server each time S-Mesh is updated.

**Files.** The server cannot read files on your computer by their path. A file parameter takes:

- `"myfiles:<name>"`: a file in your S-Mesh My Files (the same on all your devices), or
- `"upload:<id>"`: a file sent first with `upload_file` (kept 10 minutes).

Files a command writes (`capture`, `save`, `movie`) come back in the answer: pictures as images, other files as base64 resources
(up to 25 MB; save bigger models to My Files with `save_my_file`).

## Examples

See [examples/](examples/): a deck from your computer, parts by thickness, a card change, a picture.

## Troubleshooting

| Message | |
|---|---|
| `401` / "An S-Mesh MCP token is needed" | the header is missing or the token was revoked: make a new token |
| "No S-Mesh page of yours is open" | open <https://s-mesh.com/home/>, sign in, keep Claude Control on |
| "… is in the background …" | on a phone or tablet, bring S-Mesh to the front; commands wait about 20 s |
| "give myfiles:<name> or upload:<id>" | a path on your computer was given: send the file with `upload_file` first |

## About

S-Mesh runs at s-mesh.com. This repository holds the documentation of its MCP server; the server itself is not open source.
Issues and requests are welcome here.
