<p align="center">
  <img src="https://raw.githubusercontent.com/EdwardOconnell/EdwardOconnell/main/assets/eds-logo.png" alt="ED logo" width="180">
</p>

# iPad 6 Jailbreak Home Lab

Turning an old iPad (6th generation, 2018) into a small Unix home lab: remote access over SSH, package management with APT, software supply chain checks, SSH hardening, port auditing, and a home network security audit.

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

---

## Lessons Learned

1. **Root isn't everything on iOS.** Code signing, entitlements, and the sealed system volume still limit what root can do.
2. **Verify before you trust.** Check host key fingerprints, check package signatures, and when a signature is missing, compare hashes from an independent source.
3. **Read the full output.** The ElleKit install and the `shell-cmds` downgrade were both easy to miss.
4. **Always keep a backup and a way back in.** I backed up config files before editing and kept NewTerm on the device as an out-of-band console.
5. **These skills transfer directly** to managing Linux servers: SSH, APT, sources files, hashes, and hardening work the same way.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/EdwardOconnell/EdwardOconnell/main/assets/footer-logo.png" alt="ED footer logo" width="120">
</p>
