# Arch Linux ARM on the ASUS Chromebook CM1406

Install Arch Linux ARM on a USB stick and boot it on the ASUS Chromebook CM1406. The installer runs from ChromeOS; no SSH or second computer is needed.

**Version:** 1.70  
**Device:** `google,tarkin` / MediaTek MT8189 / Mali-G57

ChromeOS stays on the internal storage. The installer does change the firmware flags that allow USB boot with Developer Mode keys. Those flags remain set after installation. Remove the USB stick to boot ChromeOS.

## Hardware status

Tested on a CM1406:

- USB boot in Developer Mode
- Built-in display, keyboard and touchpad
- MT7925 Wi-Fi and `pacman`
- Hyprland on the Mali-G57
- niri with Vitrum Plus, configured on an existing stick
- Firefox on the GPU through `gpuapp`
- Speakers and Bluetooth audio
- Smooth mode on the tested desktop setup

Known limitations and items without a recorded hardware test:

- Hardware video decoding is not available; video uses the CPU.
- Suspend is disabled. The idle lock turns off the display only.
- GDM goes black on the first key press. It is disabled by default.
- XFCE with SDDM is experimental.
- Touchscreen, microphone input and headphone-jack switching are not confirmed.
- The full clean-install first boot, `tarkin-desktop` on a fresh stick and a fresh niri installation are not recorded as tested in the project notes. Existing configured sticks have booted successfully.
- Automated tests use mocks. They do not replace a hardware test.

## Requirements

- ASUS Chromebook CM1406 in Developer Mode
- USB stick or USB SSD with at least 8 GB; all data on it will be erased
- Wi-Fi connection; a phone hotspot works

Use a device you own. A managed Chromebook may block Developer Mode.

## Install

1. Download the v1.70 source ZIP from the [GitHub release](https://github.com/codebutnotnerd/boot-arch-linux-on-CM1406-asus-without-using-ssh/releases/tag/v1.70) into ChromeOS Downloads.
2. Open crosh with `Ctrl+Alt+T`, enter `shell`, then unpack the ZIP:

   ```sh
   cd /var/tmp
   bsdtar -xf ~/MyFiles/Downloads/<repository-zip-name>.zip
   ls
   ```

3. Plug in the USB stick. Open VT2 with `Ctrl+Alt+Refresh`, log in as `chronos`, then run the installer from the extracted directory:

   ```sh
   cd /var/tmp/<extracted-folder>
   sudo bash install.sh
   ```

4. Check the target device shown by the installer. Type its device path again to confirm before it is erased. The installer refuses the internal disk.
5. Reboot with the USB stick connected. At the ChromeOS verification screen, press `Ctrl+U` or choose **Boot from external disk**.

The installer downloads the Arch Linux ARM root filesystem, writes the stick and asks for a password for `alarm`. An interrupted installation can be resumed by running the same command again.

The first boot installs the GPU stack, audio support and Hyprland files. It needs Wi-Fi and can take 20–60 minutes. The system then restarts to a terminal. Choose a desktop as `alarm`, without `sudo`:

```sh
tarkin-desktop
```

Choose niri + Vitrum Plus, Hyprland or no desktop. You can run the chooser again later to change the next boot. To start without a desktop:

```sh
tarkin-desktop --none
```

To preselect a desktop during installation, use `--wm niri` or `--wm hyprland`:

```sh
sudo bash install.sh --wm niri
```

VT2 uses QWERTY. The USB system defaults to the French layout. Unless you pass `--keymap us`, the installer restricts the password to characters on matching QWERTY/AZERTY keys: `b c d e f g h i j k l n o p r s t u v x`. Passwords must be at least 8 characters and must not contain `alarm`.

Other installer options:

```sh
sudo bash install.sh --help
sudo bash install.sh --dry-run
sudo bash install.sh --wifi-ssid "Network name"
```

## Desktop controls

Hyprland: `Super+Enter` opens a terminal, `Super+D` opens the app menu, `Super+E` opens files, `Super+Q` closes a window and `Super+L` locks the screen.

Both desktops: `F6`/`F7` change brightness, `F8` controls the keyboard backlight and `F13`/`F14` change volume. In niri, `Super+Shift+S` selects a screenshot region and saves it to `~/Pictures/Screenshots` as well as the clipboard.

Use `tarkin-desktop --status` to see the selected desktop. Use `tarkin-desktop --hyprland` or `tarkin-desktop --niri` to switch. `tarkin-desktop --undo-niri` removes the niri and Vitrum Plus setup and returns to the terminal; installed packages are left in place.

## GPU applications

The desktop uses the Mali-G57. Other applications use CPU rendering unless launched with `gpuapp`.

Install the optional launcher as `alarm`, without `sudo`:

```sh
bash ~/install-gpuapp.sh
gpuapp --check
gpuapp firefox
```

Close the regular Firefox before starting `gpuapp firefox`. The launcher uses Mesa Zink with the ChromeOS Vulkan driver. It supports Wayland applications; X11 applications fail, Chromium and Electron fall back to the CPU, and Qt Quick applications can crash under Zink. Video decoding remains on the CPU.

The four-image Vulkan WSI change addresses a Firefox freeze under niri. The manual change was tested on the CM1406; the updated installer and removal path have not been fully verified on a fresh stick.

To remove the launcher files:

```sh
bash ~/install-gpuapp.sh --remove
```

## Smooth mode

Smooth mode is optional and off by default. It raises the GPU minimum frequency from 390 MHz to 526 MHz when supported and keeps the compositor on the fast CPU cores. It uses more power and remains enabled after reboot.

```sh
sudo tarkin-smooth on
tarkin-smooth status
sudo tarkin-smooth off
```

## Updates and diagnostics

Update packages while keeping the ChromeOS kernel packages back:

```sh
sudo tarkin-update
```

Create a diagnostic report:

```sh
sudo tarkin-diag
```

The report is written to `~/tarkin-diag-<date>.txt`. Review it before sharing. Wi-Fi names, passwords and MAC addresses are masked. Do not publish serial numbers, HWIDs, partition UUIDs, Wi-Fi credentials or GitHub tokens.

For audio testing, run `tarkin-audio-test` as `alarm` and review its summary.

## Troubleshooting

| Problem | Action |
|---|---|
| ChromeOS boots instead of the USB stick | In VT2, run `sudo bash scripts/repair-boot.sh` from the extracted release folder. |
| Black screen or stuck on the logo | Boot ChromeOS, open VT2 and run `sudo bash scripts/check-usb.sh`. |
| Installer cannot find the USB stick | Reconnect it, wait a few seconds and try another port without a hub. |
| Installer says the stick is in use | Close the listed processes or unmount the listed filesystem, then retry. |
| First-boot setup stops | Read `tail -n 40 /var/log/tarkin-firstboot.log` and the reason in `/var/lib/tarkin/firstboot.reason`. |
| `No usable libmali` | Run `bash ~/install-hyprland.sh --mali-source /path/to/libmali.so --no-autostart`. |
| IP addresses work but domain names do not | Run `sudo tarkin-dns --keep`, then `sudo tarkin-diag` if needed. |

More detail is in [docs/REFERENCE.md](docs/REFERENCE.md). Recovery steps are in [docs/DISPLAY-RECOVERY.md](docs/DISPLAY-RECOVERY.md).

## Credits and license

### Project credits

The GPU probes, EGL shim and Vulkan WSI patch are based on [zoan37's Lenovo Slim 3 Chromebook project](https://github.com/zoan37/lenovo-slim3-chromebook-omarchy).

The WSI layer is by Arm Limited and contributors.

Vitrum Plus includes widgets from [MacShell-niri](https://github.com/frithTK/MacShell-niri) and the [Open Runde font](https://github.com/lauridskern/open-runde).

### License

Original code authored and owned solely by **codebutnotnerd** is licensed under the **PolyForm Noncommercial License 1.0.0**, together with the additional attribution requirements specified in the `LICENSE` file.

The license permits:

- Personal and other non-commercial use.
- Studying and inspecting the source code.
- Modifying and adapting the covered code.
- Redistributing original or modified versions for non-commercial purposes.

Commercial use is not permitted under this license. This includes selling the software, selling modified versions, paid distribution and commercial monetization without separate permission from the relevant copyright holder.

### Mandatory attribution

Any redistribution of code covered by this license, including modified versions, must:

1. Preserve the original copyright notices.
2. Include the complete `LICENSE` file.
3. Credit **codebutnotnerd** as the original author in a visible section of the redistributed project's `README.md`.
4. Clearly identify modifications and their authors.
5. Preserve the applicable upstream and third-party copyright and license notices.

The following attribution must be retained:

> This project is based on original work by codebutnotnerd. The original project and its authors must be credited. This version contains modifications made by [MODIFIER NAME].

Required Notice: Copyright (c) 2026 codebutnotnerd

The PolyForm Noncommercial License does not automatically relicense contributions owned by other authors.

### Upstream and third-party licenses

Code originating from [zoan37's Lenovo Slim 3 Chromebook project](https://github.com/zoan37/lenovo-slim3-chromebook-omarchy) retains its applicable upstream license and copyright notices, including the MIT license where applicable.

Other third-party components, including Arch Linux ARM, the Linux kernel, cage, foot, seatd, wpa_supplicant, ChromeOS vboot tools and firmware blobs, remain subject to their respective licenses.

In particular:

- **MacShell-niri:** MIT License, Copyright (c) 2026 Rickky.
- **Open Runde font:** SIL Open Font License 1.1.
- **Arm Limited WSI code:** applicable upstream license and notices.

This project contains code under multiple licenses. The PolyForm Noncommercial terms and additional attribution requirements apply only to code that the relevant copyright holder has the right to license under those terms.

Earlier versions distributed under MIT remain subject to the permissions granted with those releases.

See the [`LICENSE`](LICENSE) file for the complete applicable terms.

Official PolyForm license text: https://polyformproject.org/licenses/noncommercial/1.0.0
