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

The device keeps its timers in a timer list entity. Each timer has an optional name, a duration, and a status: active, paused, finished, or cancelled.

Select the timer list entity to open its dialog. The dialog shows each timer with a live countdown, and the same controls as the [timer list card](#showing-timers-on-a-dashboard). The **Add timer** button is at the bottom of the list.

Timers are kept in memory only, so they're lost when Home Assistant restarts. Reloading the ESPHome integration also clears active and paused timers.

## Showing timers on a dashboard

{% steps %}
{% step "Adding the timer list card" %}
{% stepContent %}

1. [Add a card to your dashboard](https://www.home-assistant.io/dashboards/cards/#adding-cards-to-your-dashboard). In the **By card** dialog, select the **Timer list** card.
2. In the **Entity** dropdown menu, select the timer list of your device.
3. Select **Save**.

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

The timer list entity makes the device's timers available to automations. For example, you can start a three-minute tea timer when the kettle switches off, add time to a timer, pause or cancel it, or send a notification to your phone when a timer finishes. For the triggers, actions, and example automations, refer to the [Timer list integration](https://www.home-assistant.io/integrations/timer_list/).

## Related topics

- [Stopping the current process](/hc/en-us/articles/25774498553629)
- [Using Home Assistant Voice Preview Edition](/hc/en-us/articles/28699323695389)
- [Timer list integration](https://www.home-assistant.io/integrations/timer_list/)
- [Timer list card](https://www.home-assistant.io/dashboards/timer-list/)
