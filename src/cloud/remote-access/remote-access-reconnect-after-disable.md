---
zendesk:
  article_id: 41353664169757
  name: Reconnect Home Assistant Link after remote access has been disabled
  position: 5
  labels: cloud, link
---

Home Assistant Link remote access has been disabled for all users on Home Assistant 2026.12.1 and older. This is [due to a vulnerability](https://alerts.home-assistant.io/), and we disabled remote access to keep your system safe.

The Home Assistant team has built an update (2026.12.2) that fixes this vulnerability. Please update to this version immediately to keep your system online.

## Who is affected

- **Remote access on, not yet updated**: your system was disconnected immediately. Follow the steps below to reconnect.
- **Remote access off**: your system is not vulnerable. There is nothing to do, but updating is still recommended.

## How to reconnect

### Option 1 (preferred): Update Home Assistant on your local network

1. Access your system on its local network.
2. [Make and download a backup](https://my.home-assistant.io/redirect/backup/).
3. [Update Home Assistant](https://www.home-assistant.io/common-tasks/general/updating/).

### Option 2 (only as a last resort): Update remotely

1. Go to your [Nabu Casa account page](https://account.nabucasa.com/).
2. A banner will be at the top of your account page that will walk you through re-enabling remote access.
   - It can take up to 15 minutes for remote access to be reestablished.
3. Access your system remotely, and [update Home Assistant](https://www.home-assistant.io/common-tasks/general/updating/) immediately.

{% callout "note" %}

If in the past you disabled **Allow external activation of remote access** in your Home Assistant Link settings, you will not be able to enable remote access remotely.

{% endcallout %}

## Related topics

- [About Home Assistant remote access](/hc/en-us/articles/26469707849629/)
- [Enabling remote access to Home Assistant](/hc/en-us/articles/26474279202973/)
- [Remote access - Security aspects](/hc/en-us/articles/26508882007581/)
