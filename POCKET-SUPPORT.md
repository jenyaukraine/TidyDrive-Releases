# TidyDrive Pocket — Support

TidyDrive Pocket controls a compatible local TidyDrive service over Wi-Fi. A compatible Rock connects to the target computer by a USB device/OTG data cable. The phone itself does not emulate a USB flash drive. Board, USB port, kernel, cable and target firmware compatibility all matter.

## Connect and import

1. Start TidyDrive service 1.3 or later on the device or image-factory worker. Read its address and access key locally.
2. Enter that address and key in the app. On iOS allow Local Network access.
3. Add your own file from the system picker or a direct HTTP/HTTPS URL. Wait for transfer and checksum verification.
4. During phone uploads keep the app open. Background upload and automatic resume are not supported. Select the file again after an interruption.

## Flash & Run: installed Windows disk

Select a supported official Windows x64 ISO and choose “ISO → установленная Windows”. Select an edition from actual WIM/ESD metadata and a disk size. Conversion requires a configured Linux or Ubuntu/WSL QEMU/WinPE worker and sufficient free disk space and RAM.

After verification, the result is a complete installed GPT/UEFI disk compressed as RAW.GZ. Open its sharing action and download both the disk and the matching .manifest.json sidecar into one folder on a large drive. Import the RAW.GZ into the separate desktop flasher, verify the selected target disk and use disk restoration. Existing target disk contents will be replaced by that separate restore action. First Windows boot runs OOBE.

A 64 GiB image needs a target with at least 68,719,476,736 bytes. A drive marketed as 64 GB can be too small. The complete disk is streamed, not loaded entirely into RAM. Keep the original official ISO and enough space for temporary worker files. The default VM recipe reserves two disk sizes plus 2 GiB and needs at least 5 GiB available RAM.

The verified sample is Windows 11 Pro x64 in a disk-only VM. Physical Rock/target boot is a separate compatibility check. Windows 2003/XP, ARM and arbitrary OEM installers are not supported by this conversion recipe.

## USB DVD and raw media

The separate “Загрузить ISO как DVD” action attaches an installer or recovery ISO to a configured USB gadget. Confirm that the previous image is no longer being read, attach the ISO, and choose the Rock USB DVD in the target boot menu. The vendor installer chooses the target disk. Eject only after reading finishes.

Generic raw USB media is exposed read-only; an OS that needs a writable boot disk may not run. UEFI, Legacy BIOS, Secure Boot, architecture, drivers and vendor licensing still apply. No operating-system media, licenses, activation service or requirements bypass is included.

## Contact

Report issues at https://github.com/jenyaukraine/TidyDrive-Releases/issues . Include app/service versions, hardware model and steps to reproduce. Do not post access keys, passwords, private signed download URLs or installation media. An image checksum verifies bytes; it does not prove hardware boot compatibility.
