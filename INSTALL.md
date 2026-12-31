# Installing and running Nuttall Vocoder App

Nuttall Vocoder App is a real-time vocoder for **64-bit Intel/AMD Linux
(x86_64)**. There are two ways to run it: the **Flatpak** (easiest — a
ready-to-run package) or from the **source code**. Both are explained below,
followed by troubleshooting tips.

Throughout, replace `<version>` with the version of the file you downloaded
(for example `0.0.101-prealpha`).

---

## 1. Install the Flatpak (recommended)

You need **Flatpak** installed on your system. Most Linux distributions include
it or offer it in their software manager; if not, see https://flatpak.org/setup .

1. Download `NuttallVocoderApp-<version>.flatpak` from the **Releases** page.
2. Install it for your user account:

   ```
   flatpak install --user -y NuttallVocoderApp-<version>.flatpak
   ```

   If it reports that it needs a runtime it cannot find, add the Flathub
   source once and then run the install command again:

   ```
   flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   ```

   (The first install may download a few hundred megabytes of shared runtime.
   This happens only once.)

3. Run it:

   ```
   flatpak run org.vancouvergazette.NuttallVocoderApp
   ```

**Tip:** use headphones. With a laptop's built-in microphone and speakers, the
sound can feed back into the mic and howl.

---

## 2. Update or reinstall (a newer build)

To replace an installed copy with a newer `.flatpak`, use `--reinstall`:

```
flatpak install --user -y --reinstall NuttallVocoderApp-<version>.flatpak
```

Why `--reinstall`? Every build shares the same internal name, so a plain
install may say "already installed" and do nothing. `--reinstall` forces the
new build in cleanly.

---

## 3. Uninstall

```
flatpak uninstall --user -y org.vancouvergazette.NuttallVocoderApp
```

---

## 4. Run from the source code instead

For people who would rather run the Python source directly. You need
**Python 3.10 or newer**.

1. Download `vocoder-<version>.zip` from the **Releases** page and unzip it:

   ```
   unzip vocoder-<version>.zip -d nuttall-vocoder
   cd nuttall-vocoder
   ```

2. One-time setup (creates a local Python environment and installs what it
   needs):

   ```
   ./install.sh
   ```

3. (Optional) run the automatic checks:

   ```
   ./check.sh
   ```

4. Start the app:

   ```
   ./run_vocoder.sh
   ```

**If it reports that the PortAudio sound library is missing**, install it with
your distribution's package manager, for example:

```
Debian / Ubuntu / Mint:   sudo apt install libportaudio2
Fedora:                   sudo dnf install portaudio
Arch:                     sudo pacman -S portaudio
```

---

## 5. If the Flatpak doesn't work

- **The icon doesn't appear in your applications menu right after installing.**
  This is normal on some desktops (GNOME in particular): the menu doesn't
  refresh until the next login. Log out and back in, or just run it from a
  terminal:
  ```
  flatpak run org.vancouvergazette.NuttallVocoderApp
  ```

- **It won't start, or prints an error.** Run it from a terminal (command
  above) so you can read the message. To see what's installed:
  ```
  flatpak list --app
  ```

- **Double-clicking the `.flatpak` in a file manager does nothing, or won't
  replace an older copy.** Install from the terminal instead, using
  `--reinstall` (section 2). Graphical "software stores" don't always handle a
  downloaded `.flatpak` file — or updates to one — cleanly.

- **"runtime ... not found" during install.** Add the Flathub source
  (section 1) and run the install again.

- **No sound, or a constant hum.** Use headphones (speakers feed back into the
  microphone). In the app, click **Calibrate noise gate**, or raise the
  **Noise gate** slider. If you have no external audio interface, make sure
  **INTERFACE** is switched off.

- **The window is too big, or has scroll bars.** It tries to fit your screen
  automatically, but you can also choose a size under **View → Window size**
  (90%, 80%, and so on).

- **Crackling or drop-outs on a slower computer.** Lower **Bands**, and raise
  the **Buffer size** in the **Audio** menu.

---

## Licence

Free to use, change and share — **not for sale** (Apache License 2.0 with the
Commons Clause). See `LICENSE`. This app bundles other open-source components;
see `THIRD_PARTY_LICENSES.md`.
