---
zendesk:
  article_id: 25800097313053
  name: Updating Home Assistant Voice Preview Edition
  position: 10
  labels: voice pe, troubleshooting, update
---

## Automatic update notification

No special steps are needed to update Home Assistant Voice Preview Edition. If a new software version is available, you will see a notification in Home Assistant, like with any other update.

## I receive no automatic update notification

You will not receive device firmware updates automatically if you took control of the device in the ESPHome Device Builder app (perhaps because you wanted to customize the device in some way).

- If you wish to update your device after taking control, you'll need to rebuild your device's configuration using either the ESPHome Device Builder app or an [ESPHome command-line/terminal interface](https://esphome.io/guides/getting_started_command_line).
- To check if there has been an update that is relevant for your device, check the [ESPHome changelog](https://esphome.io/changelog/2025.2.0.html).
Unless you have a good reason, don’t take control of the device in the **ESPHome Device Builder** app.

## Going back to the stable firmware

[Next-generation voice](/hc/en-us/articles/41186489737629) no longer needs the beta firmware. If you turned on the **Beta firmware** switch to try it, you can turn it off on the device page. The firmware update entity then shows the latest stable version as **Latest version**. It doesn't offer to install a stable version that's older than the installed beta, so the device keeps the beta firmware.

To go back to the stable firmware right away, [reinstall the firmware](/hc/en-us/articles/25800241218717) with the web installer. The web installer installs the latest stable firmware.

## Related topics

- [Trying next-generation voice](/hc/en-us/articles/41186489737629)
- [ESPHome command-line/terminal interface](https://esphome.io/guides/getting_started_command_line)
- [ESPHome changelog](https://esphome.io/changelog/2025.2.0.html)