# pi-canvas

<img src="assets/pi-canvas-lockup-dark.svg" alt="pi-canvas logo" width="480">

A shared Excalidraw board for you and your Pi agent. Draw with the mouse in a Chrome app window beside your terminal. Pi can read the same scene and edit it through MCP. This is a macOS preview, not a native Rex pane.

## Start a board

You need Docker (tested with Colima), Node.js with `npx`, `jq`, and Git. For the window toggle, install Google Chrome, AeroSpace, and Rectangle. Configure AeroSpace to float canvas and terminal windows so Rectangle can resize them.

Clone this repo and run these commands from the clone. If you already have the single-board prototype at `~/.local/bin/pi-canvas`, move it aside before creating the link.

```sh
mkdir -p "$HOME/.local/bin"
ln -s "$PWD/bin/pi-canvas" "$HOME/.local/bin/pi-canvas"
pi install git:github.com/unnxt30/pi-canvas
```

From your project directory, run:

```sh
pi-canvas show
pi mcp add -l canvas --exposure deferred -- "$HOME/.local/bin/pi-canvas" mcp
```

If Pi is already running, use `/reload`. Trust the project to load its MCP entry. Run `/skill:pi-canvas Draw the request path` to load the [collaboration skill](skills/pi-canvas/SKILL.md). The skill guides Pi. The project MCP entry provides the canvas tools. Draw a question next to a box, then ask Pi to read the board before it answers. You can open and edit the board even when Pi is idle.

To use the board without AeroSpace or Rectangle, run `pi-canvas url` and open the printed address in a browser.

## Keep boards local

Each project has its own loopback address, container, and Docker volume. The project is the Git root or, outside Git, the current directory. Start new projects one at a time in this preview. The port registry is not synchronized across simultaneous launches.

Run `pi-canvas save architecture` to export and commit an `.excalidraw` file in the local Git store under `~/.pi-canvas/boards`. Use distinct project directory names to avoid collisions in this preview. Configure a Git author before saving. `pi-canvas load architecture` replaces the live scene. Save the current board first if you want to keep it. The CLI does not push boards to a remote.

## Free memory

`pi-canvas hide` parks the window and keeps it connected. `pi-canvas close` closes the window. `pi-canvas stop` stops the project's container without deleting its volume. `pi-canvas ls` reports container memory. `pi-canvas gc` stops boards with no open viewer, even if a Pi session still has an MCP connection. Don't use `gc` while Pi is editing a board without a viewer.

The default container limit is 256 MiB. Set `PI_CANVAS_MEMORY` before creating a container to change its limit. The Chrome app windows share a profile and run outside that limit.

The board server and MCP tools come from [mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw). The server is intended for local use. Do not expose the board port to other machines.
