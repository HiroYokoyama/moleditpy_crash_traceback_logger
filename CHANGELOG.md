# Changelog

## 1.0.1 — 2026-12-16

- `PLUGIN_SUPPORTED_PYTHON_VERSION` is now `">=3.9"` (was `">=3.9, <3.15"`): the plugin no longer declares an upper Python bound, so the Plugin Installer stops warning on Python 3.15 and later. Metadata only; no code or behaviour changes.

## 1.0.0 — 2026-11-14

- First stable release; no change in behaviour since 0.1.0.

## 0.1.0 — 2026-10-21

- Publish the local crash diagnostic as **Crash Traceback Logger**.
- Record crash-time Python tracebacks in `~/.moleditpy/faulthandler.log`.
- Create the log directory, append session metadata and retain a descriptor
  through interpreter shutdown.
- Preserve pre-existing fault handlers and report initialization failures.
- Document installation, disabling, log privacy and diagnostic limits.
- Test lifecycle behavior and real traceback/fatal-abort output in subprocesses.
