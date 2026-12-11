---
title: 'Setting Up an NVIDIA DGX Spark with UPS Protection'
date: 2026-09-24
permalink: /posts/2026/09/dgx-spark-setup/
excerpt: 'First-boot setup for a DGX Spark, plus how to wire up a UPS with Network UPS Tools (NUT) so the machine shuts down cleanly when the power goes out.'
tags:
  - dgx-spark
  - linux
  - ups
  - tutorial
---

**Contents**

* TOC
{:toc}

This is how I set up my NVIDIA DGX Spark: getting it onto the network, then adding a UPS so a sudden power outage can't corrupt the disk. The UPS half uses [Network UPS Tools (NUT)](https://networkupstools.org) to watch the battery and shut the machine down gracefully.

## Before you start: consider a UPS

A UPS protects against filesystem corruption if the power cuts out suddenly. I bought [this one from Amazon](https://a.co/d/0e3f63Wx), a CyberPower CP850PFCLCDa. When choosing one, look for:

- **Pure sine wave output**, which is recommended for power supply compatibility.
- **Enough power capacity** for the DGX Spark's 240W power supply.
- **Enough battery runtime** for a graceful shutdown.
- **USB monitoring**, so it can report outages and trigger an automatic shutdown.
- **Linux compatibility**, meaning it is supported by NUT.
- **A replaceable battery**, which extends the UPS's lifespan.
- **Automatic Voltage Regulation (AVR)**, which compensates for voltage fluctuations.

**USB-C Note:** The DGX Spark has no USB-A ports, but the UPS ships with a USB-B to USB-A cable. I needed a USB-C male to USB-A female adapter for the monitoring connection. A USB-B to USB-C data cable would let you connect directly with no adapter.
{: .notice--warning}

## Connecting for the first time

After powering on, **double-press the power button quickly** to start a temporary setup hotspot. Wait for the hotspot to appear (its name, hostname and password come with the device), join it from your phone or computer, and follow the guided steps in your browser at `http://<hostname>.local`.

To change WiFi later, use `nmcli`:

```bash
sudo nmcli d wifi connect <wifi_name> password <password>
```

If you'd rather not attach a monitor and keyboard, connect over SSH. This only works once you're on the same WiFi network (or on the setup hotspot). The username is whatever you chose during initial setup:

```bash
ssh <username>@<hostname>.local
```

## Install UPS detection

Install NUT and the USB library, then scan for the UPS:

```bash
sudo apt update
sudo apt install nut libusb-1.0-0-dev
sudo nut-scanner -U
```

The scanner prints the UPS's driver, vendor ID and product ID. Use those values in the next step.

### Define the UPS

```bash
sudo nano /etc/nut/ups.conf
```

Add the following. It ignores the UPS's own low-battery flag and shuts down at **50% charge or 15 minutes of runtime remaining**, whichever comes first (`runtime.low` is in seconds):

```ini
[cyberpower]
    driver = usbhid-ups
    port = auto
    vendorid = 0764
    productid = 0601
    desc = "CyberPower CP850PFCLCDa"
    ignorelb
    override.battery.charge.low = 50
    override.battery.runtime.low = 900
```

### Run NUT standalone

NUT can run across a network, but a single machine only needs standalone mode:

```bash
sudo nano /etc/nut/nut.conf
```

```ini
MODE=standalone
```

### Check the driver and server

```bash
sudo upsdrvctl start
sudo upsd
sudo systemctl restart nut-server
sudo systemctl status nut-server --no-pager
```

If any of these show errors, paste them into your preferred chatbot. The causes are usually a wrong vendor/product ID or a permissions problem.

### Set up the monitor user

Generate a random password:

```bash
openssl rand -hex 24
```

Then edit the users file:

```bash
sudo nano /etc/nut/upsd.users
```

```ini
[upsmon]
    password = YOUR_PASSWORD
    upsmon primary
```

Lock the file down so only root and the `nut` group can read it:

```bash
sudo chown root:nut /etc/nut/upsd.users
sudo chmod 640 /etc/nut/upsd.users
```

### Configure upsmon

```bash
sudo nano /etc/nut/upsmon.conf
```

Make sure it contains the following, with `YOUR_PASSWORD` exactly matching the one in `upsd.users`:

```ini
MONITOR cyberpower@localhost 1 upsmon YOUR_PASSWORD primary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POWERDOWNFLAG /etc/killpower
FINALDELAY 5
```

### Restart and verify

```bash
sudo systemctl restart nut-driver@cyberpower.service
sudo systemctl restart nut-server
sudo systemctl restart nut-monitor

systemctl status nut-driver@cyberpower.service --no-pager
systemctl status nut-server --no-pager
systemctl status nut-monitor --no-pager
```

Then ask NUT for the UPS status:

```bash
upsc cyberpower@localhost ups.status
```

It should return `OL` (online). To test an outage, follow the monitor's log and unplug the UPS from the wall:

```bash
sudo journalctl -fu nut-monitor
```

You should see the status change to `OB` (on battery). Plug it back in and it returns to `OL`.

## Configure shutdown conditions

The charge and runtime thresholds are already set in `ups.conf`. You can confirm NUT picked them up:

```bash
upsc cyberpower@localhost | grep -E 'battery.charge.low|battery.runtime.low'
```

On top of those, I want a timer: if the UPS has been on battery for **10 minutes**, shut down regardless of charge. That's handled by `upssched`. Check that it's installed:

```bash
which upssched
```

### Tell upsmon to use it

Add this to `/etc/nut/upsmon.conf`:

```ini
NOTIFYCMD /usr/sbin/upssched
NOTIFYFLAG ONLINE SYSLOG+EXEC
NOTIFYFLAG ONBATT SYSLOG+EXEC
NOTIFYFLAG LOWBATT SYSLOG
```

### Set the 600-second timer

```bash
sudo nano /etc/nut/upssched.conf
```

```ini
CMDSCRIPT /usr/local/sbin/upssched-cmd

PIPEFN /run/nut/upssched.pipe
LOCKFN /run/nut/upssched.lock

AT ONBATT cyberpower@localhost START-TIMER shutdown-timer 600
AT ONLINE cyberpower@localhost CANCEL-TIMER shutdown-timer
```

Here is how it behaves:

```text
ONBATT
  └── start 600-second timer
         ├── power returns before 600 s
         │      └── cancel timer
         └── still out after 600 s
                └── run "shutdown-timer"
```

### Create the timer command

```bash
sudo nano /usr/local/sbin/upssched-cmd
```

```sh
#!/bin/sh
case "$1" in
    shutdown-timer)
        logger -t upssched "UPS has been on battery for 10 minutes; initiating forced shutdown"
        /sbin/upsmon -c fsd
        ;;
esac
```

Make it executable:

```bash
sudo chmod 755 /usr/local/sbin/upssched-cmd
```

`upsmon -c fsd` tells NUT to start a forced shutdown, which runs the `SHUTDOWNCMD` from earlier.

### Final restart and check

```bash
sudo systemctl restart nut-driver@cyberpower.service
sudo systemctl restart nut-server
sudo systemctl restart nut-monitor
```

Check all three services with `systemctl status ... --no-pager` as before, then:

```bash
upsc cyberpower@localhost | grep -E 'battery.charge:|battery.charge.low:|battery.runtime:|battery.runtime.low:|ups.status:'
```

On a healthy, fully charged setup you should see something like:

```text
battery.charge: 100
battery.charge.low: 50
battery.runtime: <seconds the battery can last>
battery.runtime.low: 900
ups.status: OL
```

From here the DGX Spark will shut itself down cleanly if the power is out for 10 minutes, or sooner if the battery drops to 50% or 15 minutes of runtime.
