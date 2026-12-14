---
zendesk:
  article_id: 25800241218717
  name: Reinstalling the firmware on Home Assistant Voice Preview Edition
  position: 30
  labels: voice pe, troubleshooting, reinstall
---

It is not usually necessary to reinstall the firmware. Only follow this procedure if you have a good reason to do so. Normally, you receive an update notification for the Home Assistant Voice Preview Edition software, just like any other Home Assistant update.

## To reinstall the firmware

{% steps %}
{% step "Connecting the device to your computer" %}
{% image "/static/img/voice-pe/voice_installer_start.png" "Web installer page with the Install firmware button, the version it installs, and the Other versions section with a Version dropdown menu" %}
{% stepContent %}

   1. Take a USB-C cable and connect the device to your computer.
   2. Open the [web installer page for Home Assistant Voice Preview Edition](https://firmware.nabucasa.com/install/voice-pe/).
      - **Info**: The web installer page is a tool that allows you to install firmware to your device.
   3. To install a version other than the latest, open **Other versions** and select it from the **Version** dropdown menu.
   4. Select **Install firmware**.
   5. In the list of serial ports that your browser shows, select the device, then select **Connect**.

{% endstepContent %}
{% endstep %}

{% step "Installing the firmware" %}
{% image "/static/img/voice-pe/voice_installer_connected.png" "Installer dialog connected to the device, which runs version 2026.9.1. It offers Connect to Wi-Fi, Logs & Console, and Erase User Data, but no update." %}
{% stepContent %}

   1. The installer dialog shows the firmware version on the device. Select the option to update the firmware.
      - If the dialog doesn't offer an update, the device already runs the version you selected. To install it again, [reinstall the firmware from bootloader mode](/hc/en-us/articles/25800285426589).
   2. In the **Confirm Installation** dialog, select **Install**.
   3. The installation takes about 2 minutes. Keep the installer page visible, so the installation doesn't slow down.
   4. When the installer shows **Installation complete!**, select **Next**.
      - **Result**: The device keeps its Wi-Fi settings and reconnects to Home Assistant with the new firmware.
      - **Troubleshooting**: If the reinstallation was not successful, try to [reinstall the firmware from bootloader mode](/hc/en-us/articles/25800285426589).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Related topics

- [Web installer page for Home Assistant Voice Preview Edition](https://firmware.nabucasa.com/install/voice-pe/)
- [Reinstall the firmware from bootloader mode](/hc/en-us/articles/25800285426589)
- [Getting started with Home Assistant Voice Preview Edition](/hc/en-us/articles/25918770371229)