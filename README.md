<p align="center">
  <img src="https://raw.githubusercontent.com/EdwardOconnell/EdwardOconnell/main/assets/eds-logo.png" alt="ED logo" width="180">
</p>

# iPad 6 Jailbreak Home Lab

Turning an old iPad (6th generation, 2018, model A1893 / iPad7,5) into a small Unix home lab: remote access over SSH, package management with APT, software supply chain checks, SSH hardening, port auditing, and a home network security audit.

> **Disclaimer:** This was done on my own personal device for learning purposes. Jailbreaking weakens a device's security model, so this iPad is used as a lab device only and is not signed into banking or other sensitive accounts.

---

## Lab Setup

| Component | Details |
|---|---|
| Target device | iPad (6th generation), iPad7,5, Apple A10 Fusion (T8010), 2 GB RAM, 32 GB storage |
| OS | iPadOS 17.7.11 (21H461), Darwin 23.6.0 / XNU 10063 |
| Jailbreak | Dopamine (rootless, semi-untethered) |
| Package manager | APT / dpkg with Procursus bootstrap (`iphoneos-arm64`) |
| Admin machine | Mac mini (M4) running macOS 27.2.1 (26B131) with Xcode 27.2 (27B52) |
| Connection | SSH over local Wi-Fi |

## Skills Practiced

- Remote administration over SSH
- Host key verification (preventing man-in-the-middle attacks)
- Linux/Unix system recon (`uname`, `sysctl`, `df`, `htop`, crash logs)
- Debian-style package management (`apt`, `dpkg`, sources files)
- Software supply chain security (unsigned repos, SHA-256 verification)
- Safe system upgrades and post-upgrade validation
- SSH hardening (key-based auth, disabling passwords and root login)
- Port auditing with `nmap` and `lsof`
- Process monitoring and management (`htop`, `ps`, `kill`, `killall`)
- APT repository signature and checksum auditing
- Network discovery and packet analysis (`nmap`, `tcpdump`, MAC vendor lookup)
- Vulnerability remediation (scan → find → fix → verify)
- Device management from macOS with `xcrun devicectl`

---

## 1. Developer Mode and Device Discovery

Installed stable Xcode on the Mac (replacing a beta) from Terminal:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
sudo xcodebuild -runFirstLaunch
xcodebuild -version
```

Confirmed the Mac could see and manage the iPad:

```bash
xcrun devicectl list devices
xcrun devicectl device info details --device <UDID>
```

Output confirmed `Developer Mode Status: Enabled`, a wired paired connection, and the device's capabilities (app install, process list, screenshots, file transfer).

## 2. SSH Access and Host Key Verification

Installed OpenSSH and NewTerm 3 through Sileo. Before trusting the connection, I compared the host key fingerprint the Mac reported with the key on the iPad itself:

```bash
# On the iPad
ssh-keygen -lf /var/jb/etc/ssh/ssh_host_ed25519_key.pub
```

The fingerprints matched, confirming I was connecting to the real device and not something in the middle.

## 3. System Recon

```bash
uname -a        # Darwin 23.6.0, RELEASE_ARM64_T8010
sw_vers         # ProductName: iPhone OS, 17.7.11
sysctl hw.ncpu hw.memsize
df -h
htop
```

Findings:

- `hw.ncpu` reports **2** cores even though the A10 has 4. The A10 can only run one core pair (performance or efficiency) at a time.
- The root filesystem is a **sealed, read-only snapshot** (Signed System Volume). Rootless jailbreaks keep their files under `/private/preboot/.../procursus`, linked as `/var/jb`.
- `/usr/lib` is overlaid with a `.fakelib` mount. That's how the jailbreak loads tweaks without modifying the sealed system.
- The kernel build date (July 2025) is older than the OS release (May 2026), showing that later security updates patched userland but reused the kernel.
- `ps aux` showed 0.0 for all CPU/memory stats, **even with sudo**. On iOS, root alone isn't enough to inspect other processes. Binaries also need the right **entitlements**. `htop` from Procursus is signed with them and showed real data.

## 4. Package Management with APT

Sileo is a front end for APT, so everything can also be done from the terminal:

```bash
dpkg --print-architecture      # iphoneos-arm64 = rootless
apt search <name>
apt show <package>
sudo apt install htop libplist-utils coreutils
dpkg -L <package>              # list files a package installed
```

Used `apt show` to check a package's architecture before installing. Packages marked `iphoneos-arm` are built for rootful jailbreaks and won't work on rootless.

## 5. Software Supply Chain Security

### Unsigned repositories

`apt update` flagged two repos that couldn't be verified:

```
Error: The repository 'http://apt.thebigboss.org/repofiles/cydia stable Release' is not signed.
Error: The repository 'https://ellekit.space ./ InRelease' is not signed.
```

Removing them in Sileo didn't work, because they were defined in a default sources file created during setup:

```bash
grep -ril "bigboss\|ellekit" /var/jb/etc/apt/
# /var/jb/etc/apt/sources.list.d/default.sources
```

Backed up the file, then rewrote it with only the signed HTTPS repos:

```bash
cp /var/jb/etc/apt/sources.list.d/default.sources ~/default.sources.bak
sudo tee /var/jb/etc/apt/sources.list.d/default.sources > /dev/null << 'EOF'
Types: deb
URIs: https://repo.chariz.com/
Suites: ./
Components:

Types: deb
URIs: https://havoc.app/
Suites: ./
Components:
EOF
```

`apt update` then ran clean.

### Verifying an unauthenticated package

**Mistake:** Earlier, a tweak install pulled in ElleKit (the tweak injection library) from the unsigned repo, and I answered "y" to "Install these packages without verification?"

**Fix:** Verified the package by comparing its hash against an independent source (the official ElleKit builds repo on GitHub):

```bash
# On the iPad
apt download --allow-unauthenticated ellekit=1.2
sha256sum ellekit_1.2_iphoneos-arm64.deb

# On the Mac (copy downloaded from GitHub)
shasum -a 256 ~/Downloads/ellekit_1.2_iphoneos-arm64.deb
```

Both returned:

```
e21dc91bdc1be193dc915daecfff45256239b4fe583a36861e662ab1f43906dc
```

The matching hashes from two separate servers confirmed the installed package was the official build. **Lesson:** never accept "install without verification." If a package can't be authenticated, verify it another way first.

## 6. System Upgrade and Validation

Reviewed the upgrade list before installing:

```bash
apt list --upgradable
sudo apt upgrade
```

APT also **downgraded** `shell-cmds` (309 → 278-2) to satisfy dependencies. This didn't show in `--upgradable`. Validated that core commands still worked afterward:

```bash
which killall env nohup which
sudo -v && echo "sudo OK"
which sbreload uicache
sudo sbreload
```

## 7. Tweak Analysis

Inspected how a tweak (Speedster) loads into the system:

```bash
dpkg -L com.hoangdus.speedster
plistutil -i /var/jb/Library/MobileSubstrate/DynamicLibraries/Speedster.plist
```

The filter plist showed it loads into `com.apple.springboard` and `com.apple.UIKit` (every app). After a SpringBoard safe mode event, I checked crash logs for the cause:

```bash
ls -lt /var/mobile/Library/Logs/CrashReporter | head
```

No crash log appeared after the install, so the safe mode was traced to the SpringBoard restart during installation, not the tweak itself.

## 8. SSH Hardening

### Key-based authentication

```bash
# On the Mac
ssh-keygen -t ed25519 -C "eddie-macmini"
ssh-copy-id mobile@<ipad-ip>
```

Added a host alias in `~/.ssh/config`:

```
Host ipad
    HostName <ipad-ip>
    User mobile
    ServerAliveInterval 30
```

### Disabling password and root login

```bash
sudo cp /var/jb/etc/ssh/sshd_config /var/jb/etc/ssh/sshd_config.bak
sudo sed -i '1i PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin no' /var/jb/etc/ssh/sshd_config
sudo /var/jb/usr/sbin/sshd -t && echo "config OK"
```

The settings go at the top of the file because sshd uses the first value it finds for each option.

### Testing

```bash
ssh -o PubkeyAuthentication=no ipad
# mobile@<ipad-ip>: Permission denied (publickey).

ssh ipad
# Eddies-iPad:~ mobile%
```

Password logins are blocked, and only my key can log in.

## 9. Port Audit

Installed network tools from Procursus:

```bash
sudo apt install nmap tcpdump netcat curl lsof
```

`iperf3` isn't packaged in any of my repos, so I used `speedtest-cli` for internet speed instead (about 200–250 Mbps down / 70–90 Mbps up over the iPad's Wi-Fi 5 card).

### What's listening?

```bash
nmap -p- localhost                     # all 65,535 TCP ports
sudo lsof -nP -iTCP -sTCP:LISTEN       # which process owns each port
```

`nmap` shows which ports are open. `lsof` shows **who owns them** and **where they listen**: `*` means reachable from the network, `127.0.0.1` means local only.

| Port | Owner | Scope | What it is |
|---|---|---|---|
| 22, 2222 | launchd → sshd | Network | My SSH server (Procursus OpenSSH listens on both) |
| 62078 | lockdownd | Network | Apple pairing/sync, paired devices only |
| 49454 | remotepairingd | Network | Xcode wireless pairing (Developer Mode) |
| 50280, 50292 | rapportd | Network | Apple Continuity (Handoff, AirDrop discovery) |
| 54610 | siriactionsd | Network | Siri / Shortcuts |
| 1080, 1083 | PurpleReverseProxy | Local only | Apple developer networking proxy |
| 8021 | launchd | Local only | On-demand loopback socket |

Findings:

- No unknown programs were listening. Everything belonged to my SSH server or a known Apple service.
- Ports 22 and 2222 are owned by **launchd**, not sshd. sshd is **socket-activated**: launchd holds the port and starts sshd only when a connection arrives.
- The default `nmap` scan only checks the 1,000 most common ports and missed several high ports. `-p-` found them all.

### Verifying the second SSH port

Hardening port 22 isn't enough if another port runs the same service. Tested 2222:

```bash
ssh -p 2222 -o PubkeyAuthentication=no ipad
# Permission denied (publickey).
```

Both SSH ports are key-only.

## 10. Process Management

```bash
sudo htop                              # M = sort by memory, P = sort by CPU, F4 = filter
ps -axo pid=,comm= | grep /var/containers/Bundle/Application   # App Store apps
kill <PID>                             # SIGTERM (polite)
killall YouTube
sudo sbreload                          # respring SpringBoard
```

Findings:

- With YouTube playing, the load average was above 2 on a 2-core CPU. Most of the CPU went to **backboardd** (display rendering) and the media services, not the app itself. Stopping playback cut CPU use about in half.
- Closing **every** app did **not** lower memory use (998 MB → 1011 MB). iPadOS compresses suspended apps and immediately reuses freed RAM for caches. Closing apps only helps when an app is actively doing work.
- Widgets (`.appex`) relaunched within a minute, showing that launchd and SpringBoard restart whatever the system needs.
- A respring kept my SSH session connected, since sshd runs independently of SpringBoard. It briefly pushed the load average to about 72 as dozens of services relaunched at once and waited on storage, then it settled back down.

## 11. Repository Signing Audit

I tested several popular repos from well-known developers before adding them:

```bash
# Is there a signature file?
curl -s -o /dev/null -w "%{http_code}\n" https://<repo>/InRelease
curl -s -o /dev/null -w "%{http_code}\n" https://<repo>/Release.gpg

# Is it a real signature, or a server that returns 200 for anything?
curl -s https://<repo>/Release.gpg | head -2

# Does the signed Release file actually cover the package list?
curl -s https://<repo>/Release | grep -E "^(MD5Sum|SHA1|SHA256|SHA512):"
```

| Repo | Signed | Package checksums | Result |
|---|---|---|---|
| Procursus | Yes | SHA256+ | Kept |
| Havoc | Yes | SHA256 | Kept |
| Chariz | Yes | SHA512 | Kept |
| Twickd | Broken `InRelease` (apt: `NOSPLIT`) | None | Removed |
| opa334, PoomSmart, Frida | No | n/a | Removed |
| BigBoss | Didn't connect over HTTPS | n/a | Skipped |

Findings:

- apt refused every unsigned repo. Sileo would have added them without warning, because it's less strict than apt.
- Twickd has a real `Release.gpg`, but its `Release` file contains **no package checksums**. The signature only proves who wrote a few lines of labels. It doesn't protect the packages themselves.
- A signature is only as useful as what it covers. Chariz and Havoc sign Release files that list SHA-256/SHA-512 hashes of their package indexes, so tampering would be detected.

New repos go in their own file (`sources.list.d/<name>.sources`) so they're easy to remove without touching the main list.

## 12. Home Network Audit

### Device discovery

```bash
sudo nmap -sn --system-dns <subnet>/24
curl -s https://api.macvendors.com/<OUI>
```

Found 5 devices: router, printer, Mac mini, the iPad, and one "Unknown". A MAC vendor lookup identified the unknown device as **Amazon**. The Mac and iPad both showed "Unknown" vendors because Apple uses **private (randomized) Wi-Fi addresses**. The second hex digit of the first byte (2, 6, A, or E) marks a locally administered address.

### Packet capture

```bash
sudo tcpdump -n -i en0 -c 20 not port 22
```

- `not port 22` keeps my own SSH session from filling the capture.
- `-n` stops tcpdump from doing reverse DNS lookups, which otherwise show up as extra traffic in the capture.
- The capture showed mDNS (`_googlecast`) and SSDP (`239.255.255.250:1900`) discovery, the Amazon device answering, then a full TCP session with it: 3-way handshake, request, response, and close in about 25 ms. A follow-up connection to port 8009 (Google Cast) suggested an app on the iPad was checking for cast targets.
- This tcpdump build on iOS prints IPv4 addresses **byte-reversed** (for example, `10.1.168.192` instead of `192.168.1.10`). The traffic is correct, but the display isn't.

### Router scan and remediation

```bash
sudo nmap -sV --system-dns <router-ip>
```

| Port | Service | Action |
|---|---|---|
| 53 | DNS | Normal |
| 80 | Admin page over plain HTTP | Switch to HTTPS |
| **1723** | **PPTP VPN server** | **Disabled** |
| 49152 | UPnP | Reviewed |

PPTP is an obsolete VPN protocol with broken encryption. I turned off the PPTP server, deleted a leftover VPN account named `admin`, confirmed remote (WAN) admin access was off, and re-scanned:

```bash
sudo nmap -sV -p 1723 --system-dns <router-ip>
# 1723/tcp closed pptp
```

The router's firmware was already the latest available, but the model is near the end of the manufacturer's support window, so it's planned for replacement.

Note: `nmap` 7.92 (the version in Procursus) misidentified the router's UPnP service as a different brand. Always confirm a fingerprint with a second source, like the MAC vendor.

## 13. Mac-Side Management with devicectl

Xcode's `devicectl` manages the iPad from the Mac over USB through Apple's CoreDevice framework. It doesn't need any jailbreak tools.

```bash
xcrun devicectl list devices
IPAD=<UDID>
xcrun devicectl device info details   --device $IPAD
xcrun devicectl device info processes --device $IPAD
xcrun devicectl device info apps      --device $IPAD --include-all-apps
```

`info apps` only lists developer (sideloaded) apps by default, which on this iPad was just Dopamine. `--include-all-apps` shows everything.

Findings:

- **Leftover SSH sessions.** The process list showed four `sshd` + `zsh` pairs and an `htop` still running from earlier. Closed Terminal tabs had left sessions open on the iPad. Planned fix: add `ClientAliveInterval 300` and `ClientAliveCountMax 2` to `sshd_config` so dead sessions close on their own.
- **Matching process names to apps.** Some executable names don't match the app's name. Cross-referencing the process list with bundle IDs from `info apps` identified them:

| Process | App |
|---|---|
| `MDRPlugin` | Sony Sound Connect (`jp.co.sony.songpal.mdr`) |
| `maps` | Google Maps |
| `Job Search` | Indeed Jobs |

- **Apps relaunch on their own.** After a respring, YouTube and several other apps were running again without being opened, from Background App Refresh. This matched the cast-discovery traffic seen in `tcpdump`.
- **Device identifiers stay private.** `info details` shows the serial number, UDID, and ECID, which are unique to this device. They're replaced with placeholders throughout this write-up.

Avoid `devicectl device reboot` on this setup: rebooting turns off the semi-untethered jailbreak until it's re-run from the Dopamine app.

---

## Lessons Learned

1. **Root isn't everything on iOS.** Code signing, entitlements, and the sealed system volume still limit what root can do.
2. **Verify before you trust.** Check host key fingerprints, check package signatures, and when a signature is missing, compare hashes from an independent source.
3. **Read the full output.** The ElleKit install and the `shell-cmds` downgrade were both easy to miss.
4. **Always keep a backup and a way back in.** I backed up config files before editing and kept NewTerm on the device as an out-of-band console.
5. **These skills transfer directly** to managing Linux servers: SSH, APT, sources files, hashes, and hardening work the same way.
6. **Check every door, not just the front one.** SSH listened on two ports, and both needed testing.
7. **Signed isn't the same as protected.** A signature only covers what's in the signed file. Check that it includes package checksums.
8. **Close the loop.** Scan, find, fix, then scan again to prove the fix worked.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/EdwardOconnell/EdwardOconnell/main/assets/footer-logo.png" alt="ED footer logo" width="120">
</p>
