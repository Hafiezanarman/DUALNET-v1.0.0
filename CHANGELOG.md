# Changelog

All notable changes to DUALNET are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.6] - 2026-12-18

### Added

- Opt-in NetHunter profile (`ENABLE_NETHUNTER`): detects a rooted Kali NetHunter chroot (`/data/local/nhsystem/kali-*`), the NetHunter module, WLAN interfaces, monitor interfaces and a secondary (external) WLAN adapter. While enabled it turns Wi-Fi power save off; the original state of every interface is backed up and restored when disabled or uninstalled.
- `nethunter` object in `status.json`, a NetHunter WebUI card with a profile switch, and `control.sh nethunter on|off|status`.
- `scripts/nethunter.sh` with the detection and power-save engine.

### Changed

- Version bumped to **1.0.6** (`versionCode` 10006).

### Notes

- The NetHunter profile does not install or start NetHunter, enter or edit the Kali chroot, change USB gadget functions, enable IP forwarding, or create monitor interfaces. Rootless Termux NetHunter is not detected.

## [1.0.5] - 2026-12-18

### Added

- Opt-in TCP/sysctl tweaks (`ENABLE_TCP_TWEAKS`): `bbr` when the kernel offers it, `fq`/`fq_codel`, socket buffers, `tcp_fastopen`, slow-start-after-idle, MTU probing, TIME_WAIT reuse, listen/SYN backlogs, FIN timeout, keepalive timing, `notsent_lowat`, SYN retries, RFC1337 protection, SYN cookies and network backlog. Original values are backed up and restored on disable or uninstall.
- `control.sh tweaks on|off|status` CLI.
- TCP tweaks toggle in the WebUI and a `tweaks` object in `status.json`.

### Changed

- Version bumped to **1.0.5** (`versionCode` 10005).

## [1.0.3] - 2026-12-18

### Changed

- `system/bin/dualnetd` is now the daemon runtime entry when the system overlay is mounted; `control.sh` falls back to `bin/dualnetd` before reboot.
- Version bumped to **1.0.3** (`versionCode` 10003).

## [1.0.2] - 2026-12-18

### Added

- Animated RGB `v1.0.2` badge over the WebUI banner.

### Fixed

- WebUI now negotiates sync, callback, object and Promise root-bridge APIs instead of assuming one shape, and shows a visible banner when status cannot be read.
- WebUI status/logs are flattened to a single line before crossing the bridge: KsuWebUI's `exec(cmd)` returns only the last line of stdout, so status arrived as a lone `}`. Logs are base64-encoded and decoded in the page.

### Changed

- Updated WebUI banner artwork.
- Version bumped to **1.0.2** (`versionCode` 10002).

## [1.0.1] - 2026-12-18

### Fixed

- WebUI timestamps, `last_switch` and the kernel string were corrupted on device: toybox `tr` treats `-` inside `\NNN-\NNN` ranges as a set member. JSON escaping now keeps printable ASCII without control-character ranges.
- DNS servers could show `1000`: the parser now anchors on the real `DnsAddresses: [...]` field instead of the last bracket on the line (`AdminUids: [1000]` / `ValidatedPrivateDnsAddresses`).
- Default route could show an unrelated main-table route: `ip route show default` is unreliable on some Android `ip` builds, so the default prefix is filtered explicitly and the active table is used first.
- Lock and pid handling: a live but unrelated pid (pid reuse) can no longer wedge startup; cleanup only removes files owned by that daemon instance.
- Runtime files were created world-writable (`0666`); scripts now set `umask 022`.
- External `ip`, `settings`, `svc` and `dumpsys` calls are time-bounded to keep the daemon responsive.

### Changed

- Module author is now **CJ7**.
- Version bumped to **1.0.1** (`versionCode` 10001).
- `build.sh` derives the zip name from `module.prop`.

## [1.0.0] - 2026-12-18

### Added

- Magisk / KernelSU / APatch module `dualnet` with ARM64 installer and Android 12–17 target checks.
- `dualnetd` background daemon with boot start, duplicate-instance lock, pid file, clean TERM shutdown, error recovery and bounded log rotation.
- Network engine: Wi-Fi and mobile interface discovery, IPv4/IPv6 addresses, radio toggle state, default route, network switch tracking, DNS servers, DNS resolution test, ICMP reachability and latency.
- Honest coexistence states (`DUAL`, `WIFI`, `MOBILE`, `NONE`) without bandwidth-bonding claims.
- Opt-in radio keep-alive (`KEEP_WIFI_ON`, `KEEP_MOBILE_DATA_ON`) and opt-in Android *Mobile data always active* handling with backup and uninstall restore.
- Machine-readable `/data/adb/dualnet/status.json` with atomic writes, JSON escaping and numeric latency validation.
- CLI control: start, stop, restart, status, sysinfo, monitor on/off, logs, clear log; one-shot human report via `status.sh show`.
- Liquid Glass WebUI for KernelSU / APatch / WebUI X: AMOLED dashboard, live status, daemon controls, monitoring switch, system information and log console.
- Reversible `system/bin/dualnetd` PATH launcher through the module's system overlay.
- `update.json` plus the `updateJson` field in `module.prop` for root-manager update notifications.
- Sandbox test suite covering detection, daemon lifecycle, zip/installer dry run and web UI static checks.

### Security

- No `eval`; configuration is parsed with validated key/value matching.
- Fixed WebUI command strings; no user input is interpolated into shell commands.
- No `innerHTML` in the WebUI.
- No routing, DNS, VPN or tethering changes.
- The single persistent Android setting change is opt-in, backed up and restored on uninstall.

### Notes

- Zygisk injection is intentionally not shipped. DUALNET operates at the root-daemon level, and a Zygisk library without a per-process purpose would be fake. See `docs/ZYGISK-DECISION.md`.
- Bandwidth aggregation is not implemented. Android keeps one default network; DUALNET reports coexistence and does not bond links.
- Device-level behavior (flashing, boot service, radio toggles, WebUI runtime) was not tested in the build sandbox. See `docs/TESTING.md`.
