# Replace GrapheneOS On Google Pixel Phone with Default Android OS

!!! Warning
	**The process involves unlocking the bootloader (if needed), erasing GrapheneOS’s non-stock Android Verified Boot (AVB) key, then flashing the official stock Pixel factory image. This fully wipes the device.**

!!!Info
	The recommended method uses the GrapheneOS web installer for the key removal step + Google’s Android Flash Tool for the stock OS. Always follow the latest official instructions on the GrapheneOS and Google sites, as details can change.

### Critical Warnings
- **This erases all data** on the phone (apps, photos, settings, etc.). Back up everything first.
- Use a high-quality USB-C cable (preferably the original) and connect directly to a rear port on a desktop or a laptop port—avoid hubs.
- Charge the phone to at least 50–80%.
- Do not unplug, interrupt, or interact with the phone unless prompted.
- There is a small risk of issues if the process is interrupted or cables/drivers are faulty.
- After returning to stock, lock the bootloader for security (stock Android expects this).

### Prerequisites
- Computer running a supported OS (Windows 10/11, recent macOS, or common Linux distros).
- Chromium-based browser with WebUSB support: Chrome, Edge, or Brave (disable Brave Shields / storage limits). Avoid Incognito/private mode and Flatpak/Snap browser packages.
- For Windows: Android USB drivers may be needed (often auto-installed or available via Windows Update as an optional update when the phone is in fastboot; alternatively from Google).
- Optional but useful: Android Platform-Tools (for the CLI key-erase method).

### Step-by-Step Instructions

1. **Backup your data**
   Copy photos, files, and anything important off the device. GrapheneOS has limited Google services by default, so use alternative methods if needed.

2. **Enable OEM unlocking on the phone**
   - Go to **Settings → About phone** and tap **Build number** 7 times to enable Developer options.
   - Go to **Settings → System → Developer options** and turn on **OEM unlocking** (internet access may be required for verification on some variants).
   - Optionally enable **USB debugging**.

3. **Boot into fastboot / bootloader mode**
   - Power off the phone.
   - Hold **Volume Down + Power** until you see the Fastboot Mode screen (red warning triangle). Keep it in this mode (do not select “Start”).

4. **Remove the non-stock AVB key** (GrapheneOS-specific and required)
   Connect the phone to the computer.
   - Open the GrapheneOS web installer: [https://grapheneos.org/install/web](https://grapheneos.org/install/web).
   <!-- - Follow the prompts to connect the device. -->
   - Unlock the bootloader if it is not already unlocked (use the “Unlock bootloader” button and confirm on the phone with volume keys + power; this wipes data).
   - Scroll to the section **“Replacing GrapheneOS with the stock OS”** and click **“Remove non-stock key”**.
	- After clicking, below the button should appear: `Key erased.`

   **CLI alternative** (if the button fails or you prefer command line):
   Install Android Platform-Tools, open a terminal in the platform-tools folder, ensure the device is detected (`fastboot devices`), then run:
   ```
   fastboot erase avb_custom_key
   ```
   (Confirm the bootloader is unlocked first with `fastboot flashing unlock` if needed.)

5. **Flash stock Android with the Android Flash Tool**
   - Go to [https://flash.android.com/](https://flash.android.com/) (or the public/stock variant if linked).
   - Allow ADB access if prompted. Click Popup in URL bar > Manage > Allow https://flash.android.com/
   - Click button Show dialog
   - Click button Add Device and select your Pixel Phone
   - Add/connect your Pixel 8a.
   - Select the latest **public/stock** build for the Pixel 8a (akita).
   - Recommended options: Wipe the device (required for a clean install), force flash partitions if available, and lock the bootloader after flashing.
   - Confirm the warnings and start the install. The tool downloads the image and flashes it; the phone will reboot several times. Do not unplug it.

6. **Finish and set up**
   - The phone boots into the stock Android setup wizard. Complete the initial setup and sign in to your Google account to restore what you can.
   - If you did not lock the bootloader via the Flash Tool, boot back into fastboot and run `fastboot flashing lock` (confirm on the device; this also wipes).
   - After locking, you can disable OEM unlocking in Developer options for added security.

### After Returning to Stock
- You will have the full Google Pixel experience (Play Services, etc.).
- Verify the bootloader is locked (device state should show “locked” in fastboot).
- Install any pending system updates via Settings → System → System update.

### Troubleshooting Tips
- Device not detected: Try a different cable/port, reinstall USB drivers, kill any running adb server (`adb kill-server`), or reboot the computer/phone into fastboot again.
- “Remove non-stock key” fails: Use the CLI command above or re-enter fastboot and retry via the GrapheneOS web page.
- Flash Tool issues: Ensure a supported browser, disable VPN/firewall temporarily, and confirm the phone stays in the correct mode.
- Official references: GrapheneOS web installer “Replacing GrapheneOS with the stock OS” section and Google’s Android Flash Tool / factory images page (developers.google.com/android/images).

If you run into a specific error message, provide the exact wording and your OS (Windows/macOS/Linux) for more targeted help. Proceed carefully and only if you are comfortable with the process.

<!-- To replace GrapheneOS on your Google Pixel phone with default Android OS, follow these steps: -->

<!-- 1. **Backup Your Data**: Before making any changes, ensure that all your important data is backed up.

2. **Download Google Pixel OS**: Obtain the official Google Pixel OS image for your device model.

3. **Unlock Bootloader**: If you haven't already, unlock the bootloader of your Pixel phone. This will erase all data on the device.

4. **Flash Google Pixel OS**: Use fastboot to flash the downloaded Google Pixel OS image onto your device.

5. **Reboot**: Once the flashing process is complete, reboot your device.

6. **Restore Data**: After the device boots up, restore your data from the backup.

By following these steps, you can successfully replace GrapheneOS with Google Pixel OS on your Google Pixel phone. -->
