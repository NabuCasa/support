---
zendesk:
  article_id: 41353664169757
  name: Reconnect Home Assistant Link after remote access has been disabled
  position: 5
  labels: cloud, link
---

We turned off Home Assistant Link remote access on every system running Home Assistant 2026.12.1 or older to protect it from a [vulnerability](https://alerts.home-assistant.io/alerts/orjson/).

Home Assistant 2026.12.2 fixes the vulnerability. Update to it now.

## Who is affected

Every system running Home Assistant 2026.12.1 or older is affected. What you need to do depends on whether remote access was on:

- **Remote access on, not yet updated**: we disconnected your system. To get remote access back, [reconnect](#how-to-reconnect).
- **Remote access off**: your system can't be reached through Home Assistant Link. We still recommend updating.

## How to reconnect

### Option 1 (preferred): Update Home Assistant on your local network

1. Open Home Assistant on your local network.
2. [Make and download a backup](https://my.home-assistant.io/redirect/backup/).
3. [Update Home Assistant](https://www.home-assistant.io/common-tasks/general/updating/).
   - If 2026.12.2 or later isn't offered, check for updates manually. See "I don't see any updates" in [General troubleshooting](https://www.home-assistant.io/docs/troubleshooting_general/#i-dont-see-any-updates).

### Option 2 (only as a last resort): Update remotely

1. Go to your [Nabu Casa account page](https://account.nabucasa.com/).
2. To re-enable remote access, follow the banner at the top of the page.
   - Remote access can take up to 15 minutes to reconnect.
3. Open Home Assistant remotely and [update it](https://www.home-assistant.io/common-tasks/general/updating/) right away.
   - If 2026.12.2 or later isn't offered, check for updates manually. See "I don't see any updates" in [General troubleshooting](https://www.home-assistant.io/docs/troubleshooting_general/#i-dont-see-any-updates).

{% callout "note" %}

If you turned off **Allow external activation of remote access** in your Home Assistant Link settings, you can't re-enable remote access remotely.

{% endcallout %}

{% image "/static/img/cloud/ha-remote-access-remote-activation.png" "Security options in the Home Assistant Link settings, with the Allow external activation of remote access toggle turned on" %}

## Related topics

- [About Home Assistant remote access](/hc/en-us/articles/26469707849629/)
- [Enabling remote access to Home Assistant](/hc/en-us/articles/26474279202973/)
- [Remote access - Security aspects](/hc/en-us/articles/26508882007581/)
