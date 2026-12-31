# Nuttall Vocoder App

A real-time vocoder for Linux. Sing or speak into a microphone and a musical
tone sings your words. Choose the tone, pick notes and chords, play the
on-screen keyboard (your computer keys work too), add reverb and other effects,
and record the result.

Copyright © 2026 G.A. Nuttall · Vancouver Gazette Heavy Industries

## Download

Get the latest build from the **[Releases](../../releases)** page:

- **NuttallVocoderApp-…-prealpha.flatpak** — the ready-to-run app (64-bit Intel/AMD Linux).
- **vocoder-…-prealpha.zip** — the full source code.

## Install

**For full step-by-step instructions — installing, updating, running from
the source, and troubleshooting — see [INSTALL.md](INSTALL.md).** A quick start
follows.

### The Flatpak

You need Flatpak and the KDE 6.8 runtime. If you don't already have the runtime,
add Flathub once:

```
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Then install and run the app (change the filename to match the one you
downloaded):

```
flatpak install --user -y NuttallVocoderApp-0.0.101-prealpha.flatpak
flatpak run org.vancouvergazette.NuttallVocoderApp
```

Notes:
- Built for 64-bit Intel/AMD Linux (x86_64).
- Use headphones — speakers feed back into the microphone.

## Want to modify it or build your own version?

See **[CONTRIBUTING.md](CONTRIBUTING.md)** — how to edit the code, test it, and
build a new Flatpak.

## Or run from the source

Unzip the source, then:

```
./install.sh          # one-time setup (needs Python 3)
./run_vocoder.sh      # start the app
```

## Licence

Free to use, change and share — **not for sale**. Licensed under the Apache
License 2.0 with the Commons Clause. This is a *source-available* licence, not
an open-source one (because selling is not permitted). See **LICENSE**.

This app bundles other open-source components (Qt/PySide6, PortAudio, NumPy,
SciPy, Python). They remain under their own licences — see
**THIRD_PARTY_LICENSES.md**.
