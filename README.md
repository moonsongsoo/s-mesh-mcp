# S-Mesh MCP

Let Claude (or any MCP client) drive **S-Mesh**, the web 3D pre-processor and viewer at <https://s-mesh.com/home/>: open
LS-DYNA k decks (with includes), STEP and `.smh` (or older `.cae3d`) models, show / hide / select / colour parts, read and change `*PART`, `*MAT`
and `*SECTION` cards, find parts by values (`t1<1`, `mid=2000001`, `sigy>300`), section views, tags, results (d3plot), pictures
and movies — on the S-Mesh page you have open, while you watch.

It is a **remote MCP server**: there is nothing to install or run. Claude talks to `https://s-mesh.com/mcp` with your token, and the
server passes each command to your own S-Mesh page in your browser.
You connect by signing in to s-mesh.com once (OAuth), like any other connector.

## Set up

You need an S-Mesh account. Ask Claude Code *"install the S-Mesh MCP from github.com/moonsongsoo/s-mesh-mcp"*, or run:

```sh
claude mcp add --scope user --transport http s-mesh https://s-mesh.com/mcp && claude mcp login s-mesh
```

Run it in a terminal (on a Mac: the Terminal app). A browser opens s-mesh.com: sign in if you are not signed in already. That is
all; Claude Code keeps the sign-in from then on. Claude Code sessions started after this have S-Mesh; one that was already open
does not (start a new one). `--scope user` makes it work in every folder (without it, only in the folder you ran it in).

Keep an S-Mesh page open (<https://s-mesh.com/home/>), signed in, with **Claude Control: On** in the account menu (the default),
and ask, for example: *"Open my seat model from My Cloud in S-Mesh and show only the parts thinner than 1 mm."*

## What a connection can do

- A connection reaches **only your own S-Mesh pages** (signed in as you, Claude Control on). It cannot see or drive anyone else's.
- While Claude drives a page, its top bar shows **Claude**; press it to stop Claude, or turn Claude Control off in the account menu.
- The account menu → **MCP Tokens…** lists the connected apps; **Disconnect** stops one at once.

## How it works

| Tool | |
|---|---|
| `live_pages` | your open S-Mesh pages (device, size, model, state) |
| `target` | which page the other tools drive: `latest` (the default) or a page id |
| `screenshot` | a picture of the 3D view on that page |
| `upload_file` | hand a file from your computer to S-Mesh (base64, in pieces for a big one) |
| `upload_url` | an address for a big file (up to 1 GB): send the file from your computer with `curl -T <file> "<url>"`, its bytes stay out of the conversation |
| all S-Mesh commands | `open_files`, `parts`, `find_parts`, `color`, `hide`, `show_only`, `view`, `camera`, `section`, `part_card`, `set_ref_card`, `capture`, `save`, `movie`, `my_files` … |

The full list with parameters is [TOOLS.md](TOOLS.md), generated from the server each time S-Mesh is updated.

**Files.** The server cannot read files on your computer by their path. A file parameter takes:

- `"myfiles:<name>"`: a file in your S-Mesh My Cloud (the same on all your devices), or
- `"upload:<id>"`: a file sent first with `upload_file`, or with `upload_url` and `curl -T` for a big one (kept 10 minutes; an `upload_url` address takes one file, once).

Files a command writes (`capture`, `save`, `movie`) come back in the answer: pictures as images, other files as base64 resources
(up to 8 MB; a bigger file comes back as a one-time download address).

## Examples

See [examples/](examples/): a deck from your computer, parts by thickness, a card change, a picture.

## Troubleshooting

| Message | |
|---|---|
| `401`, "Needs authentication" | sign in again: run `claude mcp login s-mesh` in a terminal |
| `404`, "Session not found" | the session was idle for 24 hours or the server was updated: the client starts a new session by itself (in Claude Code, if the tools stop working, run `/mcp` and reconnect `s-mesh`); the page you last picked with `target` is picked again |
| "No S-Mesh page of yours is open" | open <https://s-mesh.com/home/>, sign in, keep Claude Control on |
| "… is in the background …" | on a phone or tablet, bring S-Mesh to the front; commands wait about 20 s |
| "give myfiles:<name> or upload:<id>" | a path on your computer was given: send the file with `upload_file` (or `upload_url` for a big one) first |

## Clients without sign-in (OAuth)

A web site that connects gets a consent page first. A client that cannot sign in at all can use a token instead: the account
menu → **MCP Tokens…** → **New Token** (shown once), sent as the header `Authorization: Bearer smesh_…`.

## About

S-Mesh runs at s-mesh.com. This repository holds the documentation of its MCP server; the server itself is not open source.
Issues and requests are welcome here.
