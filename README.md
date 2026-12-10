# Keep-HyperOS-Gestures.
Systemless APatch/KernelSU/Magisk module that prevents HyperOS CN ROMs from reverting full-screen gestures back to 3-button navigation after reboot.
Keep HyperOS Gestures

A lightweight systemless module for APatch, KernelSU, and Magisk that prevents HyperOS China (CN) ROMs from automatically resetting full-screen navigation gestures back to 3-button mode after a reboot.

Why This Happens

When running official China ROM firmware on unified global/Indian devices—such as Redmi Note 13 5G (gold) firmware on a POCO X6 Neo (gold)—the device hardware overlay defaults to POCO Launcher (com.mi.android.globallauncher) while suppressing the native CN launcher (com.miui.home). Because HyperOS CN binds gesture persistence to com.miui.home, the system reverts navigation back to 3-button mode on every boot.

How It Works

At boot, service.sh waits until Android finishes loading (sys.boot_completed=1) and automatically restores full-screen navigation (settings put global force_fsg_nav_bar 1) without modifying /product or risking launcher bootloops.

Requirements

• A rooted device running HyperOS (tested on HyperOS 3 CN ROM on POCO X6 Neo / Redmi Note 13 5G gold)
• APatch, KernelSU, or Magisk

Installation

1. Download the latest Keep-HyperOS-Gestures-v1.0.zip from the Releases page.
2. Open APatch, KernelSU, or Magisk and go to the Modules tab.
3. Tap Install from storage (or Install) and select the downloaded .zip file.
4. Reboot your device.
5. Wait 5–10 seconds after unlocking your phone—your 3-button navigation bar will automatically switch to full-screen gestures.

Repository Structure

Show Code
Download diagram SVG

Credits

• Created by Huzaif
