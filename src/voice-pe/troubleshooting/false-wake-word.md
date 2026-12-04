---
zendesk:
  article_id: 41186590954269
  name: Home Assistant Voice Preview Edition wakes up when nobody said the wake word
  position: 110
  labels: voice pe, troubleshooting, wake word, false trigger
---

## Symptom

The device wakes up and listens for a command when nobody said the wake word. For example, the TV says something that sounds like "Okay Nabu", and a light turns on.

## Resolution

The device listens for its wake word on the device itself. That check has to be quick and runs on a small chip, so it sometimes reacts to sounds that only resemble the wake word.

1. Turn on [next-generation voice](/hc/en-us/articles/41186489737629). Home Assistant then double-checks each wake word with a much larger model and ignores false triggers.
2. Use `Okay Nabu`, `Hey Jarvis`, or `Hey Mycroft` as the wake word, and make sure no other wake word is active on the device. Next-generation voice only verifies these three. To change the wake word, refer to [Changing the wake word](/hc/en-us/articles/25775743017629).

## Related topics

- [Trying next-generation voice](/hc/en-us/articles/41186489737629)
- [The Home Assistant Voice Preview Edition doesn’t react to my wake word](/hc/en-us/articles/25800629550493)
