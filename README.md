# Speechify for Linux

Speechify voice typing for Linux. Hold **Right Alt** and speak, and your words are typed into whatever field has the focus. **Right Alt+Space** starts hands-free dictation, and **Escape** cancels. History keeps your recent dictations so you can copy or paste one again, and read aloud reads the text you select in any app.

https://github.com/user-attachments/assets/5561ba9c-afac-41df-a0ec-26ad86c5365e

[Watch the 74-second demo](https://github.com/user-attachments/assets/5561ba9c-afac-41df-a0ec-26ad86c5365e) if the video doesn't play here.

Download it from the [latest release](https://github.com/SpeechifyInc/speechify-linux-releases/releases/latest). This repository holds the signed packages, the release notes and the source of the bundled libraries. The app's source code isn't public.

- [Install](#install)
- [Verify the download](#verify-the-download)
- [After installing](#after-installing)
- [Set up on your desktop](#set-up-on-your-desktop)
- [Reporting issues](#reporting-issues)

## Install

Each release has a file for each system below. Its release notes give the exact command for every file. In the commands, `<version>` is the release's version (for example `1.0.0`), `<release>` is the distribution release the package was built for, and `<arch>` its architecture. Run the command in the folder you downloaded the file to.

To have an AI assistant (Claude, ChatGPT and others) install and set it up, point it to [INSTALL-FOR-AGENTS.md](INSTALL-FOR-AGENTS.md): the same steps, written for it to run and check, with the points where it must ask you.

| System | File |
|---|---|
| Debian 12 and 13, Ubuntu 22.04 and 24.04 | `.deb` (`debian12`, `debian13`, `ubuntu22.04`, `ubuntu24.04`) |
| Fedora 45, AlmaLinux, Rocky Linux and RHEL 10 | `.rpm` (`fedora45`, `el10`) |
| openSUSE Leap 16 and Tumbleweed | `.rpm` (`opensuse-leap16`, `opensuse-tumbleweed`) |
| Arch Linux | `.pkg.tar.zst` |
| Any other distribution with glibc 2.35 or newer | the AppImage or the portable tarball |

Every package is for x86_64 (amd64). Debian 12, Fedora 45, the AppImage and the tarball also come for aarch64 (arm64).

### Debian and Ubuntu

```sh
sudo apt install ./speechify-stt-<version>-<release>-<arch>.deb
```

Remove it with `sudo apt purge speechify-stt`.

### Fedora, AlmaLinux, Rocky Linux and RHEL 10

Download `speechify-release-key.asc` from the same release too. The first command imports the signing key, and the second makes dnf check the package's signature, which it skips for a local file otherwise.

```sh
sudo rpm --import speechify-release-key.asc
sudo dnf install --setopt=localpkg_gpgcheck=1 ./speechify-stt-<version>-<release>-<arch>.rpm
```

Remove it with `sudo dnf remove speechify-stt`.

### openSUSE

Download `speechify-release-key.asc` from the same release too: zypper refuses the package until the key is imported.

```sh
sudo rpm --import speechify-release-key.asc
sudo zypper install ./speechify-stt-<version>-<release>-x86_64.rpm
```

Remove it with `sudo zypper remove speechify-stt`.

### Arch Linux

```sh
sudo pacman -U ./speechify-stt-<version>-arch-x86_64.pkg.tar.zst
```

Remove it with `sudo pacman -R speechify-stt`. The Arch package has no signature of its own; check it with `SHA256SUMS` ([Verify the download](#verify-the-download)).

### AppImage

```sh
chmod +x Speechify-<version>-<arch>.AppImage
./Speechify-<version>-<arch>.AppImage --integrate
```

`--integrate` adds Speechify to your app menu, starts it with your session and sets up sign-in links. It runs the AppImage from where it is, so keep the file there. Remove it with `./Speechify-<version>-<arch>.AppImage --unintegrate`, then delete the file.

### Portable tarball

```sh
tar xzf speechify-stt-<version>-<arch>.tar.gz
./speechify-stt-<version>-<arch>/install.sh
```

It installs into `~/.local`. Remove it with `~/.local/opt/speechify-stt/uninstall.sh`.

### Read-only systems

On SteamOS, Vanilla OS, Endless OS, Fedora Atomic (Silverblue, Kinoite, Bazzite, Bluefin, Aurora), openSUSE Aeon and other systems that can't add packages the usual way, use the AppImage or the portable tarball. NixOS runs them only with `programs.nix-ld` or `appimage-run`; there is no Nix package for the public release.

### Updating

Speechify checks once a day whether a new release is out, and then shows "Update available" on its Home page with a Download link. It only tells you: install the new release's file the same way as the first one. Your settings and history stay. Settings › Help › Check for updates turns the daily check off.

### Not supported

RHEL 9 and its rebuilds (AlmaLinux 9, Rocky Linux 9, Oracle Linux 9, CentOS Stream 9) can't run Speechify: the packages need Pango 1.50, and the portable builds glibc 2.35. There are no builds for 32-bit or armhf systems, or for musl distributions such as Alpine.

## Verify the download

Every release is signed with this key:

```
D5BD 4F67 4746 CABD 8A99  5990 5549 E070 EA67 19AA
```

Check the fingerprint of the key you downloaded before you trust it:

```sh
gpg --show-keys speechify-release-key.asc
```

Then check the checksum list's signature and your files against it:

```sh
gpg --import speechify-release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

Every file but the Arch package also has its own signature, `<file>.sig`, which `gpg --verify <file>.sig <file>` checks. The RPMs carry an embedded signature too: after `sudo rpm --import speechify-release-key.asc`, `rpm -K <file>.rpm` checks it.

## After installing

Run `speechifyctl doctor`. It checks what works on your computer (sound, the overlays, shortcuts, typing, the clipboard, the keyring, sign-in links) and prints the install commands for anything missing. Then sign in from the app menu (Speechify Voice Typing) or with `speechifyctl sign-in`.

## Set up on your desktop

On GNOME 48 and later and on KDE Plasma, the shortcuts work once you confirm them in the desktop's dialog. On older GNOME, COSMIC and Cinnamon on Wayland, Speechify's Settings has a button that adds them. On window managers such as sway, Hyprland and niri, use **Set it up for me** (or `speechifyctl setup`), which adds Speechify's keys to your config. `speechifyctl doctor` tells you what's still missing.

[DESKTOPS.md](DESKTOPS.md) has every desktop's details:
[GNOME](DESKTOPS.md#gnome), [KDE Plasma](DESKTOPS.md#kde), [COSMIC](DESKTOPS.md#cosmic), [Xfce](DESKTOPS.md#xfce), [Cinnamon](DESKTOPS.md#cinnamon), [MATE](DESKTOPS.md#mate), [Pantheon](DESKTOPS.md#pantheon), [i3](DESKTOPS.md#i3), [sway](DESKTOPS.md#sway), [Hyprland](DESKTOPS.md#hyprland), [labwc](DESKTOPS.md#labwc), [niri](DESKTOPS.md#niri), [river](DESKTOPS.md#river) and [other window managers](DESKTOPS.md#other); also [holding a single key (the input group)](DESKTOPS.md#hold-a-single-key-the-input-group), [the AppImage and tarball](DESKTOPS.md#appimage-and-tarball) and [Nix and home-manager](DESKTOPS.md#managed-configs-nix-home-manager).

## Reporting issues

Report problems with Speechify for Linux as [issues](https://github.com/SpeechifyInc/speechify-linux-releases/issues/new/choose) here. The app opens the form for you with your version and setup filled in: Settings › Help & About › Report an issue on GitHub, the tray's Report a Problem, or `speechifyctl diagnostics report` in a terminal.

- **Issues are public.** Don't paste what you dictated, your email address, your account ID or any token.
- **Diagnostics:** attach the zip from Report a problem › Save diagnostics (or `speechifyctl diagnostics save --for-issue`). It has your logs and setup but not your dictations. Check it before you attach it.
- **Billing, subscription and account problems** go to [support@speechify.com](mailto:support@speechify.com), not here.
