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

## Switching to the beta firmware

[Next-generation voice](/hc/en-us/articles/41186489737629) needs the beta firmware.

1. Go to [**Settings** > **Devices & services**](https://my.home-assistant.io/redirect/integrations/) and select the **ESPHome** integration.
2. From the list, under **Home Assistant Voice**, select **Device**.
3. Under **Configuration**, enable the **Beta firmware** switch. It's disabled by default. To enable it, refer to [Disabling or enabling an entity](https://www.home-assistant.io/docs/configuration/customizing-entities/#disabling-or-enabling-an-entity).
   - The switch has a test tube icon.
4. Turn on the **Beta firmware** switch.
   - **Result**: After a moment, the firmware update entity of the device offers the beta firmware.

   ![Configuration section of the device page with the Beta firmware switch turned on, below the firmware update entity, which shows Up-to-date](/static/img/voice-pe/voice_beta_firmware_switch.png)

5. Under **Configuration**, select the firmware update entity.
   - It's listed with the name of your device, because it has no name of its own. Its state is **Up-to-date** or **Update available**.
6. Select **Update**.

## Going back to the stable firmware

To stop receiving beta firmware, turn off the **Beta firmware** switch on the device page.

## Related topics

- [Trying next-generation voice](/hc/en-us/articles/41186489737629)
- [ESPHome command-line/terminal interface](https://esphome.io/guides/getting_started_command_line)
- [ESPHome changelog](https://esphome.io/changelog/2025.2.0.html)