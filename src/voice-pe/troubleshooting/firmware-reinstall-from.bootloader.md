---
zendesk:
  article_id: 25800285426589
  name: Reinstalling the firmware on Home Assistant Voice Preview Edition from bootloader mode
  position: 40
  labels: voice pe, troubleshooting, reinstall
---

Reinstalling the firmware from bootloader mode is an **extreme measure**. It erases all data on the device. Only do this if [reinstalling the firmware](/hc/en-us/articles/25800241218717) the usual way didn't work.

## Prerequisites

{% steps %}
{% prereq %}
{% image "/static/img/voice-pe/voice_prereqs_02.png" "Illustration of prerequisites" %}
{% stepContent %}

- Home Assistant Voice Preview Edition.
- USB-C cable and USB power supply (these are not included in the box).
- Home Assistant installation up and running.
  - If you do not have Home Assistant installed yet, refer to the [installation documentation](https://www.home-assistant.io/installation/) for instructions.
  - You are logged in with a user that has Administrator rights on Home Assistant.
    - To check if a user has Administrator rights, you need to be logged in with Administrator rights.
    - Go to [**Settings** > **People**](https://my.home-assistant.io/redirect/people/) and check the settings for that user.
- This guide was tested using [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) on [Home Assistant Yellow](https://www.home-assistant.io/yellow/) and on [Home Assistant Green](https://www.home-assistant.io/green/).
- The password to your Wi-Fi network.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## To reinstall the firmware from bootloader mode

{% steps %}
{% step "Entering bootloader mode" %}
{% image "/static/img/voice-pe/voice_authorize.png" "Image showing a hand pressing the central button" %}
{% stepContent %}

   1. Disconnect the device from power.
   2. Press and hold the button.
   3. Connect the device to your computer.
   4. Keep pressing the button for a short moment, then let go.
      - There is no LED or sound indicating it, but the device is now in bootloader mode.

{% endstepContent %}
{% endstep %}

{% step "Opening the web installer page" %}
{% image "/static/img/voice-pe/voice_installer_start.png" "Web installer page with the Install firmware button, the version it installs, and the Other versions section with a Version dropdown menu" %}
{% stepContent %}

   1. Open the [web installer page for Home Assistant Voice Preview Edition](https://firmware.nabucasa.com/install/voice-pe/).
      - **Info**: The web installer is a tool that allows you to install software on your device.
   2. To install a version other than the latest, open **Other versions** and select it from the **Version** dropdown menu.
   3. Select **Install firmware**.
   4. In the list of serial ports that your browser shows, select the device, then select **Connect**.

{% endstepContent %}
{% endstep %}

{% step "Starting the installation" %}
{% image "/static/img/voice-pe/voice_installer_bootloader.png" "Installer dialog with the options Install Nabu Casa.Home Assistant Voice PE and Logs & Console" %}
{% stepContent %}

   1. In the installer dialog, select **Install Nabu Casa.Home Assistant Voice PE**.

{% endstepContent %}
{% endstep %}

{% step "Confirming the installation" %}
{% image "/static/img/voice-pe/voice_installer_confirm_install.png" "Confirm Installation dialog asking to install Nabu Casa.Home Assistant Voice PE 2026.9.1, with a warning that all data on the device will be erased, and Back and Install buttons" %}
{% stepContent %}

   1. In the **Confirm Installation** dialog, select **Install**.
      - The installer erases the device, then installs the firmware. This takes about 2 minutes. Keep the installer page visible, so the installation doesn't slow down.

{% endstepContent %}
{% endstep %}

{% step "Finishing the installation" %}
{% image "/static/img/voice-pe/voice_installer_in_progress.png" "Installing dialog of the web installer, showing 72% and This will take 2 minutes" %}
{% stepContent %}

   1. When the installer shows **Installation complete!**, select **Next**.
   2. The installer dialog opens again. Close it, as the firmware is already installed.
      - **Result**: The installer page shows **Done**. The device restarts by itself.
   3. To add the device to Home Assistant, follow the [getting started](/hc/en-us/articles/25918770371229) steps.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Related topics

- [Reinstalling the firmware of the Home Assistant Voice Preview Edition](/hc/en-us/articles/25800241218717)
- [Home Assistant installation documentation](https://www.home-assistant.io/installation/)
- [Getting started with Home Assistant Voice Preview Edition](/hc/en-us/articles/25918770371229)