# MotherSys Smooth Scroll R1 — evaluated preset

Independent configuration companion for **[Smooth Scroll Linux](https://github.com/Wayne6530/smooth-scroll-linux)** by **Wayne6530**, upstream copyright (c) 2025 Wayne6530, MIT. This package is not the daemon or KWin effect and claims no authorship of them. It contains a modified version of the upstream TOML, five tuned parameter values and original integration notes. No binary or upstream executable code is shipped. AI assisted configuration evaluation and documentation.

**R1 — operator-approved configuration preset (26 December 2026).**

## What it does

The upstream daemon adds decaying wheel momentum and the optional KWin effect controls per-window profiles. The preset was accepted for daily use by its operator. The interaction is macOS-inspired; no Apple affiliation. This preset can be used without Konsole Fluid. Fluid is a separate patch that makes sub-line motion visible in terminal history; it does not generate momentum.

Exact upstream revision: [714575f4ad5ee33b052689fc4d89f964f609c37e](https://github.com/Wayne6530/smooth-scroll-linux/tree/714575f4ad5ee33b052689fc4d89f964f609c37e). The original MIT license and copyright are preserved in UPSTREAM-MIT.txt. See PRESET.md for the five changes, LICENSE.md for scope, and RELEASE-AUDIT.md for checks.

## Test and use

Read the upstream installation and KDE extension instructions at the pinned revision. For an Arch-based test desktop, review the PKGBUILDs for the daemon and KWin effect and confirm that they use the pinned commit (the historical test used r134.714575f-1). Build the effect against the installed KWin version. Do not assume a current package has the same version.

Only on a separate test desktop, back up `/etc/smooth-scroll/smooth-scroll.toml`, record the daemon's enabled/running state and KWin effect preference, and install the upstream software using its own distribution-specific instructions. Then copy the supplied TOML to that path with administrative privileges and restart `smooth-scroll.service`; enable the optional effect only if desired. Input services can affect the whole desktop: keep a way to restore the prior configuration and do not test while doing critical work. This package performs no installation automatically.

To undo a preset-only change, restore the saved TOML, restart the daemon and restore the effect preference. For a fresh install, follow upstream removal instructions and restore previous service state.

## Controls

Scroll Lock toggles direct scrolling. Either Shift brakes; either Ctrl or Super bypasses processing. Use direct mode for Blender and Unreal viewport zoom, or select the Compatibility profile (wheel_passthrough=true) for the application. Check the selected profile after focus changes. Adjust a copy of the preset one value at a time; the supplied file represents the accepted values.

Verify extracted files with `sha256sum -c SHA256SUMS`.

---
Original project prose: CC BY 4.0 (MotherSys contributors, 2026), to the extent rights are held. Third-party material retains its own terms. See LICENSE.md.
