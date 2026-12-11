# Speechify for Linux

Speechify voice typing for Linux. Hold **Right Alt** and speak, and your words are typed into whatever field has the focus. **Right Alt+Space** starts hands-free dictation, and **Escape** cancels. History keeps your recent dictations so you can copy or paste one again, and read aloud reads the text you select in any app.

Download it from the [latest release](https://github.com/SpeechifyInc/speechify-linux-releases/releases/latest). This repository holds the signed packages, the release notes and the source of the bundled libraries. The app's source code isn't public.

- [Install](#install)
- [Verify the download](#verify-the-download)
- [After installing](#after-installing)
- [Set up on your desktop](#set-up-on-your-desktop)
- [Coming later](#coming-later)
- [Reporting issues](#reporting-issues)

## Install

Each release has a file for each system below. Its release notes give the exact command for every file. In the commands, `<version>` is the release's version (for example `1.0.0`), `<release>` is the distribution release the package was built for, and `<arch>` its architecture. Run the command in the folder you downloaded the file to.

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

On SteamOS, Vanilla OS, Endless OS and other systems that can't add packages, use the AppImage or the portable tarball.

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

Speechify's shortcuts reach it in different ways on different desktops. On most desktops they work as soon as Speechify runs. On window managers such as sway and Hyprland, the window manager's own config has to run them. This section says, for each desktop, what happens by itself, what to click, which lines go in your config, and how to undo it.

Find your desktop in the table, then go to its section.

### Which desktop needs what

| Desktop | Works by itself | One click | By hand |
|---|---|---|---|
| [GNOME 48 and later](#gnome) | Yes, after you click **Add** once | | |
| [GNOME 47 and older](#gnome) (Wayland; the portal before 48) | No | **Add GNOME shortcuts** | `speechifyctl gnome-shortcuts install` |
| [KDE Plasma 6](#kde), Plasma 5.27 on Wayland | Yes, after you click **OK** once | | |
| [KDE Plasma 5](#kde) on X11 | Yes | | |
| [Xfce](#xfce), [Cinnamon](#cinnamon), [MATE](#mate), [Pantheon](#pantheon), GNOME or KDE on Xorg | Yes | | |
| [COSMIC](#cosmic), [Cinnamon on Wayland](#cinnamon-on-wayland) | No | **Add COSMIC shortcuts**, **Add Cinnamon shortcuts** | `speechifyctl cosmic-shortcuts install`, `speechifyctl cinnamon-shortcuts install` |
| [i3](#i3) | Keys: yes. Starting with the session: no | **Set it up for me** | `speechifyctl setup` |
| [sway](#sway), [Hyprland](#hyprland), [labwc](#labwc), [niri](#niri), [river](#river) 0.3 | No | **Set it up for me** | `speechifyctl setup` |
| [river 0.4, Wayfire, dwl and others](#other) | No | | The input group, or your own key bindings |

"Works by itself" means the keys work without changing any file. Holding a single key such as Right Alt works by itself on X11 (Xfce, Cinnamon, MATE, i3, GNOME or KDE on Xorg); on Wayland it needs [the input group](#hold-a-single-key-the-input-group).

### The default keys

The keys are set in Speechify: in Settings › Shortcuts, or under `[hotkeys]` in `~/.config/speechify-stt/config.toml`. Some desktops can't bind some keys, so other keys stand in for them there. Keys you set yourself are kept as you set them, unless the desktop can't bind them.

| Action | Default | Stand-in on Wayland without the input group | Stand-in in a window manager's config |
|---|---|---|---|
| Start dictation (hold) | Right Alt | Ctrl+Super+Space | Super+Alt+D |
| Hands-free | Right Alt+Space | Ctrl+Super+H | Super+Alt+Shift+D |
| Cancel | Escape, while recording | Escape | Super+Alt+Escape |
| Paste last dictation | Ctrl+Super+V | | |
| Rewrite selection | Ctrl+Super+W | | |
| Read selection | Super+Alt+T | | |
| Stop reading | Super+Alt+X | | |
| Pause or resume reading | Super+Alt+Space | | |
| Skip backward, Skip forward | Super+Alt+W, Super+Alt+E (while a read is loaded) | | |
| Speed up, Slow down | Super+Alt+F, Super+Alt+A (while a read is loaded) | | |
| Screenshot and listen | Super+Alt+C | | |

Why the stand-ins:
- No desktop shortcut system can bind a single modifier (Right Alt) or tell Right Alt from Left Alt. Only reading the keys directly can: on X11, Speechify reads them from the X server (XInput 2); on Wayland, that needs the input group.
- On X11 without the input group, Right Alt+Space would be bound as Alt+Space, which window managers use (xfwm4's window menu), so Ctrl+Super+H stands in for Hands-free there.
- With the input group too, Ctrl+Super+H stands in for Hands-free on GNOME, KDE, Cinnamon, Xfce, MATE, Budgie, LXQt and Pantheon. Speechify reads the keys without taking them from the desktop, and there Alt+Space opens the window menu (KRunner on KDE), which would then take the keyboard and the dictated text; so does Openbox, alone or under LXDE. Right Alt held alone stays. Where the keyboard layout makes Right Alt AltGr (German, French and most other European layouts), the window manager sees AltGr+Space instead, and Right Alt+Space stays. A double tap of Right Alt can start hands-free too ([below](#hands-free-on-a-double-tap)).
- A window manager binding of Escape alone would take Escape from every app, so the config uses Super+Alt+Escape.
- On X11, where the window manager already has Ctrl+Super+H, Hands-free shows as not set, with the reason, on the Shortcuts page: pick other keys there.
- GNOME 47 and older's custom shortcuts use Super+Alt+D for dictation (press to start, press again to insert, so there is no separate Hands-free key) and Super+Alt+Escape for Cancel: see [GNOME](#gnome).

Speechify's Home page and the Shortcuts page always show the keys in effect on your desktop.

#### Hands-free on a double tap

As on the Mac, Hands-free can start on a double tap instead of a press: in Settings › Shortcuts, set Hands-free to **Double Tap** (`hands_free_double_tap = true` under `[hotkeys]`). Two quick presses of its key start hands-free, and two more stop it; one press does nothing. Each press must be let go within 0.4 s, and the second must come within 0.4 s of the first; on Start dictation's own key, a press must be let go before holding starts dictating (`hold_ms`, 150 ms). The key can be Start dictation's own key, such as Right Alt: a quick double tap then starts hands-free and never starts a hold, and holding the key still dictates while you hold it.

A double tap needs the key's release, so it works only where Speechify reads the keys itself: X11, the input group (evdev) and the GlobalShortcuts portal (GNOME 48 and later, KDE Plasma). The Shortcuts page offers it only there. A window manager's config (the sway, Hyprland, i3 and other snippets) and the custom shortcuts of GNOME 47 and older run `speechifyctl` on a press, so there Hands-free stays a press. A single key such as Right Alt needs X11 or the input group, as for holding it.

### Check that it works

1. **The key test.** Onboarding runs it on its **Press your shortcut now** step, after the Shortcut step; in Settings › Shortcuts › On this desktop, click **Test your shortcut**. Press a shortcut within 15 seconds. Speechify says which shortcut arrived. During the test nothing starts: no dictation, no reading, no paste.
2. **`speechifyctl doctor`** checks the whole setup and prints what to fix. Its "global shortcuts" line says how the keys reach Speechify here, and which ones don't. The app's Check Setup button shows the same report.
3. **`speechifyctl doctor --fix`** repairs what is Speechify's own to repair: sign-in links that don't come back to Speechify, and Speechify's lines in your window manager's config when they are out of date with your keys (only where `speechifyctl setup` put them). It never adds lines to a config you haven't set up; for that it tells you to run `speechifyctl setup`.

### How "Set it up for me" works

On i3, sway, Hyprland, labwc, niri and river, Speechify can put its keys in the window manager's config for you. The **Set it up for me** button (in onboarding's Shortcut step, and in Settings › Shortcuts › On this desktop) runs `speechifyctl setup --yes`. You can run the command yourself:

| Command | What it does |
|---|---|
| `speechifyctl setup` | Shows the change and asks before making it |
| `speechifyctl setup --yes` | Makes the change without asking |
| `speechifyctl setup --print` | Only shows the change |
| `speechifyctl setup --remove` | Takes Speechify's lines out again |
| `speechifyctl setup --wm sway` | Sets up another window manager than the running one: `hyprland`, `sway`, `i3`, `labwc`, `niri` or `river` |

What it does, in order:
1. Writes a file of Speechify's own next to your config (for example `~/.config/sway/speechify.conf`).
2. Adds one line to your main config that loads that file, under a marker comment. labwc has no way to load another file, so there the key bindings go into `rc.xml` itself, between two marker comments.
3. Takes out Speechify lines you pasted earlier (from `speechifyctl sway-config` and the like), so no key runs twice. If they run into lines of your own (their closing line is gone), it changes nothing and asks you to take them out.
4. Backs up your config first, as `<config>.speechify-backup-<YYYYMMDD-HHMMSS>` (the time is UTC). It keeps the oldest of these backups per config (your config from before Speechify) and the newest 5.
5. Runs the window manager's own checker on the config before and after the change. A config that fails the check before is left alone.
6. Reloads the running window manager and checks that it took the change.
7. If any step fails, puts every file back as it was and says why. If putting back fails too, it says that, and where the backup is.

It never creates the main config of niri, nor Hyprland's when there is none at all (with only a system-wide one, see [Hyprland](#hyprland)). Both write their default config, with their own keys, the first time they start, and only when there is no config yet. If yours isn't there yet, start the window manager once, then run setup again. Nor does it create a `hyprland.lua` beside your `hyprland.conf`: Hyprland 0.55 and later would read it instead.

Two setups never run at once: the second waits. If your config changes while setup asks you, setup changes nothing and says so. A block of Speechify's keys with one of its marker comments gone is left alone too, with the line to fix. In river's `init`, the line goes before a closing `exec rivertile …`, as nothing after it runs.

Later, when you change a key in Speechify, Speechify rewrites its file and reloads the window manager. It does this only where `speechifyctl setup` put the file.

The marker comment looks like this (sway, i3 and Hyprland's `hyprland.conf`):

```
# Speechify's keys, added by `speechifyctl setup` (undo: speechifyctl setup --remove)
include ~/.config/sway/speechify.conf
```

Don't edit Speechify's file: it is written again when the keys change. To change a key, change it in Speechify.

`--remove` takes out the marker comment, the line and Speechify's file. Lines you added by hand stay.

### Hold a single key: the input group

To hold Right Alt (or any single modifier) to dictate, Speechify has to read the keys directly. On X11 the X server gives them to it (XInput 2 raw key events), so a single key works there without anything below: it acts only while the session is unlocked, and not while a screen locker holds the keyboard and the mouse. On Wayland it needs the `input` group:

```sh
sudo usermod -aG input $USER
```

Then log out and back in.

- **Security:** any program running as a member of the input group can read every keystroke, including passwords. Join it only if you accept that.
- There is no button for this in the app. The Shortcuts page and `speechifyctl doctor` show the command.
- With the input group, Speechify reads its keys itself on every desktop, and you can change them in Settings › Shortcuts. On sway and Hyprland the config lines are then not needed.
- **Foot pedals and mouse buttons:** with the input group, Speechify also reads a device that has a key a shortcut uses, so a pedal set to send F13 to F24 works once you record that key. A button (a mouse's side buttons, a pedal that sends buttons) is set by its evdev name under `[hotkeys]` in config.toml, for example `dictate = "BTN_SIDE"` (`BTN_EXTRA`, `BTN_0`; `evtest` shows the name). Only the input group can read buttons.
- Instead of the group, the packages ship an optional udev rule, `71-speechify-keyboards.rules.optional` (in `/usr/share/doc/speechify-stt`). It gives the keyboards to whoever is logged in at the seat. It has the same security cost. The file's comments say how to install it.
- **nixos:** add the group in your configuration instead: `users.users.<you>.extraGroups = [ "input" ];`, then rebuild and log in again.
- **Remote logins:** in a login through xrdp, a VNC server's own session (`vncserver`, Xvnc), NoMachine's or GNOME's remote login, your keys come in over the network, never through the machine's keyboards. Speechify doesn't read the keyboards there, even with the input group, and binds the stand-in keys instead: Ctrl+Super+Space to hold, Ctrl+Super+H for hands-free. `speechifyctl doctor` says so. When you share the screen of a local login instead (x11vnc, GNOME's or KDE's desktop sharing, Barrier, Synergy, Input Leap), Speechify can't tell: Right Alt held at the machine works, but Right Alt held in the viewer may not reach Speechify. To dictate from the viewer, set a shortcut that isn't a single key in Settings › Shortcuts, such as Ctrl+Super+Space.
- **Keyboard layouts where Right Alt is AltGr** (most European ones): typing with AltGr still works. A key typed with Right Alt within a second of pressing it, such as the e of €, means you were typing, and the dictation it began is dropped. Where the layout makes Right Alt AltGr, the Korean Hangul key or the Compose key (`compose:ralt`), onboarding offers Ctrl+Super+Space and Ctrl+Super+H instead, and `speechifyctl doctor` warns.

### AppImage and tarball

The AppImage puts no `speechifyctl` on your PATH, and the tarball's link in `~/.local/bin` isn't on every desktop's PATH. Run the commands on this page through the AppImage instead, for example `~/Applications/Speechify.AppImage ctl gnome-shortcuts install`; with the tarball, use `~/.local/opt/speechify-stt/AppRun ctl …`.

What Speechify writes for your desktop runs the same way: custom shortcuts, the sway, i3, Hyprland, labwc, niri and river lines, and COSMIC's and Cinnamon's shortcuts. The app's advice and `speechifyctl doctor` name the command in that form too. When a newer AppImage takes over from an older one, it points the GNOME, Cinnamon and COSMIC custom shortcuts at itself; keys you changed in the desktop's settings stay. Speechify also repoints them at its start when the AppImage they name was moved or deleted.

**After moving the AppImage:**
1. Run `--integrate` from its new place.
2. Press **Update GNOME shortcuts** in Settings › Shortcuts (or COSMIC's, or Cinnamon's), or run `setup` again. The shortcuts written from the old place still name it, so the button and the doctor say they need updating.

### Managed configs (Nix, home-manager)

Speechify never edits a config that:
- links into the Nix store (home-manager's `xdg.configFile`, for example), or is in the Nix store,
- says in its first lines that a tool writes it ("generated by", "do not edit", "home-manager", "chezmoi" and the like), or
- can't be written.

There, `speechifyctl setup` and **Set it up for me** show the lines instead, with a Copy button in the app and a link to your desktop's section here. Add them in the place that writes the config.

Examples for home-manager (adapt them to your setup):

```nix
# sway: save Speechify's file as ~/.config/sway/speechify.conf (`speechifyctl setup --print` shows its text)
wayland.windowManager.sway.extraConfig = "include ~/.config/sway/speechify.conf";

# Hyprland (hyprland.conf)
wayland.windowManager.hyprland.extraConfig = "source = ~/.config/hypr/speechify.conf";

# Or let home-manager write Speechify's file too (the text that `speechifyctl setup --print` shows):
xdg.configFile."sway/speechify.conf".text = ''
  ...
'';
```

A file that home-manager writes doesn't change when you change keys in Speechify. Copy the new lines again after a key change.

---

### GNOME

#### GNOME 48 and later

**What's automatic:** Speechify registers its shortcuts with GNOME through the desktop portal (GlobalShortcuts). GNOME asks once to add them.

**What to click:** in GNOME's window "Add Keyboard Shortcuts", click **Add**. If you closed it, change any shortcut in Settings › Shortcuts and GNOME asks again. When you change a key in Speechify, Speechify changes GNOME's shortcut to match.

**Hold Right Alt:** GNOME can't bind a single modifier. Without the input group, hold Ctrl+Super+Space to dictate, and press Ctrl+Super+H for hands-free. Join [the input group](#hold-a-single-key-the-input-group) to hold Right Alt; hands-free stays on Ctrl+Super+H, since GNOME would also take Right Alt+Space as Alt+Space and open its window menu.

**GNOME 48 (Debian 13, Ubuntu 25.04):** its portal loses keys changed while Speechify runs, so there Speechify sets the keys before it registers them, and Cancel is Super+Alt+Escape all the time instead of Escape while recording. Skip backward, Skip forward and the speed keys keep their keys all the time too, and do nothing while no read is loaded. GNOME 49 and later work as above.

**Undo:** quit Speechify; its shortcuts do nothing while it isn't running. Uninstalling Speechify removes them for good.

What decides this is the portal, not GNOME's version: `xdg-desktop-portal-gnome` 48 or later. AlmaLinux and RHEL 10 run GNOME 49 with portal 47.3, so they follow the next section.

#### GNOME 47 and older

This is every GNOME on Wayland whose portal is older than 48: GNOME 42 (Ubuntu 22.04), 43 (Debian 12), 46 (Ubuntu 24.04), 47 (Fedora 41), and AlmaLinux and RHEL 10.

**What's automatic:** nothing. This GNOME's portal has no GlobalShortcuts, so Speechify can't register keys. GNOME's own custom shortcuts can run Speechify instead.

**What to click:** **Add GNOME shortcuts**, in onboarding's Shortcut step or in Settings › Shortcuts › On this desktop. Or run:

```sh
speechifyctl gnome-shortcuts install
```

It adds these custom shortcuts (with the default keys):

| GNOME shortcut | Keys | Runs |
|---|---|---|
| Speechify: toggle dictation | Super+Alt+D | `speechifyctl dictation toggle` |
| Speechify: rewrite selection | Ctrl+Super+W | `speechifyctl rewrite --from-key` |
| Speechify: read selection | Super+Alt+T | `speechifyctl read-selection` |
| Speechify: skip back a sentence | Super+Alt+W | `speechifyctl tts back --from-key` |
| Speechify: skip forward a sentence | Super+Alt+E | `speechifyctl tts forward --from-key` |
| Speechify: speed up reading | Super+Alt+F | `speechifyctl tts faster --from-key` |
| Speechify: slow down reading | Super+Alt+A | `speechifyctl tts slower --from-key` |
| Speechify: screenshot and listen | Super+Alt+C | `speechifyctl tts screenshot --from-key` |
| Speechify: cancel dictation | Super+Alt+Escape | `speechifyctl dictation cancel` |
| Speechify: paste last dictation | Ctrl+Super+V | `sh -c 'sleep 0.7; speechifyctl paste-last --from-key'` |
| Speechify: stop reading | Super+Alt+X | `speechifyctl tts stop --from-key` |
| Speechify: pause or resume reading | Super+Alt+Space | `speechifyctl tts toggle --from-key` |

GNOME's custom shortcuts run only on a key press, never on a release. So dictation is **press to start, press again to insert**; there is no hold to dictate, and Start dictation's keys already work hands-free. Paste last waits 0.7 s before it types, so that the text isn't typed while Ctrl and Super are still down.

**The lines:** `speechifyctl gnome-shortcuts print` prints the `gsettings` commands without running them.

**After changing keys** in `config.toml`, or after an update that adds a shortcut, run `speechifyctl gnome-shortcuts install` again (the button then says **Update GNOME shortcuts**).

**Undo:** `speechifyctl gnome-shortcuts uninstall`. It removes Speechify's shortcuts and keeps yours.

**Hold to dictate:** join [the input group](#hold-a-single-key-the-input-group). Speechify then reads the keyboard itself and Right Alt works as a hold key.

#### GNOME on Xorg

Speechify grabs its keys from the X server, and reads Right Alt held alone from it. Nothing to set up.

#### Distro notes

| `/etc/os-release` ID | GNOME | Package |
|---|---|---|
| ubuntu | 22.04: GNOME 42, 24.04: GNOME 46 (both custom shortcuts); 25.04 and later: GNOME 48+ | `sudo apt install xdg-desktop-portal-gnome` |
| debian | 12: GNOME 43 (custom shortcuts); 13: GNOME 48 | `sudo apt install xdg-desktop-portal-gnome` |
| fedora | 40: GNOME 46, 41: GNOME 47 (custom shortcuts); 42 and later: GNOME 48+ | `sudo dnf install xdg-desktop-portal-gnome` |
| arch | current GNOME | `sudo pacman -S xdg-desktop-portal-gnome` |
| opensuse | Tumbleweed: current GNOME | `sudo zypper install xdg-desktop-portal-gnome` |
| nixos | `services.xserver.desktopManager.gnome.enable` brings the portal | |

### KDE

#### Plasma 6

**What's automatic:** Speechify registers its shortcuts with KDE through the desktop portal (GlobalShortcuts). KDE asks once to confirm them.

**What to click:** in KDE's window, click **OK**. If you closed it, change any shortcut in Settings › Shortcuts and KDE asks again. When you change a key in Speechify, Speechify changes KDE's shortcut to match. KDE lists them in System Settings › Shortcuts, under Speechify.

**Hold Right Alt:** KDE can't bind a single modifier. Without the input group, hold Ctrl+Super+Space to dictate, and press Ctrl+Super+H for hands-free (with the input group too: Alt+Space is KRunner). Plasma 6 can run a shortcut made of two modifiers alone, such as Ctrl+Super, for an action you tap (Hands-free, Paste last dictation); a hold still needs the input group.

**Undo:** quit Speechify; its shortcuts do nothing while it isn't running. To remove them from the list, delete them in System Settings › Shortcuts.

#### Plasma 5

- **On X11** (the default on Plasma 5): Speechify grabs its keys from the X server. Nothing to set up.
- **On Wayland, Plasma 5.27:** as Plasma 6 above: click **OK** once. This needs `xdg-desktop-portal-kde`.
- **On Wayland, before 5.27:** there is no GlobalShortcuts portal. Add custom shortcuts in System Settings › Shortcuts › Add New › Command (Custom Shortcuts, or khotkeys on Plasma 5) that run `speechifyctl dictation toggle` and `speechifyctl read-selection`. Or join [the input group](#hold-a-single-key-the-input-group).

**Undo:** delete the custom shortcuts you added.

**Kubuntu 24.04 on Wayland:** KDE apps and other Qt 5 apps (KWrite, Konsole, System Settings, KeePassXC) started after you log in never join the accessibility bus in this session: Ubuntu's Qt 5 package (5.15.13) tries to join before the bus is connected, and doesn't try again. Speechify then can't check their fields for a password, so dictation into them is copied for a paste instead of typed, with a note saying so. KeePassXC is still refused, since Speechify knows it as a password manager. Kubuntu 24.04's default session, Plasma (X11), doesn't have this: choose it at the login screen. Debian 12's Plasma doesn't have it either.

#### Distro notes

| `/etc/os-release` ID | Plasma | Package for the portal |
|---|---|---|
| ubuntu (Kubuntu) | 22.04: 5.24; 24.04: 5.27 | `sudo apt install xdg-desktop-portal-kde` |
| debian | 12: 5.27; 13: 6 | `sudo apt install xdg-desktop-portal-kde` |
| fedora | 40 and later: 6 | `sudo dnf install xdg-desktop-portal-kde` |
| arch | 6 | `sudo pacman -S xdg-desktop-portal-kde` |
| opensuse | Tumbleweed and Leap 16: 6 | `sudo zypper install xdg-desktop-portal-kde6` (Leap 15: `xdg-desktop-portal-kde`) |
| nixos | | `kdePackages.xdg-desktop-portal-kde` (Plasma 6 brings it) |

### Xfce

**What's automatic:** everything. Xfce runs on X11, and Speechify grabs its keys from the X server. Xfce runs Speechify's autostart entry, so Speechify starts with the session.

**What to click:** nothing. Use the key test to check.

**Hold Right Alt:** works as it is: Speechify reads Right Alt held alone from the X server. Ctrl+Super+H stands in for Right Alt+Space, with or without the input group. A Right Alt+Space you set yourself is bound as Alt+Space, which xfwm4 uses for its window menu; the Home page lists keys that can't be bound.

**Undo:** nothing to undo.

**Distro notes:** the same on every distro (debian, ubuntu, fedora, arch, opensuse): the keys need no extra package. Xfce's experimental Wayland session has no GlobalShortcuts portal: see [Other](#other).

### Cinnamon

**What's automatic:** everything, as on [Xfce](#xfce). Speechify grabs its keys from the X server, and Cinnamon runs the autostart entry. Speechify also gets its keys while Cinnamon holds the keyboard (when Super is down).

**What to click:** nothing. Use the key test to check.

**Hold Right Alt:** works as it is, as on Xfce.

**Undo:** nothing to undo.

**Distro notes:** the same on every distro (Linux Mint's ID is `linuxmint`, with apt): the keys need no extra package.

#### Cinnamon on Wayland

Cinnamon's Wayland session (Linux Mint 22, experimental) has no GlobalShortcuts portal, and Speechify can't grab keys there. Cinnamon's own custom keybindings run Speechify instead.

**What to click:** **Add Cinnamon shortcuts**, in onboarding's Shortcut step or in Settings › Shortcuts › On this desktop. Or run `speechifyctl cinnamon-shortcuts install`. It adds the same shortcuts as [GNOME 47 and older](#gnome-47-and-older), with the same keys, in System Settings › Keyboard › Shortcuts › Custom Shortcuts. They run on a key press only, so dictation is press to start, press again to insert.

**The lines:** `speechifyctl cinnamon-shortcuts print` prints the `gsettings` commands without running them.

**After changing keys** in `config.toml`, run `speechifyctl cinnamon-shortcuts install` again.

**Undo:** `speechifyctl cinnamon-shortcuts uninstall`. It removes Speechify's keybindings and keeps yours.

**Hold to dictate:** join [the input group](#hold-a-single-key-the-input-group), or use the X11 session.

### COSMIC

**What's automatic:** nothing. COSMIC (Pop!_OS 24.04 and later, Fedora's COSMIC spin) has no GlobalShortcuts portal, so Speechify can't register keys. COSMIC's own custom shortcuts can run Speechify instead.

**What to click:** **Add COSMIC shortcuts**, in onboarding's Shortcut step or in Settings › Shortcuts › On this desktop. Or run:

```sh
speechifyctl cosmic-shortcuts install
```

It adds the same shortcuts as [GNOME 47 and older](#gnome-47-and-older), with the same keys, to COSMIC's custom shortcuts file (`~/.config/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom`). COSMIC picks them up at once and lists them in COSMIC Settings › Input Devices › Keyboard › Keyboard shortcuts › Custom shortcuts. A shortcut of yours on the same keys wins: Speechify's is left out, and the command names it. They run on a key press only, so dictation is press to start, press again to insert.

**The lines:** `speechifyctl cosmic-shortcuts print` prints the file as `install` would write it.

**After changing keys** in `config.toml`, run `speechifyctl cosmic-shortcuts install` again (the button then says **Update COSMIC shortcuts**).

**Undo:** `speechifyctl cosmic-shortcuts uninstall`. It removes Speechify's shortcuts and keeps yours.

**Hold to dictate:** join [the input group](#hold-a-single-key-the-input-group).

### Pantheon

elementary OS's Pantheon runs on Xorg by default: as on [Xfce](#xfce), Speechify grabs its keys from the X server and needs no setup. Its Wayland session ("Secure Session" on elementary OS 8): see [Other](#other).

### MATE

**What's automatic:** everything, as on [Xfce](#xfce).

**What to click:** nothing. Use the key test to check.

**Hold Right Alt:** works as it is, as on Xfce.

**Undo:** nothing to undo.

**Distro notes:** the same on every distro: the keys need no extra package.

### i3

**What's automatic:** the keys. i3 runs on X11, and Speechify grabs its keys from the X server. Don't bind the same keys in i3: i3's grab would take them away.

**What isn't:** starting with the session. i3 doesn't start `graphical-session.target` or autostart entries.

**What to click:** **Set it up for me**, or run `speechifyctl setup`. It writes `~/.config/i3/speechify.conf` and adds this to your i3 config:

```
# Speechify's keys, added by `speechifyctl setup` (undo: speechifyctl setup --remove)
include ~/.config/i3/speechify.conf
```

Speechify's file only starts Speechify (`exec --no-startup-id speechifyctl autostart`) and, when it's installed, snixembed, which shows Speechify's tray icon in i3bar's tray. It has no key bindings. The checker is `i3 -C`, and the reload is `i3-msg reload`. Without a config of your own, setup makes one that loads the system's (`/etc/xdg/i3/config`) first.

**By hand:** `speechifyctl i3-config` prints the lines.

**Undo:** `speechifyctl setup --remove`.

**Distro notes:** `include` needs i3 4.20 or later. ubuntu 22.04 has 4.20.1 and debian 12 has 4.22 (`sudo apt install i3`). fedora: `sudo dnf install i3`. arch: `sudo pacman -S i3-wm`. opensuse: `sudo zypper install i3`. On an older i3, setup shows the lines to paste into your config instead.

### sway

**What's automatic:** nothing. sway has no GlobalShortcuts portal, so sway's config runs Speechify's keys. Each key runs `speechifyctl`.

**What to click:** **Set it up for me**, or run `speechifyctl setup`. It writes `~/.config/sway/speechify.conf` and adds this to your sway config:

```
# Speechify's keys, added by `speechifyctl setup` (undo: speechifyctl setup --remove)
include ~/.config/sway/speechify.conf
```

Speechify's file has a `bindsym` for each action and starts Speechify with the session (`exec speechifyctl autostart`). For example:

```
bindsym --no-repeat --to-code Mod4+Mod1+d exec speechifyctl dictation start
bindsym --release --to-code Mod4+Mod1+d exec speechifyctl dictation stop
```

- The checker is `sway --validate`, and the reload is `swaymsg reload`.
- `--to-code` (sway 1.4 and later) binds each key where your first layout has it, so the keys keep working while another layout is active, such as Russian in `us,ru`. Put a Latin layout first in `xkb_layout`.
- Without a sway config of your own, setup makes one that loads `/etc/sway/config` first (or the i3 config sway was reading).

**By hand:** `speechifyctl sway-config` prints the lines to paste.

**Undo:** `speechifyctl setup --remove`.

**With the input group,** Speechify reads its keys itself and the config lines aren't needed.

**Distro notes:** sway 1.7 or later: debian 12 and ubuntu 22.04 have it (`sudo apt install sway`). fedora: `sudo dnf install sway`. arch: `sudo pacman -S sway`. opensuse: `sudo zypper install sway`. nixos: see [Managed configs](#managed-configs-nix-home-manager).

### Hyprland

**What's automatic:** nothing. Hyprland's portal accepts shortcuts but runs them only for binds you add to its config. So Hyprland's config runs Speechify's keys.

**What to click:** **Set it up for me**, or run `speechifyctl setup`. It writes Speechify's file next to the config Hyprland reads, in that config's language.

**Which config Hyprland reads:** its `-c` argument, else `HYPRLAND_CONFIG`, else the first `hypr` directory that has one: `~/.config/hypr`, then each of `$XDG_CONFIG_DIRS` and `/etc/xdg/hypr`, where `hyprland.lua` comes before `hyprland.conf`. When only a system-wide config exists, setup writes `~/.config/hypr/hyprland.conf` (or `.lua`) that loads it first, then Speechify's file; the system's file is never changed.

| Hyprland | Config | Speechify's file | Line added |
|---|---|---|---|
| 0.52 and older | `hyprland.conf` ("legacy" form, same binds) | `speechify.conf` | `source = ~/.config/hypr/speechify.conf` |
| 0.53 to 0.56 | `hyprland.conf` | `speechify.conf` | `source = ~/.config/hypr/speechify.conf` |
| 0.55 and later | `hyprland.lua` | `speechify.lua` | `if package.searchpath("speechify", package.path) then require("speechify") end` |

- 0.55 and 0.56 read `hyprland.lua` when it exists, else `hyprland.conf`.
- **0.57 reads only `hyprland.lua`.** If you only have `hyprland.conf`, 0.57 writes a default `hyprland.lua` and your binds are gone. Move your config to Lua before you upgrade, then run `speechifyctl setup` again.
- To pick the language yourself: `speechifyctl setup --hyprland-format lua` (or `conf`, `legacy`).
- The checker is `Hyprland --verify-config` (0.47 and later). The reload is `hyprctl reload`, then `hyprctl configerrors` must list no errors and `hyprctl binds` must list Speechify's keys.
- Speechify's file starts Speechify with the session (`exec-once`, or `hl.on("hyprland.start")` in Lua).
- In `hyprland.conf`, a release bind runs only while the modifiers are still down: let go of D before Super+Alt, or dictation goes on. `hyprland.lua` doesn't have this problem.

**By hand:** `speechifyctl hyprland-config` prints the lines for the running Hyprland. `--lua`, `--conf` or `--legacy` picks a language.

**Undo:** `speechifyctl setup --remove`.

**With the input group,** Speechify reads its keys itself and the config lines aren't needed.

**Distro notes:**
- arch: `sudo pacman -S hyprland` (extra).
- fedora: from COPR: `sudo dnf copr enable sdegler/hyprland`, then `sudo dnf install hyprland`.
- ubuntu: 26.04 has 0.53: `sudo apt install hyprland`.
- debian: 13 has 0.55 in trixie-backports: `sudo apt install -t trixie-backports hyprland`.
- nixos: `programs.hyprland.enable = true;`. With home-manager, see [Managed configs](#managed-configs-nix-home-manager).

### labwc

**What's automatic:** nothing. labwc has no GlobalShortcuts portal, so labwc's config runs Speechify's keys.

**What to click:** **Set it up for me**, or run `speechifyctl setup`. labwc reads a single `rc.xml` with no includes, so the `<keybind>`s go into `~/.config/labwc/rc.xml` itself, inside `<keyboard>`, between two markers:

```xml
<!-- >>> Speechify (speechifyctl setup) -->
<keybind key="W-A-d">
  <action name="Execute" command="speechifyctl dictation toggle" />
</keybind>
...
<!-- <<< Speechify -->
```

- labwc can't have a press and a release bind on the same keys, so the dictate key **toggles**: press to start, press again to stop.
- Without an `rc.xml` of your own, setup starts from `/etc/xdg/labwc/rc.xml`, or makes a new one that keeps labwc's own keys (`<default />`).
- The check is that `rc.xml` is well-formed XML. The reload is `labwc --reconfigure`.
- When you change keys in Speechify, the lines between the markers are rewritten.

**Starting with the session:** setup doesn't add this. Put `speechifyctl autostart &` in `~/.config/labwc/autostart`.

**Undo:** `speechifyctl setup --remove` takes out the lines between the markers.

**Distro notes:** ubuntu 24.04 has 0.7.1 and debian 13 has 0.8.3 (`sudo apt install labwc`). fedora 44 has 0.9.6 (`sudo dnf install labwc`). arch has 0.20.x (`sudo pacman -S labwc`).

### niri

**What's automatic:** nothing. niri has no GlobalShortcuts portal, so niri's config runs Speechify's keys.

**What to click:** **Set it up for me**, or run `speechifyctl setup`. It changes `~/.config/niri/config.kdl` (or `NIRI_CONFIG`):

- **niri 25.11 and later:** writes `~/.config/niri/speechify.kdl` and adds `include "speechify.kdl"`, under a marker comment.
- **Older niri:** puts the binds inside your `binds { }`, between `// >>> Speechify (speechifyctl setup)` and `// <<< Speechify`.

A bind looks like this:

```kdl
Super+Alt+d repeat=false { spawn "speechifyctl" "dictation" "toggle"; }
```

- niri has no key-release binds, so the dictate key **toggles**: press to start, press again to stop.
- The checker is `niri validate`. niri reloads its config when the file changes; on 25.08 and later setup also runs `niri msg action load-config-file`.

**Starting with the session:** on niri 25.11 and later, Speechify's `speechify.kdl` does it (`spawn-at-startup "speechifyctl" "autostart"`). On older niri, setup doesn't add this: put that line in `config.kdl` yourself (not needed when `niri-session` starts niri).

**Undo:** `speechifyctl setup --remove`.

**Distro notes:** fedora 44 (`sudo dnf install niri`), arch (`sudo pacman -S niri`).

### river

#### river 0.3 and river-classic

**What's automatic:** nothing. river's `init` runs `riverctl` to bind keys, so it runs Speechify's keys.

**What to click:** **Set it up for me**, or run `speechifyctl setup`. It writes `~/.config/river/speechify.sh` and adds this line to your `init`:

```sh
. "$HOME/.config/river/speechify.sh"
```

Speechify's file starts Speechify with the session (`speechifyctl autostart`) and maps each key:

```sh
riverctl map normal Super+Alt d spawn 'speechifyctl dictation start'
riverctl map -release normal Super+Alt d spawn 'speechifyctl dictation stop'
```

- Your `init` must be a shell script. If it isn't, or there is none, setup shows the lines instead.
- The checker is the shell on your `init`'s `#!` line, with `-n` (`sh`, `bash`, `dash`, `zsh`, `ksh`…). A fish `init` gets `sh "$HOME/.config/river/speechify.sh"` instead, which setup can't check: check it after the change. To apply the keys to the running river, setup runs `speechify.sh` again.

**Undo:** `speechifyctl setup --remove`.

#### river 0.4 and later

river 0.4 moved key bindings into a separate window manager that you choose. Setup doesn't change it. Bind keys in your window manager to these commands:

| Action | Command |
|---|---|
| Start dictation (hold) | `speechifyctl dictation start` on press, `speechifyctl dictation stop` on release |
| Start or stop dictation (no release binds) | `speechifyctl dictation toggle` |
| Hands-free | `speechifyctl dictation toggle` |
| Cancel | `speechifyctl dictation cancel` |
| Paste last dictation | `speechifyctl paste-last --from-key` |
| Rewrite selection | `speechifyctl rewrite --from-key` |
| Read selection | `speechifyctl read-selection --from-key` |
| Stop reading, Pause or resume | `speechifyctl tts stop --from-key`, `speechifyctl tts toggle --from-key` |
| Skip backward, Skip forward | `speechifyctl tts back --from-key`, `speechifyctl tts forward --from-key` |
| Speed up, Slow down | `speechifyctl tts faster --from-key`, `speechifyctl tts slower --from-key` |
| Screenshot and listen | `speechifyctl tts screenshot --from-key` |

`--from-key` makes Speechify answer a refusal at the pill, as for its own keys. Also run `speechifyctl autostart` once at startup. Or join [the input group](#hold-a-single-key-the-input-group).

### Other

Wayfire, dwl, river 0.4, Pantheon's Wayland session and other Wayland compositors have no GlobalShortcuts portal that Speechify can use, and `speechifyctl setup` doesn't know their configs. Two ways:

1. **The input group** (simplest): `sudo usermod -aG input $USER`, then log out and back in. Speechify then reads its keys itself, including a single Right Alt. See [the input group](#hold-a-single-key-the-input-group) for the security note.
2. **Your own key bindings:** bind keys in the compositor's config to the commands in the [river 0.4 table](#river-04-and-later). Where the compositor has no release binds, use `speechifyctl dictation toggle` for dictation.

**Starting with the session:** add `speechifyctl autostart &` to what your compositor runs at startup.

**Undo:** remove yourself from the group (`sudo gpasswd -d $USER input`, then log out and in), or delete your bindings.

An X11 window manager not listed here (openbox, awesome, bspwm, qtile, herbstluftwm, for example) works as on [Xfce](#xfce): Speechify grabs its keys from the X server. Right Alt held alone works there too. The stock configs of awesome, bspwm (sxhkd) and qtile already use Ctrl+Super+H, and herbstluftwm's does once its modifier is set to Super: there, Hands-free shows as not set, and you pick its keys on the Shortcuts page.

### Features over other apps' windows

Read in Place (Play Button on Selection), Highlights on Page, the Grammar Polish button and its hover rail are drawn over other apps' windows, so Speechify has to know where those windows are:

- **X11:** all of them. Highlights on Page also needs a compositing manager (picom, or your window manager's own compositor), for its see-through fill. i3, Openbox, bspwm and the other window managers run without one unless you start it.
- **Wayland on sway, Hyprland and KDE Plasma:** all of them with gtk4-layer-shell installed; the hover rail only on Hyprland and KDE, which say where the pointer is.
- **GNOME on Wayland and the other Wayland compositors:** none of them yet. Mutter gives apps no window positions or pointer. Dictation, Read selection and the Rewrite card work as everywhere.

Settings shows these rows greyed with the reason where they can't work, and `speechifyctl doctor` has an "Over other apps" line.

### Java apps

Java apps (Swing and JavaFX apps, JetBrains IDEs, Android Studio) are on the accessibility bus only through the Java ATK wrapper (`libatk-wrapper-java-jni` on Debian and Ubuntu, `java-atk-wrapper` on Fedora and openSUSE, `java-atk-wrapper-openjdk` from the AUR on Arch). Without it Speechify can't see their text fields: no Grammar Polish button or Read in Place there, and dictation into them is copied for a paste instead of typed, as for any field it can't check. JetBrains IDEs and Android Studio run their own Java runtime: turn the wrapper on in **Help → Edit Custom VM Options** with `-Djavax.accessibility.assistive_technologies=org.GNOME.Accessibility.AtkWrapper`, then restart the IDE. `speechifyctl doctor` has a "Java apps" line.

### Terminals: password prompts in other tabs

Speechify won't type into a terminal that's asking for a password: a `sudo`, `ssh` or `passwd` prompt, or a shell running as another user (`sudo -i`), or one behind `docker exec -it` or another relay Speechify can't see through. A toolbox or distrobox (podman) tab is read through: only a password prompt inside the container counts. Many terminals run every tab and window in one process, so Speechify can't always tell which tab you're typing in. Then a tab like that refuses dictation in all of that terminal's tabs and windows ("Dictation isn't available in secure fields"). It fails closed: it would rather refuse than type into the wrong prompt.

Where the terminal can say which tab has the focus, only that tab counts:

| Terminal | Tabs judged on their own | What it needs |
|---|---|---|
| WezTerm | yes | WezTerm installed system-wide (a package, or Nix): Speechify runs only a `wezterm` that root alone can change, and asks it on the window's own socket |
| kitty | yes, with remote control | `allow_remote_control socket-only` and `listen_on unix:${XDG_RUNTIME_DIR}/kitty-{kitty_pid}` in `kitty.conf` (a socket with a path; see below). Speechify asks over that socket |
| Konsole | yes, with one window open | nothing: Speechify asks Konsole over D-Bus; with two or more Konsole windows of one process it fails closed |
| Alacritty, foot, xterm, st, urxvt | yes, one process per window | the window's process must be known: X11, KDE, GNOME on Xorg and Hyprland say it. On sway, niri, river and labwc it's guessed, so it fails closed |
| GNOME Terminal, Ptyxis, Console, Tilix, Terminator, xfce4-terminal | no: fails closed | they don't say which tab has the focus |
| `foot --server`, single-instance kitty without remote control | no: fails closed | |
| Any terminal in Flatpak or Snap | no: fails closed | Speechify doesn't ask a sandboxed app |

For kitty, use a socket with a path in your own runtime directory, as above, never an abstract one (`unix:@kitty`). Remote control gives every program that can reach the socket full control of kitty, and your runtime directory is yours alone (mode 0700), out of a Flatpak app's reach. Any app that shares your network namespace can connect to an abstract socket, a Flatpak app with network access included, and with remote control on it could type into your shells (`kitten @ send-text`). Speechify doesn't ask over an abstract socket, nor over one whose other end isn't that kitty. Speechify's request carries no password, so `socket-only` answers it without asking you: kitty shows its "allow remote control?" prompt only for a request that carries a password while `remote_control_password` isn't set.

A password prompt itself (`sudo` asking, `ssh` asking for a passphrase, `passwd`) refuses in any tab, whatever the terminal says. So does anything running inside the focused tab, such as vim's `:terminal`, `screen` or `script`, because your keys reach it too. Prompts inside tmux or screen, or on another machine over `ssh`, aren't seen at all.

## Coming later

Planned after this release, with no dates yet:

- **Fixes in 1.0.x:** working shortcuts on Kubuntu 24.04 (KDE Plasma 5.27), typing fixes on COSMIC, and a faster finish to each dictation on KDE Plasma and GNOME.
- **More ways to install:** packages in the AUR and on the Snap Store.

## Reporting issues

Report problems with Speechify for Linux as [issues](https://github.com/SpeechifyInc/speechify-linux-releases/issues/new/choose) here. The app opens the form for you with your version and setup filled in: Settings › Help & About › Report an issue on GitHub, the tray's Report a Problem, or `speechifyctl diagnostics report` in a terminal.

- **Issues are public.** Don't paste what you dictated, your email address, your account ID or any token.
- **Diagnostics:** attach the zip from Report a problem › Save diagnostics (or `speechifyctl diagnostics save --for-issue`). It has your logs and setup but not your dictations. Check it before you attach it.
- **Billing, subscription and account problems** go to [support@speechify.com](mailto:support@speechify.com), not here.
