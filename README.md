# DUALNET

![DUALNET banner](docs/banner.png)

**Advanced dual-network diagnostics for rooted Android.**

DUALNET is a Magisk / KernelSU / APatch module that monitors Wi-Fi and mobile data at the same time. It reports both interfaces, their IPv4/IPv6 addresses, the active default network, DNS health, reachability and latency from a small background daemon, with a Liquid Glass WebUI and a terminal CLI.

Version **1.0.6** · Android 12–17 target · ARM64 · no permanent system changes.

---

## What it does

- Detects Wi-Fi and mobile data interfaces and their addresses.
- Detects whether each radio is enabled and whether each interface is attached.
- Reports which interface currently owns the default route.
- Detects default-network switches and records them in the log.
- Tests DNS resolution and Internet reachability (ICMP) and measures latency.
- Keeps both radios enabled on request (`KEEP_WIFI_ON`, `KEEP_MOBILE_DATA_ON`).
- Applies an opt-in TCP tweak set (`ENABLE_TCP_TWEAKS`) with backup and restore of every original sysctl value.
- Detects a rooted Kali NetHunter environment (Kali chroot, NetHunter module, WLAN and monitor interfaces) and applies an opt-in NetHunter profile (`ENABLE_NETHUNTER`) that keeps Wi-Fi power save off while it runs, restoring every original value when disabled.
- Optionally keeps cellular data attached while Wi-Fi is the default network by setting Android's own *Mobile data always active* developer setting. Off by default.
- Runs `dualnetd` as a boot service with duplicate-instance protection, a clean shutdown path and log rotation.
- Writes a machine-readable status file for the WebUI and other tools.
- Provides Start / Stop / Restart / Monitor toggle / log refresh / log clear controls that all perform real operations.

## What it does not do

- **It does not combine or bond bandwidth.** Android chooses one default network. Wi-Fi and mobile data can both be attached, but normal traffic still uses one of them. DUALNET reports that reality; it does not fake link aggregation.
- It does not add routing rules, policy routes or multipath routes.
- It does not change DNS, VPN, tethering or ConnectivityService configuration.
- It does not permanently modify system files. The only overlay entry is a reversible `system/bin/dualnetd` launcher, removed with the module.
- It does not install, start or stop NetHunter, enter or modify the Kali chroot, change USB gadget functions (HID, BadUSB, tethering), enable IP forwarding, or create monitor interfaces. The NetHunter profile only reads the environment and toggles Wi-Fi power save.
- It does not ship a Zygisk library. See [docs/ZYGISK-DECISION.md](docs/ZYGISK-DECISION.md) for the engineering rationale.

## How Android handles two networks

Android can keep Wi-Fi and cellular attached at the same time, but `ConnectivityService` still selects **one default network**. Apps that need a specific network must request or bind to it through `ConnectivityManager`. Two things can change the picture:

1. **Mobile data always active** (developer option): keeps the cellular data connection attached while Wi-Fi is the default. This costs battery and may use mobile data in the background. DUALNET exposes this as an opt-in (`ENABLE_ALWAYS_ACTIVE=1`), backs up the original value, and restores it on uninstall.
2. **Vendor network acceleration**: some OEMs offer a "use mobile data to boost Wi-Fi" toggle. It is vendor-specific and outside AOSP. DUALNET detects the resulting dual attach but does not enable vendor features.

## Features

| Area | Detail |
| --- | --- |
| Network engine | Wi-Fi and mobile interface discovery, IPv4/IPv6, default route, DNS servers, DNS resolution test, ICMP reachability, latency, switch tracking |
| Daemon | `dualnetd`, boot start, lock + pid file, 1-second responsive shutdown, config reload without restart, log rotation |
| WebUI | AMOLED black Liquid Glass dashboard, live status, daemon controls, monitoring switch, system information, log console |
| CLI | `control.sh` for every WebUI action, `status.sh show` for a one-shot human report |
| Storage | `/data/adb/dualnet/` only; config survives upgrades |
| NetHunter | Rooted chroot/module detection, Kali version, WLAN and monitor interfaces, external adapter, opt-in Wi-Fi power-save tweak with backup |
| Safety | No CPU/GPU/thermal/voltage changes, no route or DNS edits, all changes reversible |

## Requirements

- Android 12–17 (the installer warns outside this range).
- ARM64 device. The installer aborts on other architectures.
- Magisk, KernelSU or APatch with root.
- Zygisk is **not** required.
- For the NetHunter profile: a rooted Kali NetHunter install (chroot under `/data/local/nhsystem/kali-*` and/or the NetHunter Magisk module) and `iw` on the host for the power-save tweak. Rootless Termux NetHunter is not detected.
- For the WebUI: a host that serves the module `webroot/` directory (KernelSU, APatch or WebUI X). Magisk has no built-in WebUI host; use the CLI there.

## Installation

1. Download `DUALNET-v1.0.6.zip`.
2. Install it from your root manager:
   - **Magisk:** Modules → Install from storage.
   - **KernelSU:** Modules → Install from storage.
   - **APatch:** Modules → Install.
   - Recovery: flash the zip directly (the fallback installer installs to `/data/adb/modules/dualnet`).
3. Reboot. The daemon starts after `sys.boot_completed`.

Verify:

```sh
su -c 'sh /data/adb/modules/dualnet/scripts/control.sh status'
```

The WebUI (if your manager supports it) is served from the module's `webroot/` page.

## WebUI

The dashboard is a static HTML/CSS/JS page. It talks to the module only through the root bridge (`ksu.exec` or `ap.exec`).

- **Header:** logo, version, daemon state.
- **Overview:** Wi-Fi, Mobile Data, Internet.
- **Network Engine:** monitoring switch, TCP tweaks switch, active interface, default type, coexistence, last switch, VPN.
- **NetHunter:** profile switch, environment state, chroot path, Kali version, WLAN and monitor interfaces, Wi-Fi power-save state.
- **Network Information:** Wi-Fi IP, mobile IP, DNS servers/status, default route.
- **Daemon Control:** Start, Restart, Stop, Refresh.
- **System:** Android, kernel, architecture, root, Zygisk, manager, device.
- **Log Console:** last 200 lines, follow toggle, refresh, clear.

If the page is opened outside a root-bridge host, it says so and disables the controls. It never shows simulated values.

## Daemon and CLI

```sh
MOD=/data/adb/modules/dualnet/scripts

su -c "sh $MOD/control.sh start"
su -c "sh $MOD/control.sh stop"
su -c "sh $MOD/control.sh restart"
su -c "sh $MOD/control.sh status"
su -c "sh $MOD/control.sh sysinfo"
su -c "sh $MOD/control.sh monitor on"
su -c "sh $MOD/control.sh monitor off"
su -c "sh $MOD/control.sh nethunter on"
su -c "sh $MOD/control.sh nethunter off"
su -c "sh $MOD/control.sh nethunter status"
su -c "sh $MOD/control.sh logs 200"
su -c "sh $MOD/control.sh clearlog"

# One-shot human-readable report (does not need the daemon)
su -c "sh /data/adb/modules/dualnet/scripts/status.sh show"
```

Daemon states: `INITIALIZING`, `RUNNING`, `ERROR`, `STOPPED`.
Engine states: `MONITORING`, `PAUSED`, `INITIALIZING`, `STOPPED`.

`system/bin/dualnetd` is the daemon runtime on the system overlay. It resolves the module directory and runs the monitor loop in-process. `control.sh` prefers it once the overlay is mounted and falls back to `bin/dualnetd` before reboot.

## Configuration

Edit `/data/adb/dualnet/dualnet.conf`, then restart the daemon (or wait for the reload signal sent by the WebUI).

| Key | Default | Range | Meaning |
| --- | --- | --- | --- |
| `INTERVAL` | `15` | 3–300 | Seconds between samples |
| `KEEP_WIFI_ON` | `1` | 0/1 | Re-enable Wi-Fi if its toggle is off |
| `KEEP_MOBILE_DATA_ON` | `1` | 0/1 | Re-enable mobile data if its toggle is off |
| `ENABLE_ALWAYS_ACTIVE` | `0` | 0/1 | Set Android's mobile-data-always-on setting (opt-in, reversible) |
| `ENABLE_TCP_TWEAKS` | `0` | 0/1 | Apply the TCP/sysctl tweak set (bbr, fq, buffers, fastopen, backlogs, keepalive); reversible |
| `ENABLE_NETHUNTER` | `0` | 0/1 | NetHunter profile: detect the Kali chroot and keep Wi-Fi power save off; reversible |
| `MONITORING` | `1` | 0/1 | Sample networks or pause |
| `PING_TARGET` | `1.1.1.1` | IP/host | Reachability and latency target |
| `PING_TIMEOUT` | `2` | 1–10 | Seconds per ping |
| `MAX_LOG_BYTES` | `524288` | 64 KiB–10 MiB | Log rotation threshold |

Invalid values are ignored and the default is used. The file is parsed without `eval`.

## Status and logs

- Log: `/data/adb/dualnet/dualnet.log` (rotated at `MAX_LOG_BYTES`).
- Status: `/data/adb/dualnet/status.json`.

Example shape:

```json
{
  "schema": 1,
  "module": {"id": "dualnet", "version": "1.0.6"},
  "generated_at": "2026-01-01T12:00:00Z",
  "daemon": {"state": "RUNNING", "pid": "1234", "monitoring": true, "interval": 15},
  "wifi": {"state": "CONNECTED", "enabled": "true", "iface": "wlan0", "ipv4": "192.168.1.20", "ipv6": "2001:db8::20"},
  "mobile": {"state": "CONNECTED", "enabled": "true", "iface": "rmnet_data0", "ipv4": "100.64.0.2", "ipv6": ""},
  "network": {"active_iface": "wlan0", "active_type": "WIFI", "coexistence": "DUAL", "last_switch": "", "vpn": "false"},
  "dns": {"servers": "192.168.1.1", "status": "OK"},
  "internet": {"status": "ONLINE", "latency_ms": 23.4},
  "engine": {"state": "MONITORING", "last_error": ""},
  "nethunter": {"enabled": false, "applied": false, "present": true, "chroot": "/data/local/nhsystem/kali-arm64", "version": "Kali GNU/Linux Rolling", "module": true, "wlan": "wlan0,wlan1", "monitor": "wlan1mon", "secondary_wlan": true, "power_save": "on"},
  "capabilities": {"bandwidth_aggregation": false, "routing_changes": false, "system_partition_changes": false}
}
```

`latency_ms` is a JSON number or `null`. When monitoring is paused, network states are `UNKNOWN`, not misleading `DISCONNECTED` values.

## Safety and reversibility

- Only `/data/adb/dualnet/` is written. The module directory itself is standard.
- The only persistent Android setting DUALNET can change is `mobile_data_always_on`, only with `ENABLE_ALWAYS_ACTIVE=1`. The original value is stored in `/data/adb/dualnet/settings.backup` and restored by `uninstall.sh`.
- Radio toggles re-enabled by the daemon can be turned off again by the user; setting `KEEP_*_ON=0` stops the module from touching them.
- TCP tweaks are opt-in. Every original sysctl value is stored in `/data/adb/dualnet/sysctl.backup` and restored when the tweak is disabled or the module is uninstalled.
- NetHunter power-save changes are opt-in. Every original state is stored in `/data/adb/dualnet/nethunter.backup` and restored when the profile is disabled or the module is uninstalled.
- No CPU, GPU, thermal or voltage interfaces are used.
- Removing the module removes the daemon and its data, and restores the backed-up setting.

## Updates

Root managers that support Magisk-style update metadata (Magisk, KernelSU, APatch) can notify users about new versions. `module.prop` points at:

```
updateJson=https://raw.githubusercontent.com/Hafiezanarman/DUALNET-v1.0.0/main/update.json
```

`update.json` publishes `version`, `versionCode`, the release `zipUrl`, and the changelog URL. The `versionCode` must increase for the manager to offer an update. The `zipUrl` must be a public HTTPS asset, normally a GitHub Release asset.

This requires the repository to be public and the release zip to be uploaded. The full release checklist is in [docs/RELEASING.md](docs/RELEASING.md). If your default branch is not `main`, change both URLs.

## Testing

Sandbox test suite:

```sh
cd DUALNET
sh tests/run_tests.sh
```

Current result: **5 test files passed, 0 failed**. Device-only behavior (real flashing, boot service, radio toggles, WebUI runtime on Android) is reported as **NOT TESTED**, and Zygisk integration is **UNSUPPORTED by design**. The full matrix is in [docs/TESTING.md](docs/TESTING.md).

## Build

```sh
cd DUALNET
sh build.sh
```

Output:

- `dist/DUALNET-v1.0.6.zip`
- `dist/SHA256SUMS`

The build stages only runtime files (no tests or docs), sets Unix permissions, and creates the flashable module.

## Uninstall

- Remove DUALNET from your root manager's module list, **or** run the manager's uninstall action.
- Reboot.

`uninstall.sh` stops the daemon, restores the backed-up always-active setting, and deletes `/data/adb/dualnet`.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| WebUI controls disabled | Page not opened through a root-bridge host. Use KernelSU/APatch/WebUI X, or the CLI. |
| Daemon will not start | Check `dualnet.log` and `launcher.log` in `/data/adb/dualnet/`. Confirm root and that `/data/adb` is writable. |
| Both interfaces never show attached | Normal when Wi-Fi is the default and always-active is off. Enable `ENABLE_ALWAYS_ACTIVE=1` (battery/data cost) or the vendor acceleration toggle. |
| No mobile IPv4 | The carrier may be IPv6-only; Android's CLAT may hold the IPv4 address. Check `ip addr` directly. |
| Internet says OFFLINE but apps work | The network blocks ICMP. Change `PING_TARGET` or treat the result as a reachability hint. |
| DNS shows `UNKNOWN` | No active network, no `ping`, or the resolver could not be tested. |
| NetHunter not detected | Only rooted chroot/module installs are detected; rootless Termux NetHunter has no chroot. Power save stays `unknown` without `iw`. |
| After update, old status is shown | The daemon rewrites `status.json` every cycle; wait for `INTERVAL` seconds or restart it. |

## Project layout

```
DUALNET/
├── module.prop
├── customize.sh
├── service.sh
├── post-fs-data.sh
├── uninstall.sh
├── system/bin/dualnetd         # daemon runtime on the system overlay
├── bin/dualnetd                # daemon entry point
├── scripts/
│   ├── lib.sh                  # paths, config, logging, helpers
│   ├── network_detect.sh       # interface/network/DNS/probe engine
│   ├── status.sh               # status JSON + human report + sysinfo
│   ├── monitor.sh              # daemon loop
│   ├── nethunter.sh            # NetHunter detection + power-save tweak
│   └── control.sh              # start/stop/restart/monitor/logs
├── webroot/                    # Liquid Glass WebUI
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── assets/logo.svg
├── config/dualnet.conf
├── update.json
├── META-INF/com/google/android/{update-binary,updater-script}
├── tests/                      # sandbox test suite
├── docs/                       # this documentation set
├── build.sh
├── README.md
└── CHANGELOG.md
```

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/TESTING.md](docs/TESTING.md) · [docs/ZYGISK-DECISION.md](docs/ZYGISK-DECISION.md) · [docs/RELEASING.md](docs/RELEASING.md)
