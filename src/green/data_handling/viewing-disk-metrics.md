---
zendesk:
  article_id: 33719738604573
  name: Viewing amount of available disk space on Home Assistant Green
  position: 30
  labels: green, data
---

- To view the disk metrics such as available space, and remaining eMMC lifetime on Home Assistant Green, in Home Assistant, go to [**Settings** > **System** > **Storage**](https://my.home-assistant.io/redirect/storage/).

![View disk metrics](/static/img/green/disk-metrics-01.png)

- If the eMMC lifetime is reached or you need additional storage, you can connect an external USB data disk.
  - You cannot replace the internal eMMC storage on Home Assistant Green.

## Before moving the data disk to USB

The USB ports on Home Assistant Green are USB 2.0. This is on purpose: USB 3.0 gives off radio noise in the 2.4 GHz band, which interferes with Zigbee and Thread. It also means that once the data disk is on USB, everything Home Assistant writes, such as the database, apps, and backups, goes through that slower connection. A large or busy installation can become slow and less reliable this way, whichever drive you use.

- If your installation has outgrown the internal storage, a system with faster built-in storage is usually the better choice.
- An external USB drive works well as a backup location instead. In Home Assistant, you can add it under [**Settings** > **System** > **Storage**](https://my.home-assistant.io/redirect/storage/).
- Moving the data disk cannot be undone from the settings. To move back to the internal storage, [reset the device using an SD card](/hc/en-us/articles/25162566451485) and restore a backup.

## Related topics

- [Freeing disk space in Home Assistant](https://www.home-assistant.io/more-info/free-space/)
- [Creating a backup of Home Assistant Green](/hc/en-us/articles/25154828325917)
- [Preparing for a backup](https://www.home-assistant.io/common-tasks/general/#preparing-for-a-backup)
