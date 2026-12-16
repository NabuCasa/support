---
zendesk:
  article_id: 41116353548829
  name: Requiring client certificates for remote access
  position: 55
  labels: cloud, link
---

From Home Assistant 2026.12, you can require a client certificate for remote access through Home Assistant Link. Only devices with a certificate you created can open your remote access URL. Every other device gets a closed connection instead of the login page. This is also known as mutual TLS (mTLS).

Your remote access URL is listed in public certificate logs (see [Remote access - security aspects](/hc/en-us/articles/26508882007581/)). Bots and scanners can find it there. When you require client certificates, they can't reach your login page, because they don't have one of your certificates.

Client certificates are a supported feature for experts who already create and manage their own certificates. For most setups, a strong password and two-factor authentication give good protection on their own. For more ways to protect your system, see [Securing your Home Assistant](https://www.home-assistant.io/docs/configuration/securing/).

{% hazard "notice" %}

**Risk of locking yourself out**

When a device's certificate expires, that device loses remote access until you create a new certificate for it. When your certificate authority (CA) expires, all your devices lose remote access. If Home Assistant also serves HTTPS itself, an expired CA blocks local access too, and recovery mode doesn't let you back in. Getting back in then requires SSH or Samba access to the Home Assistant host, set up before you turn this on. Our support team can point you to the [recovery steps](#if-you-lose-access-to-home-assistant), but can't recover your system for you.

{% endhazard %}

## Prerequisites

- Home Assistant 2026.12 or later.
- Home Assistant Link with [remote access](/hc/en-us/articles/26474279202973/) turned on.
- A computer with OpenSSL 3.
- SSH or Samba access to the Home Assistant host. [Step 1](#step-1-prepare-a-way-back-in) shows how to set it up.

## What this setting affects

{% image "/static/img/cloud/client-certificates-what-it-affects.png" "Home Assistant at the top. One dotted line runs down from it and branches to a smart speaker for Alexa and Google Assistant, a laptop for your local address, and a phone for remote access. Only the phone's branch passes through a padlock marked certificate required." %}

- **Remote access through Home Assistant Link:** requires a client certificate.
- **Amazon Alexa, Google Assistant, and other Home Assistant Link features:** work as before. The setting only applies to remote access.
- **Webhooks:** Most keep working.
  - Webhooks you create in the automation editor use a `hooks.nabu.casa` address and keep working.
  - Most integrations that receive webhooks, such as Twilio and IFTTT, keep working. Some, especially from the Marketplace, may not.
  - The Home Assistant app keeps sending updates as before.
  - Webhooks sent to your remote access URL (a `ui.nabu.casa` address or your custom domain) stop working.
- **Your local address:** works as before, without a certificate. If Home Assistant serves HTTPS itself (**SSL certificate path** is set), setting the **SSL peer certificate path** makes local connections require a client certificate too.

## Before you turn this on

- **You manage the certificates.** When a device's certificate expires, that device can no longer connect remotely until you create a new certificate for it. When your certificate authority (CA) expires, all your device certificates stop working. Note the expiry dates and renew in time.
- **Locking out one device means replacing all certificates.** If a device is lost or stolen, create a new CA and new certificates for your other devices.
- **If Home Assistant can't load your CA file,** the result depends on your setup:
  - **Home Assistant doesn't serve HTTPS itself** (**SSL certificate path** is empty): a repair appears and remote access stays off. Fix the file, or use the repair to turn off the client certificate requirement.
  - **Home Assistant serves HTTPS itself:** Home Assistant blocks all connections, local and remote. To get back in, follow [If you lose access to Home Assistant](#if-you-lose-access-to-home-assistant).
- **iPhone and iPad:** The Home Assistant app supports client certificates. Widgets and Apple Watch complications may not update in the background while you're away from home.

### Step 1: Prepare a way back in

Set this up first, so you can recover if your certificates stop working.

1. Create a full backup, and check that it's stored as your [off-site backup](/hc/en-us/articles/26294320337181) with Home Assistant Link.
2. Set up SSH or Samba access to the Home Assistant host:
   - **SSH:** for example with the [Terminal & SSH app](https://www.home-assistant.io/common-tasks/os/#installing-and-using-the-ssh-app). You can edit files and restart Home Assistant from the command line.
   - **Samba:** with the [Samba share app](https://www.home-assistant.io/common-tasks/os/#installing-and-using-the-samba-share-app). You can edit files from your computer. To restart Home Assistant afterwards, you need to restart the device it runs on.
3. From another computer, connect to the host over SSH or open the Samba `config` share to check that it works.

{% callout "important" %}

The web terminal in the Terminal & SSH app runs inside Home Assistant, so it stops working when you're locked out. Use SSH or Samba from another computer instead.

{% endcallout %}

### Step 2: Create a certificate authority and client certificates

You need three kinds of files:

- `ca.key`: The private key of your CA. It signs your device certificates. Keep it on the computer where you created it, with a backup somewhere safe. Anyone with this file can create certificates that Home Assistant accepts.
- `ca.crt`: The public certificate of your CA. This file goes to Home Assistant.
- One `.p12` file per device, for example `phone.p12`. It holds that device's certificate and key, protected with a password.

{% image "/static/img/cloud/client-certificates-files.png" "Your computer, Home Assistant, and a phone standing for each device, joined by dotted lines. Each has its file: ca.key stays on your computer, ca.crt goes to Home Assistant and checks the others, and phone.p12 is one per device." %}

The commands below use OpenSSL 3 on macOS or Linux. On Windows, run them in [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install). Run them on your own computer, not on the Home Assistant host, so the CA key stays off the system that trusts it. The commands create ECDSA keys, which work on Apple devices as well as Android.

1. Create the CA, valid for 10 years:

   ```bash
   mkdir -p ~/ha-certs && cd ~/ha-certs

   openssl ecparam -name prime256v1 -genkey -noout -out ca.key

   openssl req -x509 -new -key ca.key -days 3650 \
     -subj "/CN=My Home Assistant CA" \
     -addext "basicConstraints=critical,CA:TRUE" \
     -addext "keyUsage=critical,keyCertSign,cRLSign" \
     -out ca.crt
   ```

2. Create a certificate for a device, valid for 2 years. Replace `phone` and `My phone` with a name for each device:

   ```bash
   cd ~/ha-certs
   printf "basicConstraints=CA:FALSE\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=clientAuth\n" > client.ext

   openssl ecparam -name prime256v1 -genkey -noout -out phone.key

   openssl req -new -key phone.key -subj "/CN=My phone" -out phone.csr

   openssl x509 -req -in phone.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
     -days 730 -extfile client.ext -out phone.crt

   openssl pkcs12 -export -in phone.crt -inkey phone.key -name "My phone" -out phone.p12
   ```

   The last command asks for a password for the `.p12` file. Use a strong password and store it in a password manager.

   For devices on iOS 17, iPadOS 17, macOS 14, or older, add `-certpbe PBE-SHA1-3DES -keypbe PBE-SHA1-3DES -macalg sha1` to the last command. Without these options, those versions can't open the `.p12` file and report a wrong password.

3. Repeat the previous step for each device.

### Step 3: Copy the CA certificate to Home Assistant

Copy `ca.crt` into your Home Assistant configuration folder, for example to `/config/mtls/ca.crt`. You can use the File editor or Samba share app for this. The File editor shows the configuration folder as `/homeassistant`, which is the same folder as `/config`.

### Step 4: Turn on the client certificate requirement

Make this change from your local address, so you keep access while you test.

If Home Assistant serves HTTPS itself, first install a certificate in the browser or app you're using, as described in [Step 5](#step-5-install-the-certificates-on-your-devices). Without it, you can't reconnect after the restart to confirm the change, and Home Assistant goes back to the previous settings.

1. In Home Assistant, go to [**Settings** > **System** > **Network**](https://my.home-assistant.io/redirect/network/).
2. Under **HTTP server**, expand **SSL/TLS**.
3. In **SSL peer certificate path**, enter the path to your CA certificate, for example `/config/mtls/ca.crt`.
4. Turn on **Require client certificates for remote access**.
5. Select **Save**. Home Assistant restarts to apply the settings.
6. After the restart, confirm the change when Home Assistant asks. If you don't confirm in time, Home Assistant goes back to the previous settings.

### Step 5: Install the certificates on your devices

Each device gets its own `.p12` file. On a device, the Home Assistant app and each browser need the certificate installed separately.

- **Home Assistant app (Android, iPhone, iPad, Mac):** Import the `.p12` file as described in [TLS client authentication](https://companion.home-assistant.io/docs/getting_started/#tls-client-authentication).
- **Browsers:** Import the `.p12` file into the certificate store of the operating system or browser. When you open your remote access URL, the browser asks which certificate to use.

### Step 6: Test the connection

Test from outside your home network, for example on mobile data. On your home network, the Home Assistant app uses your local address.

- **Device with a certificate:** You see the login page after choosing the certificate.
- **Device without a certificate:** Opening your remote access URL shows a connection error instead of the login page.

{% image "/static/img/cloud/client-certificates-testing.png" "Two phones. The one with a certificate shows the login page and a green tick. The one without a certificate shows a warning and a cross." %}

If a device without a certificate still reaches the login page, check that you saved the setting in Step 4.

## Renewing or replacing certificates

- **A device certificate expired or is about to expire:** If your CA is still valid, create a new certificate for that device, as in Step 2, and import the new `.p12` file.
- **Your CA expired, or a device is lost or stolen:** Create a new CA and new certificates for your devices, replace `ca.crt` in Home Assistant, restart Home Assistant, and import the new `.p12` files. All old certificates stop working.

{% image "/static/img/cloud/client-certificates-expiry.png" "A ten-year timeline. Your CA is one bar across all ten years. Each device certificate lasts two years, with a marker every two years to create a new device certificate." %}

## Turning it off

1. Go to [**Settings** > **System** > **Network**](https://my.home-assistant.io/redirect/network/) and expand **SSL/TLS** under **HTTP server**.
2. Turn off **Require client certificates for remote access** and select **Save**.
3. After the restart, confirm the change when Home Assistant asks.

If Home Assistant serves HTTPS itself, also clear **SSL peer certificate path** to stop requiring certificates on local connections.

## If you lose access to Home Assistant

If only a device's certificate expired, create a new one as described in [Renewing or replacing certificates](#renewing-or-replacing-certificates). You don't need the steps below.

If you can't reach Home Assistant in the browser or app, for example because your CA expired, remove the CA setting directly on the Home Assistant host. This edits an internal Home Assistant file, so use it only as a last resort. Home Assistant stores these HTTP settings itself, so editing `configuration.yaml` doesn't change them. Our support team can point you to these steps, but can't do them for you.

{% image "/static/img/cloud/client-certificates-way-back-in.png" "Another computer joined to Home Assistant by a solid line marked SSH or Samba. A padlock beside Home Assistant is marked certificates expired." %}

1. From another computer, connect to the Home Assistant host over SSH or Samba, as set up in [Step 1](#step-1-prepare-a-way-back-in).
2. Make a backup copy of the file `/config/.storage/http`:
   - **SSH:** run this command:

     ```bash
     cp /config/.storage/http /config/http.backup
     ```

   - **Samba:** open the `config` share, then the `.storage` folder, and copy the `http` file to your computer. If you don't see the folder, show hidden files in your file manager.
3. Open the original `http` file in a text editor. The file is in JSON format.
4. Under `data` > `stable`, remove the `ssl_peer_certificate` line. If it was the last entry in that block, also remove the comma at the end of the line before it, so the JSON stays valid.
5. Save the file and restart Home Assistant:
   - **SSH:** run this command:

     ```bash
     ha core restart
     ```

   - **Samba:** restart the device that runs Home Assistant.

After the restart, you can reach Home Assistant without a client certificate. To use client certificates again, start from Step 2 with a new CA and new device certificates.

## Related topics

- [Remote access - security aspects](/hc/en-us/articles/26508882007581/)
- [Remote access - limitations](/hc/en-us/articles/26523862491165/)
- [Enabling remote access to Home Assistant](/hc/en-us/articles/26474279202973/)
- [Securing your Home Assistant](https://www.home-assistant.io/docs/configuration/securing/)
- [HTTP integration documentation](https://www.home-assistant.io/integrations/http/)
