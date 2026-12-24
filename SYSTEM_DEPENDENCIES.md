# System dependencies (not pip-installable)

Derived 2026-12-23 alongside `requirements.txt` by mining every import
across the tree. Everything below must be installed from the OS package
manager / GNU Radio distro builds before `pip install -r requirements.txt`
will produce a working runtime. This host (DGX Spark, Python 3.14.9, no
Xvfb) is NOT currently provisioned for these -- see "Python version" below.

## GNU Radio core

| Import | Package |
|---|---|
| `gnuradio` (824 files), `pmt` (263) | `gnuradio` (apt: `gnuradio`, `python3-gnuradio`) |
| `osmosdr` (85) | `gr-osmosdr` |
| `limesdr` (41) | `gr-limesdr` |
| `iio` (12) | `gr-iio` |
| `uhd`, `pyuhd` | `uhd` (`uhd-host`, `python3-uhd`) |
| `gr_bluetooth` | `gr-bluetooth` |

## GNU Radio OOT modules (flow-graph scripts only)

Used by `Flow Graph Library/maint-3.8/` scripts, not by `fissure/` core:

| Import | Package |
|---|---|
| `adsb` (15) | `gr-adsb` |
| `X10` (18) | `gr-x10` (verify distro name) |
| `zwave_poore` (21), `tpms_poore` (9), `garage_door` (8), `vehicle` (2) | `gr-zwave-poore` / `gr-tpms-poore` (verify) |
| `dect2` (15) | `gr-dect` |
| `ieee802_11` (1), `ieee802_15_4` (1), `ieee802_15_4_oqpsk_phy` (1) | `gr-ieee802.11`, `gr-ieee802.15.4` |
| `rds` (4) | `gr-rds` |
| `nrsc5` (3) | `gr-nrsc5` |
| `acars` (1) | `gr-acars` |
| `bluetooth` (1), `clapper_plus` (2), `generatedssuper` (16), `foo` (8), `paint` (1), `DLFCN`/`dl` (1 each), `AISTX` (1), `cv2x` (1), `gps` (1) | Unresolved -- local/generated or OOT; not found as files in the repo. Confirm per-flow-graph before installing. |

## Other system packages

| Need | Package |
|---|---|
| `pyshark` (pip) | `tshark` (Wireshark CLI) |
| `gpsd` (pip) | `gpsd` daemon + `libgps-dev` |
| `PyQt5` GUI + `web_bridge/deploy*.py` | `xvfb` (DISPLAY :99) |
| `librtlsdr` (RTL-SDR flows) | `librtlsdr-dev` |
| PostgreSQL | `docker compose up -d` (see `docker-compose.yml`) |

## Python version

The `Installer/OS/*.py` scripts target Ubuntu 18.04-24.04 / Kali 23.1 /
DragonOS, i.e. Python 3.8-3.12. Two compatibility facts from the mining:

- **88 files import `distutils`** -- removed from the stdlib in Python 3.12.
  `setuptools` (in `requirements.txt`) restores the shim; do not drop it.
- **`Flow Graph Library/maint-3.10/` is Python 2** (27 files fail `ast`
  parsing under Python 3: bare `print` statements). That tree is dead code
  on any Python 3 runtime; leave it for archaeology or delete it.

## Vendored, not dependencies

`Tools/v2verifier-master/` (vehicle, gui, txrx, v2v_security,
ReplayAttacker) and `Tools/OpenSniffer-0.1/` ship their own code in-repo.
Do not pip-install replacements for them.
