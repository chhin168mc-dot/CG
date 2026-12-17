# NokorLauncher data backup and restore

This guide documents the safe migration path while the Android application ID changes from
`dev.horizon.android.dev` to `vvc.nokorlauncher.mc`.

## Important Android behavior

Android treats a different application ID as a different app. The new app cannot read the old
app's private files automatically. Installing an APK with the same application ID and signing
certificate as an existing installation is an in-place update and normally preserves app data.
Installing under the new ID requires an explicit export/import migration.

## Before installing the new package

1. Open the old launcher and return to the launcher menu (do not copy a world while it is open).
2. Use Android's Files app or another SAF-capable file manager and open the old launcher's
   document provider.
3. Copy the complete **Worlds** folder to a user-owned folder outside Android/data, such as
   Documents/NokorLauncher-Backup/Worlds.
4. Copy the exposed configuration files from the **Configuration** folder:
   - `options.txt`
   - `horizon-graphics.txt`
   - `horizon-touch.json`
   - `horizon-keypad.json`
   - `android-launcher.json` (profile selection only)
5. Keep the backup until the new launcher has opened every world successfully.

## Restore into NokorLauncher

1. Install and open NokorLauncher once, then exit it fully.
2. In Android Files, open the new NokorLauncher's document provider.
3. Copy the saved world folders into **Worlds**.
4. Copy the listed configuration files into **Configuration**, replacing only the matching
   launcher configuration files.
5. Start NokorLauncher and verify the worlds, controls, graphics and selected profile.

## What is intentionally not copied

Account credentials, session tokens, private logs and other secret files are not exposed by the
document provider. Sign in again inside NokorLauncher instead of copying credential files.

## Update policy

For future releases, keep `applicationId = vvc.nokorlauncher.mc` and use the same release
signing key. That allows Android to install updates over the existing NokorLauncher app without
clearing its private data. Never change the application ID or signing key for an ordinary update.

## Current implementation notes

The Android document provider already exposes the allowlisted Worlds and Configuration folders.
It blocks world/configuration access while the game is active. The folder-copy bridge reports
progress and supports cancellation. This is a user-driven SAF migration, not an automatic
cross-package data transfer.
