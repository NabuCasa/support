---
zendesk:
  article_id: 41186489737629
  name: Trying next-generation voice on Home Assistant Voice Preview Edition
  position: 100
  labels: voice pe, operation, using the device, next-generation voice, labs, wake word, firmware
---

Next-generation voice gives Home Assistant a second opinion on what Home Assistant Voice Preview Edition hears. It's a preview feature in Home Assistant Labs, so how it works may change as development continues.

When the device wakes up, Home Assistant sends the audio of the wake word to a much larger wake word model in the Voice Support app, which runs on your own hardware. The model double-checks whether you said the wake word. If you didn't, for example when the TV said something that sounded like "Okay Nabu", nothing happens.

Next-generation voice also changes how you talk to the device:

- **Wake word and command together**: Say the wake word and your command in one go, for example "Okay Nabu, turn on the lights". The device plays no wake sound, so there's nothing to wait for.
- **Fewer cut-off commands**: The app listens for when you stop talking. It's better at hearing quiet voices and children, so a short pause or a soft voice no longer ends your command halfway.

## Prerequisites

{% steps %}
{% prereq %}
{% stepContent %}

- Home Assistant 2026.12 or later
- Home Assistant Voice Preview Edition set up and running in Home Assistant
- Firmware 26.11.0 or later on the device. To update it, follow the [Updating the firmware](#to-turn-on-next-generation-voice) step.
- A wake word that next-generation voice can verify. Refer to [Supported wake words](#supported-wake-words).

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Supported wake words

Next-generation voice verifies `Okay Nabu`, `Hey Jarvis`, and `Hey Mycroft`. Every wake word that is active on the device must be one of these. If the device also has another wake word active, for example a custom one, Home Assistant verifies none of its wake words.

A device whose wake words aren't verified keeps working as before, without the second opinion.

## To turn on next-generation voice

{% steps %}
{% step "Opening the device page" %}
{% image "/static/img/voice-pe/voice_esphome.png" "Screenshot of the device list" %}
{% stepContent %}

1. Go to [**Settings** > **Devices & services**](https://my.home-assistant.io/redirect/integrations/) and select the **ESPHome** integration.
2. From the list, under **Home Assistant Voice**, select **Device**.

{% endstepContent %}
{% endstep %}

{% step "Updating the firmware" %}
{% stepContent %}

Next-generation voice needs firmware 26.11.0 or later. Version 26.12.0 is a stable release, so you don't need the beta firmware.

1. Under **Configuration**, select the firmware update entity.
   - It's listed with the name of your device, because it has no name of its own. Its state is **Up-to-date** or **Update available**.
2. Check the installed version. If it's older than 26.11.0, select **Update**.

If you turned on the **Beta firmware** switch only to try next-generation voice, you can turn it off again.

{% endstepContent %}
{% endstep %}

{% step "Turning on next-generation voice in Labs" %}
{% image "/static/img/voice-pe/voice_labs_next_generation_voice.png" "Next-generation voice card in Labs, with a Learn more link and an Enable button" %}
{% stepContent %}

1. Go to [**Settings** > **System** > **Labs**](https://my.home-assistant.io/redirect/labs/).
2. On the **Next-generation voice** card, select **Enable**.
   - **Home Assistant OS**: Home Assistant installs and starts the Voice Support app and sets up the Voice support integration. This can take several minutes. The app appears under **Settings** > **Apps** once it's installed.
   - **Home Assistant Container**: Run the Voice Support app yourself. Follow the steps in [Running the app in a container](https://www.home-assistant.io/integrations/voice_support/#running-the-app-in-a-container).

{% endstepContent %}
{% endstep %}
{% endsteps %}

The first time it starts, the Voice Support app downloads a speech model of about 174 MB. Wake words are verified during the download as well.

## Turning off next-generation voice

1. Go to [**Settings** > **System** > **Labs**](https://my.home-assistant.io/redirect/labs/).
2. On the **Next-generation voice** card, select **Disable**.
   - **Home Assistant OS**: Home Assistant removes the Voice support integration. It backs up the Voice Support app it installed, then uninstalls it.
   - **Home Assistant Container**, or if you installed the app yourself: Home Assistant leaves the app in place. Remove the integration, then uninstall the app or stop its container.

Turn off next-generation voice before you install firmware older than 26.11.0. With older firmware and next-generation voice turned on, commands become slow and less reliable.

## Troubleshooting

### The Voice Support app could not be set up

On Home Assistant OS, Home Assistant creates a repair issue when it can't install or start the Voice Support app. Check the app under [**Settings** > **Apps** > **Install app**](https://my.home-assistant.io/redirect/supervisor_store/), then restart Home Assistant to try again.

### The Voice Support app is stopped

The device keeps working. Home Assistant accepts wake words without the second opinion and detects the end of your command itself.

## Related topics

- [Changing the wake word](/hc/en-us/articles/25775743017629)
- [Turning the wake sound on or off](/hc/en-us/articles/25774481113629)
- [Updating Home Assistant Voice Preview Edition](/hc/en-us/articles/25800097313053)
- [Voice support integration](https://www.home-assistant.io/integrations/voice_support/)
