---
zendesk:
  article_id: 41186578383005
  name: Managing timers on Home Assistant Voice Preview Edition
  position: 55
  labels: voice pe, operation, using the device, timers, timer list
---

You can set timers on Home Assistant Voice Preview Edition by voice. From Home Assistant 2026.12, the device also keeps its timers in a timer list entity, so you can see and control them from a dashboard or an automation.

## Setting a timer by voice

- Say the wake word and ask for a timer, for example "Okay Nabu, set a timer for 10 minutes".
  - For more timer commands, refer to [Supported voice commands](https://www.home-assistant.io/voice_control/builtin_sentences/).

## Stopping a timer

To stop a timer, press the center button or say "stop". For details, refer to [Stopping the current process](/hc/en-us/articles/25774498553629).

## The timer list entity

The timer list entity of the device is called **Timers**. Its entity ID looks like `timer_list.home_assistant_voice_xxxxxx_timers`. To find it, go to [**Settings** > **Devices & services**](https://my.home-assistant.io/redirect/integrations/) and select the **ESPHome** integration. Under **Home Assistant Voice**, select **Device**. **Timers** is listed under **Controls**.

Each timer in the list has an optional name, a duration, and a status: active, paused, finished, or cancelled.

Select the **Timers** entity to open its dialog. The dialog shows each timer with a live countdown, and the same controls as the [timer list card](#showing-timers-on-a-dashboard). The **Add timer** button is at the bottom of the list.

![Dialog of the Timers entity with two running timers, Pasta timer and Ramen egg. Each timer has +1:00, pause, and cancel buttons. The Add timer button is at the bottom.](/static/img/voice-pe/voice_timer_list_dialog.png)

Home Assistant keeps timers in memory only, so a restart clears them. Reloading the ESPHome integration also clears active and paused timers.

## Showing timers on a dashboard

{% steps %}
{% step "Adding the timer list card" %}
{% image "/static/img/voice-pe/voice_timer_list_card.png" "Timer list card with two running timers, Pasta timer and Ramen egg. Each timer shows its remaining time, a progress bar, and +1:00, pause, and cancel buttons. The Add timer button is at the top." %}
{% stepContent %}

1. Open the dashboard where you want the card. In the top right, select the edit button.
2. Add a card:
   - In a sections layout, select **+** at the bottom left of a section.
   - In other layouts, such as masonry, select **Add card** at the bottom right of the view.
3. On the **By card** tab, select the **Timer list** card.
4. In the **Entity** dropdown menu, select the **Timers** entity of your device.
5. Select **Save**, then select **Done** in the top right.

For more on adding cards, refer to [Adding cards to your dashboard](https://www.home-assistant.io/dashboards/cards/#adding-cards-to-your-dashboard).

{% endstepContent %}
{% endstep %}

{% step "Using the card" %}
{% stepContent %}

- To start a timer, select **Add timer**. Enter a **Duration** and, optionally, a **Name**. Then select **Start**.
- To pause or resume a timer, select **Pause** or **Resume** next to the timer.
- To add one minute to a timer, select **+1:00**.
- To cancel a timer, select **Cancel** next to the timer.

The card shows a live countdown for each timer. It only shows the buttons that the timer list supports.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Using timers in automations

Automations can use the device's timers. For example, an automation can start a three-minute tea timer when the kettle switches off, add time to a timer, pause or cancel it, or send a notification to your phone when a timer finishes. For the triggers, actions, and example automations, refer to the [Timer list integration](https://www.home-assistant.io/integrations/timer_list/).

## Related topics

- [Stopping the current process](/hc/en-us/articles/25774498553629)
- [Using Home Assistant Voice Preview Edition](/hc/en-us/articles/28699323695389)
- [Timer list integration](https://www.home-assistant.io/integrations/timer_list/)
- [Timer list card](https://www.home-assistant.io/dashboards/timer-list/)
