---
zendesk:
  article_id: 40528828414237
  name: "Using a Connect radio adapter over the network"
  position: 50
  labels: connect aux-2
---

Plug a Connect ZWA-2 into the USB-A port of Home Assistant Connect AUX-2 to use its Z-Wave network over your network connection. Home Assistant discovers the adapter automatically. Connect AUX-2 supports Zigbee through a Connect ZBT-2 as an experimental feature. See [Using a Connect ZBT-2 with Connect AUX-2](/hc/en-us/articles/40529064396445). Connect ZBT-1 isn't currently supported. See [Specifications](/hc/en-us/articles/40528929207453).

<img src="/static/img/connect-aux-2/aux-2-zwa-2-connection.png" alt="Connect ZWA-2 connected with a USB cable from the USB-C port in its base to the USB-A port of Connect AUX-2" width="419" style="display: block; margin: 0 auto;">

- Use one adapter at a time.
- A wired connection, over Ethernet or Power over Ethernet (PoE), is recommended for the most reliable radio link. See [Power and network options](/hc/en-us/articles/40528734420253).

To move your Connect ZWA-2 closer to your Z-Wave devices, follow the [Connect AUX-2 Z-Wave guide](https://www.nabucasa.com/hardware/aux-2/z-wave/).

## Where your network data lives

Connect AUX-2 stores no Z-Wave network data. The network data lives on the Connect ZWA-2.

You can move a Connect ZWA-2, for example from your Home Assistant server to Connect AUX-2. If you use the Z-Wave JS app, Home Assistant picks up the change and migrates the adapter to its new location. If you use Z-Wave JS UI, [update the connection](#update-the-connection-in-z-wave-js-ui) after the move.

If Home Assistant doesn't detect the adapter, see [Troubleshooting](/hc/en-us/articles/40528982833565).

## Update the connection in Z-Wave JS UI

After you plug the Connect ZWA-2 into Connect AUX-2, change the adapter's address in Z-Wave JS UI. You need the IP address and the encryption key of Connect AUX-2.

If your Z-Wave network still runs on another adapter, move it to the Connect ZWA-2 first. See Scenario 2 in [Migrating an existing Z-Wave network to Home Assistant Connect ZWA-2](/hc/en-us/articles/29529265751965).

{% callout "note" %}

Home Assistant may show a new Z-Wave card under **Discovered**, with "via connect-aux-2" in its name. Select **Ignore**. If you add it with **Recommended installation**, Home Assistant also installs the Z-Wave JS app, and you end up with two Z-Wave servers.

{% endcallout %}

1. In Home Assistant, go to **Settings** > **Devices & services** > **ESPHome** and select Connect AUX-2.
2. Under **Device info**, note the MAC address. Then select **Show encryption key** and copy the key.
3. Go to **Settings** > **System** > **Network** > **DHCP browser** and find the IP address for that MAC address.
4. In Z-Wave JS UI, go to **Settings** > **Z-Wave**.
5. In **Serial Port**, enter `esphome://<IP address>?key=<encryption key>`. Include the `=` at the end of the key.
6. Select **Save** and confirm the restart.
7. If the Z-Wave integration shows a connection error in Home Assistant, go to **Settings** > **Devices & services** > **Z-Wave**, select the three-dot menu, and select **Reload**.

In your router, reserve the IP address of Connect AUX-2. If the address changes, Z-Wave JS UI loses the connection.

If you already added the discovered card, uninstall the Z-Wave JS app. Go to **Settings** > **Apps** > **Z-Wave JS**, select the three-dot menu under **Controls**, and select **Uninstall**. Z-Wave JS UI stays connected.
