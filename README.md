# gowiz

Control WiZ smart bulbs from the terminal. It talks to the bulbs directly on
your local network (UDP port 38899), so there's no WiZ account or cloud in the
loop.

There's a keyboard-driven TUI for everyday use and a plain CLI for scripts.

## Build

Needs Go 1.26.

```sh
make build      # or: go build -o bin/gowiz .
./bin/gowiz     # opens the TUI
```

No bulbs around? `./bin/gowiz --mock` runs against fake ones.

## TUI

Vim-ish keys: `j`/`k` to move, `h`/`l` for brightness, `Tab` to switch panels,
`Space` to toggle power, `v` to select several bulbs at once, `:` for commands.
`?` shows everything else.

## CLI

Most `:` commands from the TUI also work as one-off commands. Flags go before
the command:

```sh
gowiz --ip 192.168.1.50 on
gowiz scene ocean        # it remembers the last bulb you used
gowiz temp 2700
gowiz dim 40
gowiz all off
gowiz --json info
gowiz scan               # find bulbs on the network
gowiz room bedroom       # label the current bulb
```

## Circadian mode

`gowiz --daemon` moves your lights from cool and bright during the day to warm
and dim at night, re-syncing every minute. `gowiz --daemon --once` does a single
pass.

`gowiz service install` writes a systemd user unit (Linux) or a launchd agent
(macOS) for it. It doesn't start it, so enable it yourself:

```sh
systemctl --user enable --now gowiz-daemon                # Linux
launchctl load ~/Library/LaunchAgents/com.gowiz.daemon.plist  # macOS
```

## HTTP API

`gowiz --server` starts a REST API on port 8080, with docs at `/docs`. It
listens on all interfaces, accepts requests from any website, and has no auth
unless you pass `--api-key`. So pass one for anything beyond a quick try.

## Config

Names, rooms, groups and presets are saved to `~/.config/gowiz/config.json` on
Linux and `~/Library/Application Support/gowiz/config.json` on macOS. Use
`--config` to point somewhere else.

## Tests

```sh
make verify     # gofmt, vet, tests, race detector, build
```
