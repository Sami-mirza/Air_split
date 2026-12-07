# Airsplit

Airsplit is a Linux desktop application for routing audio to multiple Bluetooth
headsets. Sharing is active only while enabled in the app; Airsplit does not
change the system-wide default audio output.

## Downloads

### Linux x86_64 - Available

[Download Airsplit-x86_64.AppImage](https://raw.githubusercontent.com/Sami-mirza/Air_split/main/Airsplit-x86_64.AppImage)

This is the current Linux build. Use it on x86_64 systems only.

### Linux ARM64 (aarch64) - In progress

The ARM64 build is being prepared separately. It will be published in this
repository after it has been built and tested. Do not use the x86_64 AppImage
on ARM64 devices.

### Windows - Planned

A Windows build is planned. It is not available yet.

Versioned downloads will be attached to GitHub Releases when published.

## Install and launch

You can download the file using the link above, or copy and run these commands
in a terminal:

```bash
curl --fail --location \
  --output Airsplit-x86_64.AppImage \
  https://raw.githubusercontent.com/Sami-mirza/Air_split/main/Airsplit-x86_64.AppImage
chmod +x Airsplit-x86_64.AppImage
./Airsplit-x86_64.AppImage
```

If the AppImage reports a FUSE error, try its extraction fallback:

```bash
./Airsplit-x86_64.AppImage --appimage-extract-and-run
```

## System requirements

The AppImage bundles some graphical libraries, but it is not a fully
standalone audio or Bluetooth stack. The host system must provide:

- 64-bit x86 Linux, a graphical desktop session, and a compatible system C
  library.
- A running PipeWire audio service managed by WirePlumber.
- PipeWire tools: `pw-dump`, `pw-link`, `pw-loopback`, and `pw-metadata`.
- The WirePlumber command `wpctl`.
- BlueZ, its `bluetoothctl` command, a working Bluetooth adapter and driver,
  and access to the system D-Bus.

## Install required system packages

Install the packages for your distribution if Airsplit reports missing
commands:

| Distribution | Install command |
| --- | --- |
| Debian / Ubuntu | `sudo apt update && sudo apt install pipewire pipewire-bin wireplumber bluez` |
| Fedora | `sudo dnf install pipewire pipewire-utils wireplumber bluez` |
| Arch Linux | `sudo pacman -S pipewire wireplumber bluez bluez-utils` |
| openSUSE | `sudo zypper install pipewire pipewire-tools wireplumber bluez` |
| Alpine Linux (as root) | `apk add pipewire pipewire-tools wireplumber bluez` |

Most desktop environments start PipeWire and WirePlumber for you. If you use
systemd and the services are not running, start Bluetooth and the user audio
services with:

```bash
sudo systemctl enable --now bluetooth
systemctl --user enable --now pipewire pipewire-pulse wireplumber
```

On Alpine/OpenRC, start Bluetooth with:

```bash
rc-update add bluetooth default
rc-service bluetooth start
```

Start PipeWire and WirePlumber through your desktop session or distribution's
service manager.

## Check dependencies

Check that Airsplit's required tools are installed and available on `PATH`:

```bash
for tool in pw-dump pw-link pw-loopback pw-metadata wpctl bluetoothctl; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf 'OK      %s: %s\n' "$tool" "$(command -v "$tool")"
    else
        printf 'MISSING %s\n' "$tool"
    fi
done
```

On systemd systems, check that the services are active:

```bash
systemctl --user is-active pipewire wireplumber
systemctl is-active bluetooth
```

If a command is missing, install the packages above and restart Airsplit. If a
service is inactive or Airsplit cannot connect to PipeWire or BlueZ, start it
with your distribution's service manager and try again.

## License

The original Airsplit work is proprietary. The accompanying [LICENSE](LICENSE)
permits downloading, installing, and running an unmodified copy, but does not
permit copying, modifying, or redistributing Airsplit without written
permission. Third-party components remain under their respective licenses.
