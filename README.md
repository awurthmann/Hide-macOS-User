# Hide-macOS-User

A bash script that hides a local macOS user from the login screen and System Preferences, and moves their home directory from `/Users/<username>` to `/var/<username>`.

## Background

When doing IT work for friends/family or running a non-admin day-to-day account alongside a separate admin account, it's cleaner to hide the admin or service account from the login screen and System Preferences. This script handles the hiding and home directory relocation in one step.

> **Note:** Hidden users are still shown on the initial FileVault login screen. This script only hides them from the post-FileVault login screen and System Preferences.

## Usage

```bash
sudo bash Hide-macOS-User.sh <username>
```

The script will display a summary of changes and prompt for confirmation before making any modifications.

## What It Does

- Adds the user to the `HiddenUsersList` in macOS login window preferences
- Sets `IsHidden 1` on the user record via `dscl`
- Removes the user's Public Folder share point (if present)
- Updates the user's `NFSHomeDirectory` to `/var/<username>` and moves the directory

## Requirements

- macOS (tested on macOS Sierra 10.12+)
- Must be run with `sudo` / root privileges

## Legal

This code comes with ABSOLUTELY NO WARRANTY. Released into the public domain — free to copy, modify, publish, use, or distribute for any purpose.
