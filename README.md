# Airsplit

Airsplit is a Linux desktop application for routing audio to multiple Bluetooth
headsets. Sharing is active only while enabled in the app; Airsplit does not
change the system-wide default audio output.

## Downloads

### Linux x86_64 - Available

[Download Airsplit-x86_64.AppImage](https://raw.githubusercontent.com/Sami-mirza/Air_split/main/Airsplit-x86_64.AppImage)

This is the current Linux build. Use it on x86_64 systems only.

### Linux ARM64 (aarch64) - Preview; not runtime-tested

[Download Airsplit-aarch64.AppImage](https://raw.githubusercontent.com/Sami-mirza/Air_split/main/Airsplit-aarch64.AppImage)

This preview is provided for ARM64 users to try, but has not been runtime-tested
on ARM64 hardware. Audio routing and Bluetooth headset support are not yet
verified on this architecture. Use it at your own discretion, and do not use
the x86_64 AppImage on ARM64 devices.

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

For the ARM64 preview, use an ARM64 Linux device and these commands:

```bash
curl --fail --location \
  --output Airsplit-aarch64.AppImage \
  https://raw.githubusercontent.com/Sami-mirza/Air_split/main/Airsplit-aarch64.AppImage
chmod +x Airsplit-aarch64.AppImage
./Airsplit-aarch64.AppImage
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

## Publish a GitHub Release

Publish a versioned release from this repository's **Releases** page:

1. Test each AppImage on a Linux machine with the matching CPU architecture.
   Confirm it launches, can route audio to two paired and connected Bluetooth
   headsets, and stops sharing when disabled. An architecture that has not
   passed this test should remain marked as in progress, not as an available
   download.
2. Check the asset architecture and make it executable:

   ```bash
   file Airsplit-x86_64.AppImage
   chmod +x Airsplit-x86_64.AppImage
   ```

   For an ARM64 release, check `Airsplit-aarch64.AppImage` on an ARM64 host as
   well. Do not treat an architecture label or a successful download as a
   runtime test.
3. Generate checksums for the exact files being released:

   ```bash
   sha256sum Airsplit-x86_64.AppImage > SHA256SUMS
   ```

   Include the ARM64 filename in that command only when that build is included
   in the release.
4. Create a tag such as `v1.0.0` for the tested commit. Create a GitHub Release
   for that tag and attach the tested AppImage file or files and `SHA256SUMS`.
   Include the supported architecture and system requirements in the release
   notes, then publish the release.
5. Verify the published assets and checksums from the release page, and update
   the Downloads section above to reflect only the architectures included in
   the release. A stable download URL for a release asset has this form:

   `https://github.com/Sami-mirza/Air_split/releases/latest/download/Airsplit-x86_64.AppImage`

The current [LICENSE](LICENSE) restricts redistribution by others. Before
publishing, ensure you hold the rights to distribute the application and that
the bundled third-party components' license and notice requirements are met.

## License

The original Airsplit work is proprietary. The accompanying [LICENSE](LICENSE)
permits downloading, installing, and running an unmodified copy, but does not
permit copying, modifying, or redistributing Airsplit without written
permission. Third-party components remain under their respective licenses.
