# HELIOS

**Planning, portfolio, and reporting for teams.**

HELIOS is a desktop workspace for running projects end to end: a planning
dashboard with due-date heatmaps and risk tracking, a kanban board, portfolio
views, team directory, meeting notes, and a Report Studio that turns any set
of projects into a polished PowerPoint deck — native editable charts, image
exhibits, and speaker notes included.

This repository is the **distribution home** for HELIOS desktop releases.

## Download

Grab the latest release from the [Releases page](../../releases/latest):

| Artifact | Use it when |
| --- | --- |
| `HELIOS_x.y.z_x64-setup.exe` | You want a normal installed app (per-user install, no admin rights needed) |
| `HELIOS-x.y.z-portable.zip` | You want a run-anywhere copy — unzip and launch `helios.exe` |

## Auto-updates

Installed copies check this repository for new releases and update themselves
in place — install once and you stay current. Portable copies can be refreshed
by downloading the newest zip.

## Requirements

- Windows 10/11, x64
- Microsoft Edge WebView2 Runtime (preinstalled on Windows 11; on Windows 10
  it is typically already present via Edge — otherwise install it from
  Microsoft's [WebView2 page](https://developer.microsoft.com/microsoft-edge/webview2/))

## Verify a download

Each release includes SHA-256 checksums in its notes. Update packages are
additionally signed; the app verifies signatures before applying an update.
