# Install Speechify for Linux: steps for an AI assistant

This page is for an AI assistant (Claude, ChatGPT, Gemini and others) that has a shell on the user's Linux computer and has been asked to install Speechify voice typing. People can follow it too; [README.md](README.md) is the same information written for people.

Run the steps in order. Each step has the commands, what their output should look like, and what to do when it doesn't. Where a step says **STOP**, stop and ask the user before you go on.

## Rules

- **Ask before every `sudo`.** Show the user the exact command and why it needs root. If your shell can't run `sudo` without a password (`sudo -n true` fails), ask the user to run the command in their own terminal and tell you when it's done. Never ask for, type or store their password.
- **Verify before you install.** No downloaded file is run or installed until Step 4 has passed. If any check fails, stop and tell the user. Don't work around it.
- **Never sign in for the user.** Sign-in happens in their browser, with their account. Never type or ask for their Speechify password.
- **Desktop dialogs are the user's.** When the desktop shows a dialog (shortcuts, "Allow remote control?", "Share"), ask the user to click it. Don't click it for them.
- **Don't add the user to the `input` group** unless they agree to it after reading what it means (Step 8).
- Run the commands as the user, in their graphical session if you can (a terminal on their desktop). Over SSH or in a container, `$XDG_CURRENT_DESKTOP` and `$XDG_SESSION_TYPE` are empty, and Step 1 can't tell the desktop; ask the user which desktop they use.

## Step 1. Detect the system

```sh
. /etc/os-release
echo "ID=$ID ID_LIKE=${ID_LIKE:-} VERSION_ID=${VERSION_ID:-} VARIANT_ID=${VARIANT_ID:-}"
echo "arch=$(uname -m) desktop=${XDG_CURRENT_DESKTOP:-} session=${XDG_SESSION_TYPE:-} wayland=${WAYLAND_DISPLAY:-} x11=${DISPLAY:-}"
ldd --version 2>&1 | head -n 1
if [ -e /run/ostree-booted ]; then echo "ostree system"; fi
if command -v transactional-update >/dev/null; then echo "transactional system"; fi
```

Example output on Debian 12 with GNOME:

```
ID=debian ID_LIKE= VERSION_ID=12 VARIANT_ID=
arch=x86_64 desktop=GNOME session=wayland wayland=wayland-0 x11=:0
ldd (Debian GLIBC 2.36-9+deb12u14) 2.36
```

A window manager started from a text console (sway, Hyprland) can show `session=tty`; if `wayland=` has a value, it's a Wayland session.

Pick the file from the first row that matches. `<version>` is filled in at Step 2.

| `ID` | `VERSION_ID` | `uname -m` | File | Family |
|---|---|---|---|---|
| `debian` | `12` | `x86_64` | `speechify-stt-<version>-debian12-amd64.deb` | apt |
| `debian` | `12` | `aarch64` | `speechify-stt-<version>-debian12-arm64.deb` | apt |
| `debian` | `13` | `x86_64` | `speechify-stt-<version>-debian13-amd64.deb` | apt |
| `ubuntu` | `22.04` | `x86_64` | `speechify-stt-<version>-ubuntu22.04-amd64.deb` | apt |
| `ubuntu` | `24.04` | `x86_64` | `speechify-stt-<version>-ubuntu24.04-amd64.deb` | apt |
| `fedora` (no "ostree system" line) | `45` | `x86_64` | `speechify-stt-<version>-fedora45-x86_64.rpm` | dnf |
| `fedora` (no "ostree system" line) | `45` | `aarch64` | `speechify-stt-<version>-fedora45-aarch64.rpm` | dnf |
| `almalinux`, `rocky`, `rhel` | `10` or `10.x` | `x86_64` | `speechify-stt-<version>-el10-x86_64.rpm` | dnf |
| `opensuse-leap` | `16.0` | `x86_64` | `speechify-stt-<version>-opensuse-leap16-x86_64.rpm` | zypper |
| `opensuse-tumbleweed` (no "transactional system" line) | | `x86_64` | `speechify-stt-<version>-opensuse-tumbleweed-x86_64.rpm` | zypper |
| `arch` | | `x86_64` | `speechify-stt-<version>-arch-x86_64.pkg.tar.zst` | pacman |
| anything else, glibc 2.35 or newer | | `x86_64` or `aarch64` | the AppImage or the portable tarball (below) | portable |

Each package is built for the distribution release it names. Use a package only when `ID`, `VERSION_ID` and the architecture all match its row. A derivative (Linux Mint, Pop!_OS, Zorin, EndeavourOS, Manjaro and others) or another release (Fedora 44, Ubuntu 25.04) gets the AppImage or the tarball.

**Portable builds.** Both need glibc 2.35 or newer (the last number on the `ldd` line). Their files:

| | x86_64 | aarch64 |
|---|---|---|
| Portable tarball | `speechify-stt-<version>-x86_64.tar.gz` | `speechify-stt-<version>-aarch64.tar.gz` |
| AppImage | `Speechify-<version>-x86_64.AppImage` | `Speechify-<version>-aarch64.AppImage` |

Ask the user which one they want. The tarball installs into `~/.local` and puts `speechifyctl` in `~/.local/bin`; the AppImage stays one file that must not be moved after installing. If they have no preference, use the tarball: the later steps are simpler with it.

**Special systems:**

- **Fedora Atomic** (Silverblue, Kinoite, Bazzite, Bluefin, Aurora: the "ostree system" line) and **openSUSE Aeon, Kalpa and MicroOS** (the "transactional system" line) can't add packages the usual way. Use the AppImage or the tarball. Don't layer the RPM.
- **SteamOS, Vanilla OS, Endless OS** and other read-only systems: the AppImage or the tarball.
- **NixOS** (`ID=nixos`): **STOP.** There is no Nix package for the public release, and NixOS runs the AppImage and the tarball only with `programs.nix-ld` or `appimage-run`. Tell the user that and ask how they want to go on.
- **Not supported:** RHEL 9 and its rebuilds (AlmaLinux 9, Rocky Linux 9, Oracle Linux 9, CentOS Stream 9), 32-bit systems (`i686`, `armv7l`), and musl distributions such as Alpine (`ldd --version` says musl). **STOP** and tell the user Speechify can't run there.

## Step 2. Pick the release

`<tag>` is the release's tag, such as `v1.0.0`; `<version>` is the tag without the `v`. Use the latest release unless the user asked for another:

```sh
curl -fsSLI -o /dev/null -w '%{url_effective}\n' https://github.com/SpeechifyInc/speechify-linux-releases/releases/latest
```

Expected: a URL ending in `/releases/tag/v1.0.0` or a newer tag; the tag is its last part. If it ends in `/releases` instead, there is no stable release yet: **STOP** and ask the user which tag to use (the [releases page](https://github.com/SpeechifyInc/speechify-linux-releases/releases) lists them). If the user named a tag, use theirs.

Each step below starts in the same folder and reads the same three values from a file there, so it works even when your shell doesn't keep variables between commands. Write it once, with the tag and the file from Step 1 (`<version>` filled in):

```sh
mkdir -p ~/Downloads/speechify-install && cd ~/Downloads/speechify-install
cat > vars.sh <<'VARS'
TAG=v1.0.0
VERSION=1.0.0
FILE=speechify-stt-1.0.0-debian12-amd64.deb
VARS
. ./vars.sh && echo "$TAG $VERSION $FILE"
```

## Step 3. Download

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
BASE=https://github.com/SpeechifyInc/speechify-linux-releases/releases/download/$TAG
for f in "$FILE" SHA256SUMS SHA256SUMS.sig speechify-release-key.asc; do
  curl -fsSLO "$BASE/$f" || echo "FAILED: $f"
done
ls -l
```

Expected: no `FAILED` line, and `ls` lists the four files and `vars.sh`. Without `curl`, use `wget -q "$BASE/$f"` in the loop. A failure (`404`) means the file name doesn't match the release: compare it with the release's file list at `https://github.com/SpeechifyInc/speechify-linux-releases/releases/tag/<tag>`.

## Step 4. Verify the download

No `sudo` here. If `gpg` is missing (`command -v gpg` prints nothing), **STOP** and ask the user to install it from their distribution: `sudo apt install gnupg`, `sudo dnf install gnupg2`, `sudo zypper install gpg2` or `sudo pacman -S gnupg`. That comes from the distribution's own signed repositories, so it's safe to do before this check.

**4a. The key's fingerprint:**

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
gpg --show-keys --with-colons speechify-release-key.asc | awk -F: '$1 == "fpr" { print $10; exit }'
```

It must print exactly:

```
D5BD4F674746CABD8A9959905549E070EA6719AA
```

That is the fingerprint `D5BD 4F67 4746 CABD 8A99  5990 5549 E070 EA67 19AA` without spaces. Anything else: **STOP**, tell the user, and delete the folder.

**4b. The signature on the checksum list:**

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
gpg --import speechify-release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS; echo "exit=$?"
```

Expected: `gpg: Good signature from "Speechify Linux Releases <linux-releases@speechify.com>"`, `Primary key fingerprint: D5BD 4F67 4746 CABD 8A99  5990 5549 E070 EA67 19AA` and `exit=0` (gpg writes its lines to stderr). gpg also warns `This key is not certified with a trusted signature!`; that is normal, because you checked the fingerprint yourself in 4a. `BAD signature`, `No public key` or any other exit status: **STOP**.

**4c. The file's checksum:**

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
sha256sum --check --ignore-missing SHA256SUMS; echo "exit=$?"
```

Expected: a line `<your file>: OK` and `exit=0`. `FAILED`, or no line naming your file: **STOP**. The key file and the signature aren't in `SHA256SUMS`; that's expected.

## Step 5. Install

**STOP:** this needs `sudo` (except the portable builds). Show the user the command for their family and ask before you run it. The commands below answer the package manager's "continue?" question with yes (`-y`, `--noconfirm`), since the user has just agreed; without it they abort when your shell has no terminal. If the user runs the command in their own terminal, they can leave that out.

**apt** (Debian, Ubuntu):

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
sudo apt install -y ./$FILE
```

**dnf** (Fedora, AlmaLinux, Rocky Linux, RHEL 10). The first command imports the signing key, and the second makes dnf check the package's signature, which it skips for a local file otherwise:

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
sudo rpm --import speechify-release-key.asc
sudo dnf install -y --setopt=localpkg_gpgcheck=1 ./$FILE
```

**zypper** (openSUSE): zypper refuses the package until the key is imported.

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
sudo rpm --import speechify-release-key.asc
sudo zypper --non-interactive install ./$FILE
```

**pacman** (Arch). The Arch package has no signature of its own; Step 4's checksum is its check.

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
sudo pacman -U --noconfirm ./$FILE
```

**Portable tarball** (no `sudo`). It installs into `~/.local`:

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
tar xzf "$FILE"
./${FILE%.tar.gz}/install.sh
```

**AppImage** (no `sudo`). `--integrate` runs it from where it is, so ask the user where to keep it first, for example `~/Applications`, and move it there before you run it:

```sh
cd ~/Downloads/speechify-install && . ./vars.sh
mkdir -p ~/Applications && mv "$FILE" ~/Applications/
chmod +x ~/Applications/"$FILE"
~/Applications/"$FILE" --integrate
```

`--integrate` adds Speechify to the app menu, starts it with the session and sets up sign-in links.

**Check:**

```sh
speechifyctl --version
```

Expected: `speechifyctl <version>`, the version from Step 2. The AppImage puts no `speechifyctl` on the PATH: use `~/Applications/<file> ctl` wherever this page says `speechifyctl` (for example `~/Applications/<file> ctl --version`). With the tarball, if `speechifyctl` isn't found, use `~/.local/opt/speechify-stt/AppRun ctl`.

If the install fails, show the user the error. Don't retry with `--force`, `--nodeps`, `--allow-unsigned-rpm` or another package.

## Step 6. Start Speechify

```sh
speechifyctl settings
```

Speechify's window opens with onboarding (Introduction, Setup, Learn), and its service starts. Tell the user it's there and leave it open: they go through it in Step 9. Onboarding is where the desktop's dialogs for shortcuts and typing show, after it explains them, so none should appear yet.

## Step 7. Check with the doctor

```sh
speechifyctl doctor; echo "exit=$?"
```

It prints the desktop, the session and the distribution, then one line per check, and a last line:

```
desktop: GNOME (compositor: Mutter)
session: wayland (WAYLAND_DISPLAY, DISPLAY set)
distro:  Debian GNU/Linux 12 (bookworm)

OK    GTK 4: 4.8.3
WARN  tray icon: no StatusNotifierItem host (Speechify still works through its window, CLI and shortcuts)
      → sudo apt install gnome-shell-extension-appindicator, then enable "AppIndicator and KStatusNotifierItem Support" in Extensions
...

Everything Speechify needs to dictate is available.
exit=0
```

- `OK`: nothing to do.
- `WARN`: a feature is missing or limited, and dictation still works. Tell the user what it is.
- `FAIL`: something is missing. If a critical check failed, the last line says `Some critical checks FAILED` and the exit status is `1`: Speechify can't start or can't dictate until it's fixed.
- `→` lines are the fix for the line above. If one needs `sudo`, a log out, an extension or a choice between options, **STOP**, show it to the user and ask. Then run the doctor again.

Lines you'll often see, and what to do:

| Line | What to do |
|---|---|
| `Sign-in links: Sign-in links aren't set up` | Run `speechifyctl fix-sign-in-links` (no `sudo`; it makes Speechify the handler of `speechify://` links in the user's `~/.config/mimeapps.list`). Tell the user. Versions before 1.0.1 show this line after every package install, even when sign-in links already work; the command is harmless then too. |
| `global shortcuts: … the running service got no shortcuts` on GNOME 48+ or KDE | Expected until the user confirms the shortcuts in onboarding (Step 9). |
| `global shortcuts: no GlobalShortcuts portal …`, `keyboard access (evdev)` | Step 8. On a window manager the fix is `speechifyctl setup` (versions before 1.0.1 suggest pasting the lines `speechifyctl sway-config` or `hyprland-config` prints instead; `setup` does that for you, and can undo it). |
| `voice typing service: … although Launch at startup is off` | Versions before 1.0.1 show it when the doctor runs before Speechify has started once. Run Step 6, then the doctor again; it goes away. |
| `tray icon` | Optional. Ask the user whether they want the tray icon: on GNOME it needs a package and an extension, on a window manager a tray in the bar. |
| `Over other apps` on GNOME Wayland | Nothing to install: a few reading features need an X11 session. Tell the user. |
| `clipboard: no data-control protocol` | Nothing to do: Speechify uses `wl-copy` and `wl-paste` instead. |
| `Speechify Cloud connection` with `couldn't reach` | A network, firewall or proxy problem: show the line to the user. |

## Step 8. Shortcuts

Use `$XDG_CURRENT_DESKTOP` from Step 1 and the doctor's `global shortcuts` line. [DESKTOPS.md](DESKTOPS.md) has every desktop's details.

- **GNOME 48 and later, KDE Plasma 6, Plasma 5.27 on Wayland:** nothing to run. Onboarding shows the desktop's dialog, and the user confirms it: GNOME's "Add Keyboard Shortcuts" (**Add**), KDE's (**OK**). Tell the user to expect it.
- **GNOME 47 and older on Wayland** (Ubuntu 22.04 and 24.04, Debian 12, AlmaLinux and RHEL 10; the doctor says `no GlobalShortcuts portal`): ask the user, then run `speechifyctl gnome-shortcuts install`. It adds GNOME custom shortcuts and prints them. Dictation is then Super+Alt+D: press to start, press again to type the text. `speechifyctl gnome-shortcuts uninstall` removes them.
- **COSMIC, Cinnamon on Wayland:** ask, then `speechifyctl cosmic-shortcuts install` or `speechifyctl cinnamon-shortcuts install`.
- **Xfce, Cinnamon, MATE, Pantheon, GNOME or KDE on Xorg, other X11 window managers:** nothing to do.
- **i3, sway, Hyprland, labwc, niri, river 0.3:** run `speechifyctl setup --print` to see the change to the window manager's config, and show it to the user. Once they agree, `speechifyctl setup --yes` makes it: it backs up the config, adds Speechify's keys and reloads the window manager. Without `--yes` and without a terminal, `setup` changes nothing and says so. Dictation is then Super+Alt+D (hold), hands-free Super+Alt+Shift+D, and the window manager starts Speechify at login. `speechifyctl setup --remove` undoes it. If the config is written by Nix, home-manager or another tool, `setup` prints the lines instead: show them to the user.
- **Other Wayland compositors** (Wayfire, dwl, river 0.4): see [DESKTOPS.md, Other](DESKTOPS.md#other).

**Holding Right Alt alone.** On Wayland no desktop shortcut can be a single modifier, so other keys stand in for it (DESKTOPS.md, "The default keys"). To hold Right Alt instead, the user must join the `input` group. **STOP** and ask, and tell them:

- any program they run can then read every keystroke, including passwords;
- it needs `sudo` and a log out and back in.

Only if they agree:

```sh
sudo usermod -aG input $USER
```

Then ask them to log out and back in. On X11, Right Alt works without the group.

## Step 9. Onboarding, sign-in and the first dictation (the user does this)

**STOP** and hand over to the user:

1. They go through onboarding in Speechify's window and sign in ("Already have an account? Sign in", or the sign-in step). Sign-in opens their browser. Don't type anything into the browser or the sign-in page.
2. They answer the desktop's dialogs when onboarding brings them up: the shortcuts (Step 8) and, on GNOME and KDE, the request to type ("Allow remote control?" or a Share dialog).
3. They click into a text field, hold the dictation key, speak and let go. Speechify's Home page shows the keys in effect on their desktop.

If they closed the window, `speechifyctl settings` opens it again. When they're done, run `speechifyctl doctor` once more and go through anything new with them. `speechifyctl status` shows `Account:` (signed in or out) and how the shortcuts reach Speechify.

## Update

Speechify checks once a day for a new release and shows "Update available" on its Home page. It doesn't install it. To update, run Steps 2 to 5 again with the new tag in `vars.sh`; settings and history stay.

## Uninstall

Ask before running these, and add `-y` (`--noconfirm` for pacman) as in Step 5 when your shell has no terminal. First, as the user, in their desktop session, run `speechifyctl cleanup`: it removes the shortcuts and config lines Speechify added (package removal doesn't). Then:

| Installed with | Remove with |
|---|---|
| apt | `sudo apt purge speechify-stt` |
| dnf | `sudo dnf remove speechify-stt` |
| zypper | `sudo zypper remove speechify-stt` |
| pacman | `sudo pacman -R speechify-stt` |
| Portable tarball | `~/.local/opt/speechify-stt/uninstall.sh` |
| AppImage | `./Speechify-<version>-<arch>.AppImage --unintegrate`, then delete the file |

Settings, history and the stored sign-in stay in `~/.config/speechify-stt` and `~/.local/share/speechify-stt`.

## When something goes wrong

Report it as an [issue](https://github.com/SpeechifyInc/speechify-linux-releases/issues/new/choose). `speechifyctl diagnostics report` opens the form with the version and setup filled in. Issues are public: don't paste anything the user dictated, their email address, account ID or tokens. For logs, attach the zip from `speechifyctl diagnostics save --for-issue`, after the user has checked it. Billing and account problems go to support@speechify.com.
