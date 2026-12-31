# Changing the code and building your own versions

This guide is for anyone who wants to **modify Nuttall Vocoder App** — fix
something, or add a feature — and build a new version from it. The licence lets
you change and share it (but not sell it; see `LICENSE`).

The full source is in `vocoder-<version>.zip` on the **Releases** page. Replace
`<version>` with the version you downloaded (for example `0.0.101-prealpha`).

---

## What's inside the source

- `nuttall_vocoder/` — the application code (one file per part of the program).
- `main.py` — the program's starting point.
- `tests/` — automatic tests.
- `install.sh` — one-time setup (makes a local Python environment).
- `check.sh` — runs the code checks and tests.
- `run_vocoder.sh` — starts the app.
- `make_flatpak.sh` — builds the app into a single `.flatpak` file.
- `docs/Build Your Own Vocoder App` — a step-by-step walkthrough of how the app
  was built, feature by feature.
- `README.md`, `CHANGELOG.md`, `HANDOVER.md` — overview, history of changes, and
  developer notes.

---

## Set up to develop (needs Python 3.10 or newer)

Unzip the source, then from inside the folder:

```
./install.sh        # one time: creates a local environment and installs
                    # everything the app needs (PySide6, NumPy, SciPy, etc.)
```

---

## The edit → check → run loop

1. **Edit** the files under `nuttall_vocoder/`.
2. **Check** your changes — this runs the style checks and the test suite, and
   should stay all-green:
   ```
   ./check.sh
   ```
3. **Try it**:
   ```
   ./run_vocoder.sh
   ```

Add or update tests in `tests/` as you change behaviour. (The tests that open a
real window need PySide6, which `install.sh` provides.)

---

## Give your version a number

The version lives in **one place**: `nuttall_vocoder/version.py`. Change it
there and the window title, the About box, and the documents all follow.

---

## Build a new Flatpak

```
./make_flatpak.sh
```

This compiles the code and wraps it into a single `NuttallVocoderApp-<version>.flatpak`
file; the script prints where it put the file when it finishes.

It needs, on a 64-bit Intel/AMD Linux machine:
- **Flatpak**, with the KDE Platform and SDK 6.8 runtimes (from Flathub).
- A C compiler (**gcc**) and **patchelf**.
- **Nuitka**, which the script installs into the local environment for you.

The build runs in a temporary folder, so it won't clutter your source.

---

## Where to learn how it works

- `docs/Build Your Own Vocoder App` — the clearest place to start: it walks
  through every feature in order.
- `HANDOVER.md` — concise notes on how each part is wired together.
- `CHANGELOG.md` — what changed in each version.

---

## Licence reminder

Keep the short licence notice at the top of each code file. Anything you build
from this can be shared freely but **not sold** (Apache License 2.0 with the
Commons Clause). See `LICENSE`.
