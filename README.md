# phone

A small Bash CLI for transferring files between an Android phone and a Mac over USB, using Android Debug Bridge (`adb`). It does not use Wi-Fi, Bluetooth, or cloud storage.

## Requirements

- macOS or another Unix-like system
- Bash
- Android SDK Platform Tools (`adb`)
- USB debugging enabled on the Android phone

Install the script somewhere on your `PATH`, for example:

```sh
install -m 755 phone "$HOME/.local/bin/phone"
```

## Usage

```text
phone setup
phone status
phone ls [dir]
phone find <pattern> [dir]
phone pull <phone-path> [mac-dest]
phone push <mac-file> [phone-dest]
phone photos [count] [mac-dest]
phone screenshots [count] [mac-dest]
phone space
```

Relative phone paths are rooted at `/sdcard`. Connect the phone by USB, unlock it, and authorize USB debugging when prompted.

## Safety

The script transfers files only when explicitly invoked. Review paths before using `pull` or `push`, especially when operating on whole directories.
