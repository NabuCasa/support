---
zendesk:
  article_id: 25162566451485
  name: Resetting Home Assistant Green using an SD card
  position: 40
  labels: green, troubleshooting
---

The reset procedure replaces everything on the internal storage of your device, including the operating system. Unless you created a backup, you will lose all data and configuration settings.

Performing a factory reset of your device is an extreme measure that should not usually be required and should be done with caution.

## Considerations before starting a reset

The reset process requires a working internet connection.

- If your Green can't reach the internet, the reset will fail, leaving you worse off than when you started.

### Common issues that don't require a reset

- Can't remember your password: [Reset your owner password](https://www.home-assistant.io/docs/locked_out/).
- Can't find your device on the network: Check your router's device list for the current IP address.
- Device seems unresponsive: Power cycle and wait 5 minutes for a full boot.

If you're unsure what's causing your issue, consider asking the [Home Assistant Community](https://community.home-assistant.io/) before resetting your device.

Perform this procedure if you want to perform a factory reset on your device.

## Prerequisites

{% steps %}
{% prereq %}
{% image "/static/img/green/green_without_sd_card.png" "Image showing a Home Assistant Green without an SD card" %}
{% stepContent %}

- Home Assistant Green
- microSD card
- Memory card reader for microSD (your computer might have an integrated card reader, otherwise use an external one)
- Computer with internet access
- You have [created a backup](/hc/en-us/articles/25154828325917) and stored it on another system

{% endstepContent %}
{% endprereq %}
{% endsteps %}

{% hazard "notice" %}

**Risk of losing your configuration**

This process replaces everything on the internal storage of your Green. Unless you [create a backup](https://www.home-assistant.io/common-tasks/general/#backups), you will lose all data and configuration settings.

- It removes all user data as well as Home Assistant Core, Supervisor, any installed apps, and the Home Assistant Operating System.
- The installer on the SD card downloads the latest stable version of the Home Assistant Operating System and writes it to the internal storage. Home Assistant Core and Supervisor are installed again as part of this process.
- If you moved the data disk to an external USB drive, the reset doesn't erase that drive. Home Assistant starts fresh on the internal storage and no longer uses the drive, so create a backup in this case too.
- To avoid losing data and configuration settings, [create a backup](https://www.home-assistant.io/common-tasks/general/#backups) and [define a backup location](https://www.home-assistant.io/common-tasks/general/#defining-backup-locations) outside of your Home Assistant.

{% endhazard %}

## To copy the Home Assistant Green OS to the SD card

{% steps %}
{% step "Downloading the Home Assistant Green OS installer" %}
{% image "/static/img/green/download-circle-outline.svg" "Downloading the required software" %}
{% stepContent %}

1. Download the Home Assistant Green OS installer: [green_installer-20261210.img.xz](https://github.com/NabuCasa/buildroot-installer/releases/download/release-20261210/green_installer-20261210.img.xz)
   - This file is hosted on the [NabuCasa buildroot-installer releases page](https://github.com/NabuCasa/buildroot-installer/releases/tag/release-20261210) on GitHub.
   - The releases page also lists `green_installer_minimal`, which is for refurbishing devices. For this reset, use `green_installer`.
2. Download and start [Balena Etcher](https://www.balena.io/etcher).
   - You may need to run it with administrator privileges on Windows.

{% endstepContent %}
{% endstep %}

{% step "Selecting the image" %}
{% image "/static/img/green/etcher1_file.png" "Selecting the image" %}
{% stepContent %}

- Choose **Flash from file**, then select the image you just downloaded.

{% endstepContent %}
{% endstep %}

{% step "Selecting the target" %}
{% image "/static/img/green/etcher3.png" "Selecting the target" %}
{% stepContent %}

- To select the target, insert the SD card to your computer.
  - **Select target**, then pick the SD card as target.

{% endstepContent %}
{% endstep %}

{% step "Writing the image" %}
{% image "/static/img/green/etcher5.png" "Writing the image" %}
{% stepContent %}

- To start writing the image to the SD card, select **Flash!**.

{% endstepContent %}
{% endstep %}

{% step "Flash complete" %}
{% image "/static/img/green/etcher6.png" "Flash complete" %}
{% stepContent %}

- Once Balena Etcher has finished writing the image, you will see a confirmation.
- You can now remove the SD card.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## To reset the device using an SD card

{% steps %}
{% step "Shutting down the system" %}
{% image "/static/img/green/shutdown_system.png" "Shutting down the system" %}
{% stepContent %}

1. In your Home Assistant UI, go to **Settings** > **System** and in the top right, select the three-dots menu. Select **Restart Home Assistant**.
   - Then, select **Shut down system**.
   - Wait until all the LEDs turned off.
2. In case the shutdown via UI should not work:
   - To shutdown gracefully, press the power button for 6 seconds.
   - For a hard shutdown (do this only if all else fails), press the power button for 12 seconds.
3. Remove the power cable to remove power from the system.

{% endstepContent %}
{% endstep %}

{% step "Inserting the SD card" %}
{% image "/static/img/green/green_reset_insert_sd.webp" "Inserting the SD card" %}
{% stepContent %}

- Insert the SD card with the Home Assistant Green OS installer. Push it in until you hear a click — the slot is spring-loaded and the card must be fully seated.
- Make sure the Home Assistant Green is connected to the Internet.

{% endstepContent %}
{% endstep %}

{% step "Powering up the system" %}
{% image "/static/img/green/green_reset_power-up_after_sd-insert.webp" "Powering up the system" %}
{% stepContent %}

- Press the power button.
- The operating system is being written to the eMMC.
- During this time, the yellow LED is blinking fast.
- Wait for the LEDs to turn off.

{% endstepContent %}
{% endstep %}

{% step "Removing the SD card" %}
{% image "/static/img/green/green_reset_remove_sd-card.webp" "Removing the SD card" %}
{% stepContent %}

- When the LEDs turn off, the operating system has been written to the eMMC.
- Remove the SD card.

{% endstepContent %}
{% endstep %}

{% step "Powering up the system" %}
{% image "/static/img/green/green_reset_power-up_heartbeat.webp" "Powering up the system" %}
{% stepContent %}

- Press the power button.
- Once the yellow LED blinks in a heartbeat pattern, the system is ready.

{% endstepContent %}
{% endstep %}

{% step "Getting started with Home Assistant" %}
{% image "/static/img/green/getting_started_04.png" "Getting started with Home Assistant" %}
{% stepContent %}

- **Info**: The first startup takes about 3 to 4 minutes. Keep the device powered on, and wait before you open Home Assistant. Its address doesn't load until startup finishes.

1. Install the app: To access Home Assistant from your mobile device, use the QR code to locate the app in the app store.
2. Select your Home Assistant server:
   - **Mobile**: Confirm the IP address detected by the app. For example `http://192.168.1.196`.
   - **Desktop**: Visit [http://homeassistant.local](http://homeassistant.local) to access the Home Assistant user interface.

   - **Info**: If that address doesn't load, add `:8123` to the end of either address. Home Assistant uses one of these two ports depending on how and when it was installed.
3. The Home Assistant user interface guides you through the initial onboarding.
   - **Info**: For further information, refer to the instructions provided.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Related topics

- [Creating a backup](/hc/en-us/articles/25154828325917)
- [Onboarding](https://www.home-assistant.io/getting-started/onboarding/)
- [Can't access homeassistant.local](/hc/en-us/articles/25140903526301)
- [Resetting the device without SD card (OS version 13.1 and later)](/hc/en-us/articles/25161225495837)
