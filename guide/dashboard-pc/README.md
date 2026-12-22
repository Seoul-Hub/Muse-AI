# Dashboard PC — Midnight Control

**System · Storage · Performance · Network · Activity**

This page presents the **Dashboard PC Space** in Muse: a dashboard for
monitoring a real Windows laptop, presented in a dark Midnight theme with
**Connected** and **Live** badges and real-time or periodic updates without
black flashes. The data is read from the owner's PC through Tailscale and
OpenSSH, and is then displayed in Muse on desktop, mobile, and widgets.

![Dashboard PC — Midnight Control](assets/dashboard-pc-showcase.png)

> The layout in the image above follows the actual dashboard, but all values
> shown in it are sample data. The figures on the actual dashboard are live
> data from the owner's PC and change according to the condition of the PC.

## Dashboard Panels

| Panel | What it displays |
| --- | --- |
| **System Specs** | Separate boxes for Operating System, Processor, Graphics, Memory, Display, and Storage & Wireless |
| **Storage** | Local Disk (C:) and Data (D:), with free space, used space, total capacity, percentage, and a progress bar |
| **Processor** | Live CPU usage percentage |
| **Memory** | Live RAM usage percentage |
| **Disk Activity** | Live disk activity |
| **Uptime** | The time the PC was powered on and how long it has been online, in hours:minutes:seconds format, updating every second |
| **Network** | Wi-Fi connection status, transmit/receive Link Speed, signal, and Router / Internet / Muse latency |
| **SSD Health** | Health status, temperature with Normal / Warm / Hot labels, wear, and SSD life used |
| **Activity Log** | A timestamped, searchable log with a Clear button and confirmation, resetting automatically each time the PC boots |

## System Specifications

The specifications of the laptop monitored by this dashboard are as follows:

| Component | Detail |
| --- | --- |
| Laptop | MSI GF63 Thin 11UCX |
| Operating System | Windows 11 Home Single Language 64-bit |
| Processor | Intel Core i5-11260H, 6 cores / 12 threads |
| Graphics | NVIDIA GeForce RTX 2050 4 GB VRAM + Intel UHD Graphics |
| Memory | 16 GB DDR4-3200 |
| Display | 1920×1080, 144 Hz |
| Storage | Samsung NVMe SSD 476.9 GB |
| Wireless | Intel Wi-Fi 6 AX201 |

## Real-Time Updates

All dynamic statistics are updated periodically through a read-only collector
on the PC. Display updates are partial: only the figures that have changed
are updated, without a full re-render.

| Data | Collector interval |
| --- | --- |
| Processor, Memory, Disk Activity, Storage, IP | 1 second |
| Network: SSID, Link Speed, Signal, latency | 2 seconds |
| SSD Health: temperature, wear, status | 5 seconds |
| Uptime | Updates locally every second |
| System Specs | Full check, as the hardware is static |

The SSD Temperature color follows its temperature: **Normal** below 55°C
(green), **Warm** from 55–69°C (yellow), and **Hot** at 70°C and above
(red).

The Activity Log records important events with tags such as `[system]`,
`[live]`, `[check]`, `[network]`, `[storage]`, and `[ssd]`. The log resets
each time the PC boots, can be searched through the search box, and can be
cleared manually with the Clear button. Real-time live updates do not write
to the Activity Log.

## How It Works

```text
Read-only collector on the Windows PC
        ↓  local samples every second
Live relay + periodic full checks via Tailscale SSH
        ↓
Snapshots stored in Muse
        ↓
Dashboard PC Space — Midnight Control, Live
```

The collector runs as a Scheduled Task on the PC and only reads Windows
counters. Muse retrieves its samples over SSH within the owner's Tailscale
network, so the dashboard does not require exposing the PC to the public
internet.

## Setup Guide

To build a dashboard like this on your own PC, please follow the complete
guide:

📘 **[Dashboard PC Space Setup Guide (PDF)](dashboard-pc-space-setup-guide.pdf)**

The initial requirements for that guide are as follows: Tailscale is already
connected between Muse and the target PC, the OpenSSH Server on the PC is
already active, and both the PC and the Muse account belong to the person
who will use the dashboard. The Tailscale and OpenSSH connection itself is
not covered in that PDF; it is covered separately in the
[Guide to Connecting Tailscale and OpenSSH](../tailscale-openssh/).

## Privacy and Security

- This live dashboard belongs to the PC owner only and is not shared
  publicly. This page presents only its features and general specifications;
  the Wi-Fi name, IP addresses, username, and hostname are not published.
- Access to the PC is provided only through the owner's Tailscale network,
  using an SSH key — not the PC password, and not from the public internet.
- The collector is read-only. Access can be revoked at any time by disabling
  the collector Scheduled Task, removing the public key, or turning off
  OpenSSH or Tailscale.
- Anyone who would like a similar dashboard should set it up on their own
  Muse account and their own PC, following the guide above.

---

Part of [Muse-AI](../../README.md) — a collection of guides on using Muse as
a personal assistant connected to one's own PC.
