# NEOS — Downloads & Feedback

**NEOS is closed source, and this repository is not the application.** It is the public
hub for its downloads, release notes and issue tracker.

If you got here through a release's **“Source code (zip / tar.gz)”** link: those two
archives are attached automatically by GitHub to every release, they are archives of
*this* repository, and they contain nothing but its text files. There is no way to remove
them from a release, so this note is the next best thing. The application source lives in
a private repository.

## What NEOS is
A native macOS workbench for network engineers and administrators, in English and German:

- **Connect** — SSH, local shells, serial, VNC, SFTP and SCP, SSH tunnels, workspaces that
  open a whole site at once, TFTP and FTP servers for firmware and backups
- **Document** — network diagrams that route their own cables, from the live topology, a
  managed firewall or a pasted `show cdp neighbors` / `show lldp neighbors`; export to
  draw.io, PDF and PNG
- **Diagnose** — ping, DNS, traceroute, port scan, SNMP, iperf3, packet capture and an
  analyzer that names the problems it finds, topology map, menu-bar monitoring
- **Wi-Fi** — survey, live signal, roaming test, coverage on your own floor plan
- **Manage** — UniFi, MikroTik and Fortinet devices, runbooks across many devices, config
  comparison, firmware checked against current vulnerabilities
- **Only what you use** — every tool and background service can be switched off, one by one
  or by profile

More, with screenshots: [fvonbredow.com/neos](https://fvonbredow.com/neos)

## Download
Get the latest `.dmg` from the [**Releases**](../../releases/latest) page.
Requires a Mac with **Apple silicon** and **macOS 15 (Sequoia)** or later. Builds are
signed and notarized, so they open without a Gatekeeper warning. NEOS runs for 14 days
without a licence key and without an account.

## Report a bug / request a feature
Open an [**issue**](../../issues/new). In the app, *Help → Feedback / Report a Problem…*
(in German: *Feedback / Fehler melden …*) files here with your version pre-filled.

Found a security problem? Please do not describe it in a public issue. Write to
[neos@fvonbredow.com](mailto:neos@fvonbredow.com).

## Updates
When it starts, NEOS looks here for a new release. If there is one, it downloads it in
the background and checks it before offering it: the signature must be intact and the
NEOS developer's, and the app inside must be the version the release announces.
Installing then takes one click — NEOS never restarts behind your back — and the new
version is checked once more right before it takes the old one's place. If anything is
wrong, the installed version stays. The check can be switched off under *Settings →
Features*, the download under *NEOS → Check for Updates…*.

`revocations.json` is the signed list of licence keys that were moved to another Mac. It
holds checksums only.
