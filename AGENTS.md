# AGENTS.md

## Project overview

Python multiplayer clone of Agar.io using TCP sockets and pygame. Three entry points:

- `server.py` — game server (port 5555)
- `game.py` — pygame client GUI
- `client.py` — network layer used by `game.py`

## Cursor Cloud specific instructions

### Dependencies

- Python 3.7+ (3.12 works)
- External package: `pygame` (all other imports are stdlib)
- No `requirements.txt` in repo; install with `pip install pygame`

### Before running the client

Per `README.md`, set `Network.host` in `client.py` to the IP printed when starting the server (e.g. `127.0.0.1` for local play). The default `192.168.0.187` is a placeholder for LAN play.

### Running services

Start the server first, then one or more clients:

```bash
python3 server.py
python3 game.py
```

The server prints `[SERVER] Server Started with local ip <IP>` — use that IP as the client host.

### Game behavior

- Lobby until a client connects from the same machine as the server, then the round starts.
- Window size is 1600×830; pygame needs a display (`DISPLAY` is set in Cloud Agent VMs).
- Client prompts for a player name (1–19 characters) on stdin before opening the window.

### Lint / tests

No automated test suite or linter config. Sanity check: `python3 -m py_compile server.py client.py game.py`.
