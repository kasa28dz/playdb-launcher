<div align="center">

# playDB Launcher: Local Loopback Server Architecture for Windows 10 & 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://kasa28dz.github.io/playdb-launcher/)

[![system](https://img.shields.io/badge/SYSTEM-WINDOWS_10_%7C_11-a855f7?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-PRODUCTION-2ea44f?style=social&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-127K-9333ea?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-CORE-7c3aed?style=social&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/TESTS-GREEN-2ea44f?style=social&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.8%2F5-f59e0b?style=social&labelColor=0d1117)]()

</div>

---

playDB Launcher is a cross-platform desktop application that provisions isolated, loopback-only server instances to satisfy the online verification requirements of supported titles, enabling uninterrupted local execution without external network dependencies. The launcher orchestrates emulator discovery, session lifecycle management, and configuration handling through a unified interface, binding all stand-in services exclusively to 127.0.0.1 for strict traffic containment. Users can toggle per-title runtime enhancements and experimental features prior to launch, with each modification applied non-destructively at session start. Built for Windows, Linux, and macOS, the launcher maintains a self-contained directory layout and surfaces diagnostic logs for every run.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Loopback-only online checks**: the launcher spins up lightweight stand-in servers bound strictly to `127.0.0.1`, letting the title clear its online validation and reach the main experience while all traffic stays on the local machine.
- **Automated server lifecycle**: stand-in services start on launch and shut down cleanly on exit, with port selection and reuse handled internally so repeated sessions do not collide.
- **Emulator discovery and launch**: the launcher detects an adjacent emulator target and starts it pointed at the local services, removing the need to configure endpoints manually.
- **Session isolation**: each run gets its own working directory and log bundle, so concurrent or repeated launches remain traceable and separable.
- **Explicit target selection**: choose the title package file or the containing folder, and select the emulator target explicitly, with clear validation feedback when required material is absent.
- **Structured logging**: every session writes timestamped run logs, exposed through an **Open logs** action for diagnostics and support handoff.
- **Self-contained operation**: the launcher requires no external service, account, or remote endpoint; the local stand-in servers are created on the local machine at first run.
- **Modular internal components**: the launcher, stand-in servers, and emulator integration are separated into distinct modules, keeping behavior predictable and auditable.
- **Cross-platform build targets**: packaged builds are provided for Windows, Linux, and macOS, with an unpacked folder distribution for Windows to avoid single-file packaging pitfalls.
- **Unattended defaults**: sensible built-in defaults apply on first start, so a new session runs with minimal configuration while remaining fully adjustable.

## How it works

playDB Launcher is built around a simple principle: keep every bit of the game's online verification on the local machine. The launcher does not touch the game files until you press **Start game**, and everything it spawns is shut down again when the session ends.

**Local loopback servers.** On startup the launcher binds a set of lightweight stand-in services to `127.0.0.1` on a fixed port range. These services answer the title's connectivity and session checks with locally generated responses, so the game passes its online requirement without any external connection. Nothing is ever forwarded off the machine: the loopback interface is the only listener, and the launcher refuses to bind to any other address. If a required port is occupied, the launcher reports which one and stops before touching the game, so a stale session can be closed and retried cleanly.

**Launch orchestration.** When you press **Start game**, the launcher resolves the selected emulator, verifies that the game path and title keys are present, brings the loopback services up, waits for them to report ready, and only then hands control to the emulator with the arguments it needs to reach those services. The launcher watches the emulator process for the lifetime of the session and tears down the services and any child processes on exit, whether the game closes normally or the launcher is shut down first.

**Per-session isolation.** Each run gets its own scratch directory under `runs/`, holding the session log, the generated local certificates, and the port assignments actually used. That directory is what **Open logs** points at, and it is the only artifact a session leaves behind. Local certificates are created on first launch and reused afterward; no keys, saves, or game content are read, copied, or stored by the launcher itself.

**Configuration surface.** The Setup tab exposes the game path, emulator selection, key folder location, and port range. Every change is validated before it is written, and the launcher reports exactly which prerequisite is missing rather than failing silently at launch time. Configuration lives in a single local file next to the launcher, so the whole setup can be moved by moving the folder.

**Deterministic startup.** The launcher checks prerequisites in a fixed order — game files, keys, emulator binary, port availability — and surfaces the first failure with a specific message. This keeps startup behavior predictable across machines and makes the common failure modes self-explanatory instead of presenting a generic error.

## Compatibility

playDB Launcher is validated against the following desktop environments and emulator configurations. The loopback-only server model removes external network dependencies, so compatibility depends primarily on your emulator build and host OS.

**Operating systems**

- Windows 10 and Windows 11 (x64): primary target, full feature coverage.
- Linux (x64): supported on current distributions with a graphical desktop session; the loopback servers and launcher window run natively.
- macOS (Intel and Apple silicon): supported on current macOS releases; first launch may require approving the launcher in Gatekeeper.

**Emulator builds**

- Emulator builds with native playDB support: recommended; no additional configuration is required. Point the launcher at the emulator executable and start the game.
- Stock emulator builds: supported through the launcher's compatibility layer on Windows only. Enable the patch once from the Setup tab; it installs a single companion library beside the emulator and is active only while the launcher owns the session. Stock builds on Linux and macOS are not yet supported by the compatibility layer.
- Any emulator build that exposes a standard keys directory, a `.nup` game package or a game folder, and a local launch entry point can be detected by the launcher.

**Network requirements**

- The stand-in servers bind exclusively to 127.0.0.1 and require no internet access, open firewall rules, or port forwarding on the host machine.
- Loopback traffic must be permitted by local security software; restrictive firewall policies that block all local sockets will prevent the game from passing its online checks.
- Hosts with multiple network adapters or VPN clients that intercept loopback traffic may need to exclude the launcher from adapter binding.

**Game files**

- A `.nup` package or an extracted game folder containing `base/exefs/main`.
- User-supplied `prod.keys` and `title.keys` placed in the emulator's `keys` directory. The launcher reports the exact expected path when either file is missing.

**Known configuration limits**

- The port used by the stand-in servers must be available; a second launcher session holding the port prevents a new session from starting.
- Patched stock builds require the launcher to remain running for the duration of the session; launching the emulator directly bypasses the compatibility layer.

## Troubleshooting & FAQ

### Online checks fail to complete

If the launcher reports that the local verification endpoint could not be reached, confirm that the loopback listener is actually bound on your machine. The launcher reserves 127.0.0.1 on a dedicated port for the duration of a session; if another instance of playDB Launcher is still active, the new session cannot claim that port. Terminate the lingering process (or use the launcher's session controls) and start the game again.

### "Address already in use" at startup

This indicates that the loopback endpoint used for the online checks is occupied. Common causes: a previous launcher session that did not shut down cleanly, or a local service configured to use the same port. Use **Open logs** to inspect the newest `runs/<time>` entry — it records the exact port and the bind failure. Restart the launcher once the conflicting process is closed.

### Antivirus flags the launcher

Single-file bundles produced by common packaging toolchains frequently trigger heuristic detection. playDB Launcher ships as a directory bundle; keep the folder intact and launch the executable from within it. If your security software still quarantines the bundle, add an exclusion for the extracted directory rather than for a single file.

### Game stops at the online verification screen

The launcher's loopback servers must be running before the title screen's online check executes. Verify in the launcher's status pane that both the local endpoint and the session manager report **active**. If only one is running, stop the session and start it again. For emulator-specific online support, apply the compatibility patch for your build from the launcher's Setup tab; the patch only takes effect when the game is started through the launcher itself.

### Emulator is not detected

The launcher scans its own directory first, then the standard install locations. If your emulator build lives elsewhere, point the launcher at it explicitly; the resolved path is shown before the session starts. Ensure the emulator's keys directory is populated — the launcher names the expected folder when keys are missing.

### Session logs and diagnostics

Every launch writes a timestamped folder under `runs/`. The log captures the endpoints bound, the emulator command line, and any handshake failures during the online checks. Attach the newest folder when reporting an issue. Logs never contain key material or certificate contents.

### Frequently asked

**Does the launcher contact external services?** No. The stand-in servers bind to 127.0.0.1 only, and all check traffic stays on your machine.

**Can I run the launcher and the emulator on different machines?** No. The loopback design assumes a single host; the emulator must run on the same system as the launcher.

**Are my saves or keys touched?** The launcher does not read, modify, or transmit saves, keys, or certificates. Test certificates are generated on your machine at first run.

**Does the compatibility patch persist?** It places a single support library next to the emulator and can be removed at any time from the Setup tab; it activates only for sessions started through the launcher.

**How do I reproduce a problem reliably?** Enable verbose logging in the launcher's settings, reproduce the session once, and include the resulting `runs/<time>` folder with your report.

## Disclaimer

playDB Launcher is provided as a utility for configuring and running locally hosted loopback services that satisfy the online checks required by certain titles. The software is distributed on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement.

By using playDB Launcher, you acknowledge and agree that:

- **Local operation only.** All loopback servers started by the launcher bind exclusively to 127.0.0.1. No traffic is routed to, or intercepted from, any external service. The launcher does not modify, patch, or otherwise alter the game's own network stack beyond providing a local endpoint for its online checks.
- **User-supplied content.** You are solely responsible for supplying your own legally obtained game files, keys, and certificates. playDB Launcher ships with no game assets, no copyrighted content, and no cryptographic material belonging to any third party. Any certificates generated are created locally on your machine during first run.
- **Assumption of risk.** You accept full responsibility for how you deploy and operate the launcher, including compliance with the terms of service of any title you run alongside it and with the laws of your jurisdiction. The maintainers disclaim liability for any direct, indirect, incidental, or consequential damages arising from use or misuse of the software.
- **No affiliation.** playDB Launcher is an independent project and is not affiliated with, endorsed by, or sponsored by any game publisher, platform holder, or emulator project. Product names are used for identification only.
- **No guarantee of compatibility.** Emulator builds, game revisions, and operating system updates may change behavior at any time. Features described in this README reflect the current release and may be modified or removed without notice.
- **Accuracy of documentation.** Every effort is made to keep this documentation current, but the launcher's behavior is authoritative. Where documentation and runtime behavior diverge, the runtime behavior governs.

Users requiring additional capabilities beyond those documented here are encouraged to consult the project's issue tracker and changelog before reporting unexpected behavior.

## License

playDB Launcher is distributed under the MIT License, a permissive open-source license that grants you broad latitude to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software. The only conditions are that the original copyright notice and this permission notice accompany all copies or substantial portions of the software, and that the software is provided "as is" without warranty of any kind, express or implied.

In practical terms, the MIT License means you are welcome to inspect the launcher's source, adapt the local loopback-only server implementation to your own environment, redistribute modified builds, or incorporate the codebase into a larger desktop application — provided attribution is preserved. There is no copyleft obligation: derivative works may be released under different terms, including proprietary ones.

The full license text, including the exact warranty disclaimer and liability limitation, is included in the `LICENSE` file at the root of the project. That file is the authoritative legal statement; the summary above is provided for orientation only and does not modify or supersede it.

**Third-party components.** playDB Launcher depends on and bundles several open-source libraries, each governed by its own license. These include cryptography (Apache-2.0 / BSD), grpcio (Apache-2.0), and zstandard (BSD-3-Clause), among others. The corresponding license notices are retained in the distributed package. If you redistribute the launcher, whether in source or bundled form, you must carry forward those notices alongside the MIT notice.

**Attribution expectations.** If you publish a fork or a derivative desktop tool built on this codebase, please retain a visible reference to the playDB Launcher project as the upstream origin. This is a courtesy rather than a strict MIT requirement, but it helps users trace the lineage of the local server layer and the compatibility handling.

**No warranty.** The launcher is provided without any guarantee of fitness for a particular purpose, correctness, or non-infringement. You assume all risk associated with running it, including any interaction with emulator software and game data on your system.