# TidyDrive Pocket — Support

TidyDrive Pocket manages ISO images on a Rock over a local network. The Rock
connects to the computer by a USB device/OTG data cable and must run a compatible
TidyDrive service with a configured mass-storage gadget. The phone does not
emulate a USB drive by itself. Hardware support depends on the board, kernel,
USB port, cable and target computer firmware.

1. Start the TidyDrive service on your Rock. Note its address and access key.
2. Open the app, enter that address and key, and allow local network access.
3. Add your own ISO by a direct download link or by selecting a file.
4. Wait until transfer and checksum verification complete.
5. Choose the ISO, confirm that the previous image is no longer being read,
   and attach it. Select the Rock USB DVD entry in the target computer's boot menu.
6. Complete the vendor's installer on the computer. Do not remove the ISO,
   cable or power during installation. TidyDrive does not select or format the disk.

Windows and other OS installation media and licenses are not included. UEFI,
Legacy BIOS, Secure Boot and CPU architecture requirements still apply. There
is no guarantee that an arbitrary ISO boots on every computer. Windows Server
2003 x86 media generally needs a Legacy/CSM-compatible machine. The app does
not bypass activation, OS licensing, TPM or Secure Boot.

During a phone-to-Rock upload keep the app open. Automatic background upload
and automatic resume are not supported; choose the file again if interrupted.
After the ISO is cached on the Rock, USB reading does not require the phone.

Report issues at https://github.com/jenyaukraine/TidyDrive-Releases/issues .
Include app/service versions, device model, OS version and the steps to
reproduce. Never include access keys, signed private download links, passwords
or copyrighted installation media in an issue.
