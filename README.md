# Visonic PowerMax Pro + Home Assistant

**Keep your existing alarm. Bring it into Home Assistant.**

A practical, photo-led installation guide for connecting a Visonic PowerMax Pro to a Raspberry Pi 4 using an FTDI USB-to-TTL cable. Retain the existing wireless sensors and monitor their states locally, without a mandatory cloud subscription.

> **Safety and responsibility:** Follow this guide at your own risk. The author accepts no responsibility for damage, injury, false alarms, or interruption of alarm or monitoring service. Before starting work, notify your alarm provider (if applicable) and place the system in service/maintenance mode. Follow the panel manual; use a qualified installer if you are unsure about the wiring or power supply.

**Tested setup:** PowerMax Pro · Raspberry Pi 4 · 9600 baud · 5 V adapter setting · Visonic 0.13.1.7 (pre-release) · PowerLink mode.

## Contents

1. [Hardware](#hardware)
2. [Install Home Assistant](#1-install-home-assistant)
3. [Wire the alarm](#2-wire-the-alarm-and-power-up)
4. [Configure Visonic](#3-install-and-configure-visonic)
5. [Enroll PowerLink](#4-enroll-powerlink-at-the-keypad)
6. [Verify the connection](#5-verify-the-connection)
7. [Smartphone notifications](#6-smartphone-notifications-and-automations)
8. [Remote access](#7-access-home-assistant-at-home-and-away)
9. [References](#references)

## Hardware

The reference installation uses this PowerMax Pro panel and FTDI USB-to-TTL cable.

<p align="center">
  <img src="images/01-powermax-pro.jpg" width="300" alt="Front view of the Visonic PowerMax Pro panel">
  &nbsp;&nbsp;
  <img src="images/cable.jpg" width="340" alt="FTDI USB-to-TTL cable used for the serial connection">
</p>

| Item | Product used |
| --- | --- |
| Raspberry Pi | [Raspberry Pi 4 Starter Kit, 4 GB — Webhallen](https://www.webhallen.com/se/product/393360-Raspberry-Pi-4-Starter-Kit-4GB) |
| Serial cable | [FTDI USB-to-TTL cable, 3.3/5 V — Electrokit](https://www.electrokit.com/ftdi-kabel-usb/ttl-3.3/5v-4-pin-rpi-5-3mbps) |
| Preparation | Computer and microSD card reader |

<img src="images/ftdi-leads.jpg" width="420" alt="Individual FTDI cable leads and separate three-pin plug">

## 1. Install Home Assistant

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to install **Home Assistant OS for Raspberry Pi 4/400** on the microSD card. Insert it into the Pi, connect Ethernet to your router and power on. Open `http://homeassistant.local:8123` on the same network and complete setup.

## 2. Wire the alarm and power up

> [!WARNING]
> Disarm the alarm, shut down and unplug the Pi, and disconnect the alarm mains supply and backup battery before opening the panel. If the alarm is hardwired to household electricity, ask an installer to disconnect it. Do not handle household electrical wiring.

Locate **PC/IP**, between **ZONES** and **DUAL RS-232**.

<img src="images/pc-ip-location.jpg" width="650" alt="PC/IP header between ZONES and DUAL RS-232">

With both devices unpowered, verify the panel pinout and set the adapter selector to **5 V** for the tested setup. The wider photo below shows the PC/IP connector in context, between the other panel ports.

<img src="images/05-pc-ip-connected.jpg" width="850" alt="Wider view of the PowerMax Pro ports, with black, blue and green leads connected at PC/IP">

Connect the three leads as shown in the photo.

| Cable lead | Panel signal |
| --- | --- |
| Black — GND | GND |
| Blue — RXD | TX |
| Green — TXD | RX |
| Red — VCC | **Not connected** |

With ZONES to the left, DUAL RS-232 to the right and PC/IP below the connector, the tested wiring uses the middle three positions of the row farther from the PC/IP label:

| Row | Left | | Middle | | Right |
| --- | --- | --- | --- | --- | --- |
| Farther from label | Unused | ⚫ GND | 🔵 Panel TX | 🟢 Panel RX | Unused |
| Nearer to label | Unused | Unused | Unused | Unused | Unused |

Leave the separate three-pin plug disconnected as well. Route the cable without pinching it. Restore the backup battery and close the enclosure safely, then restore mains power according to the panel manual. Confirm normal startup, connect USB to the Pi and power it on.

> [!NOTE]
> The 5 V setting worked on this panel; its electrical tolerance was not independently measured. Verify compatibility before connecting another revision.

## 3. Install and configure Visonic

Install **Visonic Intruder Alarm – PowerMax and PowerMaster Series** by davesmeghead from the Marketplace. The successful setup used pre-release **0.13.1.7**; enable pre-release selection if needed to find that version. See the [integration project](https://github.com/davesmeghead/visonic).

| Setting | Value |
| --- | --- |
| Connection | USB |
| USB device | FT232R USB UART |
| Baud rate | 9600 |
| Emulation mode | Powerlink Emulation |
| EPROM download code | Blank (default) |

Leave other settings at their defaults initially and keep remote arm/disarm disabled.

<img src="images/powerlink-emulation.jpg" width="380" alt="Visonic setup wizard with Powerlink Emulation selected">

## 4. Enroll PowerLink at the keypad

Wait for the integration to reach **Standard Plus**. Start at the normal disarmed alarm display.

1. Press the double-arrow key repeatedly until Installer Mode appears.
2. Press **i / OK** and enter your authorized installer code.
3. Navigate to **7. PROG. PWRLNK** and press **i / OK**.
4. Select **1: INSTALLERA**, press **i / OK** and confirm enrollment when prompted.
5. Exit installer mode normally.

| Program PowerLink | Install PowerLink |
| --- | --- |
| <img src="images/keypad-powerlink.jpg" width="320" alt="7. PROG. PWRLNK on the keypad"> | <img src="images/keypad-install.jpg" width="320" alt="1: INSTALLERA on the keypad"> |

## 5. Verify the connection

In Home Assistant, open **Developer Tools → States** and select the `alarm_control_panel` entity. Confirm that its `emulationmode` attribute is `powerlink`. Open and close a door or window and verify that the corresponding sensor state changes.

## 6. Smartphone notifications and automations

### Install the Companion app

Download the official Home Assistant app from the [Apple App Store](https://apps.apple.com/app/home-assistant/id1099568401) or [Google Play](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android). Connect your phone to home Wi-Fi, open the app, connect to your Home Assistant server, sign in and allow notifications.

### Create an automation

Automations are created **in Home Assistant itself**, either in a computer browser at `http://homeassistant.local:8123` or in the Companion app.

1. Open **Settings → Automations & scenes**.
2. Select **Create automation → Create new automation**.
3. Under **When**, add a **State** trigger. Select a door sensor and set the change from Closed to Open (`off` to `on`).
4. Under **Then do**, add an action to send a notification to your mobile device.
5. Enter a message such as “Front door opened” and save.

Open the door and check that your phone receives the notification. The same approach can be used for alarm activation, smoke detection, arming, disarming and low batteries using the appropriate entities or events. Each family member should connect the Companion app; add a notification action for each phone.

## 7. Access Home Assistant at home and away

**At home:** use `http://homeassistant.local:8123` or the Pi's local IP address on your home network. The Companion app connects to the same server.

**Away from home:** enable remote access through Home Assistant Link (formerly Cloud), or install Tailscale VPN on Home Assistant and your phone, join the same Tailscale network and connect the VPN before opening the app using the VPN-accessible server address. Avoid direct router port forwarding.

> [!IMPORTANT]
> This local connection does not replace professional alarm monitoring. The alarm backup battery does not power the Pi or router. Test notifications and remote access separately; they are not automatically configured by the Visonic integration.

## References

- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [Home Assistant installation on Raspberry Pi](https://www.home-assistant.io/installation/raspberrypi/)
- [Visonic integration by davesmeghead](https://github.com/davesmeghead/visonic)
- [Visonic integration wiki](https://github.com/davesmeghead/visonic/wiki)
- [Visonic hardware setup](https://github.com/davesmeghead/visonic/wiki/Hardware-Setup)
- [Home Assistant automation basics](https://www.home-assistant.io/docs/automation/basics/)
- [Companion app notifications](https://companion.home-assistant.io/docs/notifications/notifications-basic/)
- [Home Assistant remote access](https://www.home-assistant.io/docs/configuration/remote/)
- [Tailscale](https://tailscale.com/)

---

Independent community documentation. Not affiliated with Visonic or Home Assistant.
