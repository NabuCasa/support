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

The USB ports on Home Assistant Green are USB 2.0 by design. USB 3.0 gives off radio noise in the 2.4 GHz band, which interferes with Zigbee and Thread. Once the data disk is on USB, everything Home Assistant writes goes through this slower connection, including the database, apps, and backups. A large or busy installation can become slow and less reliable, whichever drive you use.

- To use an external USB drive without moving the data disk, add it as a backup location. In Home Assistant, go to [**Settings** > **System** > **Storage**](https://my.home-assistant.io/redirect/storage/).
- To move the data disk back to the internal storage, [reset the device using an SD card](/hc/en-us/articles/25162566451485) and restore a backup. You can't undo the move from the settings.

## Related topics

- [Freeing disk space in Home Assistant](https://www.home-assistant.io/more-info/free-space/)
- [Creating a backup of Home Assistant Green](/hc/en-us/articles/25154828325917)
- [Preparing for a backup](https://www.home-assistant.io/common-tasks/general/#preparing-for-a-backup)
