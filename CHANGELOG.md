# Changelog

## v1.1.1 - 2026-12-11

- **arp-scan without sudo**: `arp-scan` is tried as the current user first and only falls back to `sudo` if that fails (works when the capture device is readable, e.g. `/dev/bpf*` opened to the `admin` group on macOS).
- **Real source MAC on macOS**: without root, macOS hides the interface MAC from `arp-scan` (`02:00:00:00:00:00`), so replies were addressed to nobody. The MAC from `ifconfig` is now passed via `--srcaddr`/`--arpsha`.
- **Fix `--timeout`**: it was passed to `arp-scan` as the per-host timeout, so with retries the scan always outlasted the subprocess limit and fell back to ping. It now only caps the whole scan; `arp-scan` keeps its default per-host timeout (scan ~20s → ~2s).

## v1.1.0 - 2026-11-13

- **macOS support**: default interface/gateway via `route -n get default`, IP/MAC/netmask via `ifconfig`.
- **Bonjour on macOS**: service discovery through the built-in `dns-sd` (no `avahi-browse` needed).
- **Local Network privacy workaround**: on macOS the script re-executes itself with Apple's `/usr/bin/python3`, since unsigned interpreters (e.g. Homebrew Python) get masked MACs (`02:00:00:00:00:00`) and an empty ARP table. Disable with `IPSCANNER_NO_REEXEC=1`.
- **No-sudo fallback**: if `arp-scan` can't run (no root), a parallel ping sweep + kernel ARP table (`arp -an`) is used instead (Linux and macOS).
- `from __future__ import annotations` so it runs on Python 3.9 (macOS system Python).
- Bumped version to 1.1.0.

## v1.0.0 - 2026-05-14

- **Signal handling**: SIGINT/SIGTERM now exits cleanly with a message instead of leaving zombie processes.
- **Parallel DNS resolution**: all reverse lookups now run concurrently via `ThreadPoolExecutor`, significantly reducing scan time on larger networks.
- **Gateway detection**: actual gateway IP is read from `ip route show default` and highlighted in output; no longer assumes `.1`.
- **`--subnet CIDR`**: scan a specific subnet instead of auto-detecting with `--localnet`.
- **`--no-bonjour`**: skip avahi-browse for faster scans.
- **`--json`**: machine-readable JSON output including `is_gateway`, `is_self`, and `services` fields.
- **`--csv`**: CSV output for use in scripts and spreadsheets.
- **`--timeout S`**: configurable arp-scan timeout (default: 15s).
- **`--api`**: query macvendors.com API for unknown MACs, with persistent local cache at `~/.local/share/ipscanner/api_cache.json`.
- Bumped version to 1.0.0.

## v0.9.1 - 2026-05-09

- Added a local vendor database compiler based on the official IEEE MA-L, MA-M, and MA-S registries.
- Improved manufacturer detection by preferring the local IEEE dataset over raw `arp-scan` text.
- Added cautious heuristics for randomized private MAC addresses.
- Removed duplicate `arp-scan` entries from the final device list.
- Added `--version` support.
