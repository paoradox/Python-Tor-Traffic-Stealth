# Python-Tor-Traffic-Stealth

Cross-platform Python scripts (Windows, Linux, macOS) that help route your traffic through Tor with bridge support, MAC address randomization, and a network killswitch that monitors for IP leaks.

## Features

Each platform script (`paranoid_windows.py`, `paranoid_linux.py`, `paranoid_mac.py`) provides the same four-step workflow:

1. **MAC address spoofing** — generates a randomized MAC address and applies it to the specified network interface.
2. **Bridge collection** — automatically fetches `obfs4` bridges from the Tor Project's bridge API, with a manual-entry fallback if the automatic fetch fails or is rate-limited.
3. **Torrc injection** — auto-detects (or prompts for) your `torrc` config path and writes the collected bridges into it, enabling bridge-based connections.
4. **Killswitch** — verifies the Tor SOCKS proxy is reachable, fetches your Tor exit IP, then continuously monitors your public IP for leaks. If a leak is detected, you're prompted to disable the network interface, keep monitoring, or stop.

## Tech Stack

- **Python 3**
- [`requests`](https://pypi.org/project/requests/)
- [`requests[socks]`](https://pypi.org/project/requests/) (SOCKS proxy support, used for routing checks through Tor)

## Prerequisites

- Python 3
- [Tor](https://www.torproject.org/) — required for the `inject()` and `killswitch()` functions
- `obfs4proxy` — required for bridge support (used by `inject()`)
- Tor Browser or a running Tor service, connected before running the killswitch step

Installing Tor per platform:

| Platform | Command |
|---|---|
| Windows | Download installer from [torproject.org](https://www.torproject.org) or `winget install TorProject.TorBrowser` |
| Linux | `sudo apt install tor obfs4proxy` (Debian/Ubuntu) |
| Mac | `brew install tor obfs4proxy` |

Note: `generate()` and `set_mac()` (the MAC-spoofing functions) do **not** require Tor — they only touch the network interface and will work independently.

## Installation

Clone the repository and install the Python dependencies:

```bash
git clone https://github.com/paoradox/Python-Tor-Traffic-Stealth.git
cd Python-Tor-Traffic-Stealth
pip install -r requirements.txt
```

## Usage

Run the script matching your OS. Each requires administrator/root privileges to change your network interface's MAC address and (on the killswitch path) to disable it if a leak is detected.

```bash
# Windows (run as Administrator)
python paranoid_windows.py

# Linux (run with sudo)
sudo python3 paranoid_linux.py

# macOS (run with sudo)
sudo python3 paranoid_mac.py
```

Before running, check your network interface name and update the `INTERFACE` variable near the bottom of the script if needed:

| Script | Default interface |
|---|---|
| `paranoid_windows.py` | `Ethernet` (check with `netsh interface show interface`) |
| `paranoid_linux.py` | `eth0` |
| `paranoid_mac.py` | `en0` |

The script will walk through MAC spoofing, bridge collection, torrc injection, and the killswitch in order — follow the on-screen prompts at each step.

## Configuration

- **Network interface:** set the `INTERFACE` constant in the script's `__main__` block to match your system's actual interface name.
- **Torrc path:** the script attempts to auto-detect common `torrc` locations per OS; if not found, you'll be prompted to enter the path manually.

## Troubleshooting

- **"Tor SOCKS proxy is NOT reachable at 127.0.0.1:9150"** — make sure Tor Browser (or the Tor service) is open and fully connected before running the killswitch step.
- **"Permission denied" when writing torrc** — run the script with Administrator (Windows) or `sudo` (Linux/macOS) privileges.
- **Bridge fetch returns no results / rate limited** — the script automatically falls back to manual bridge entry; get bridges from [bridges.torproject.org](https://bridges.torproject.org) or by emailing `bridges@torproject.org` with the message `get transport obfs4`.
- **MAC address change fails** — ensure the script is run with elevated privileges, or set the MAC manually via your OS's network settings / Device Manager.

## Project Structure

```
Python-Tor-Traffic-Stealth/
├── paranoid_windows.py   # Windows version
├── paranoid_linux.py     # Linux version
├── paranoid_mac.py       # macOS version
├── requirements.txt
└── README.txt
```

## License

Apache License 2.0
