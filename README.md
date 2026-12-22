# Muse-AI

Hello, I am **Seoul**. This repository is where I share what I have built
with **Muse** as a personal assistant connected to my own Windows PC — not
merely a chat interface, but an assistant that can observe the condition of
my PC, assist me in inspecting it, and present its data in a live dashboard.

Everything shared here is based on a real setup that I use personally. It is
documented so that others may follow it using their own Muse account and
their own PC.

## What I Have Built

### Dashboard PC — Midnight Control

I built a **Dashboard PC Space** in Muse to monitor my Windows laptop in
real time, using a dark interface theme called Midnight Control. Its panels
include:

- **System Specs** — operating system, processor, graphics, memory, display,
  and storage & wireless presented in separate boxes
- **Storage** — free and used space on Local Disk (C:) and Data (D:)
- **Performance** — live Processor, Memory, and Disk Activity, together with
  an Uptime counter that updates every second
- **Network** — transmit/receive Link Speed, Wi-Fi signal, and Router /
  Internet / Muse latency
- **SSD Health** — temperature with Normal / Warm / Hot labels, wear, and
  SSD life used
- **Activity Log** — a searchable event log with a Clear button that resets
  automatically each time the PC boots

The live dashboard itself is private and is not shared publicly. What I share
is the explanation of how it works and the guide to building one.

### Connecting Muse to My PC

Behind the dashboard, Muse is connected directly to my PC through
**Tailscale and OpenSSH**. A read-only collector on the PC samples its
condition every 1–5 seconds. Muse then retrieves those samples over SSH
within my private Tailscale network and presents them as live data. Through
the same connection, Muse can also assist me in inspecting the PC — for
example, storage that is nearly full, startup programs that slow the system
down, or network status — without my having to open multiple applications
and check each one manually.

## What I Share in This Repository

| Resource | Description |
| --- | --- |
| [Dashboard PC — Midnight Control](guide/dashboard-pc/) | An explanation of the dashboard panels and how the dashboard works |
| [Dashboard PC Space Setup Guide (PDF)](guide/dashboard-pc/dashboard-pc-space-setup-guide.pdf) | Step-by-step instructions for building a similar dashboard, including a ready-to-copy main prompt for Muse |
| [Guide to Connecting Tailscale and OpenSSH](guide/tailscale-openssh/) | How to connect Muse to a Windows PC without using the PC password, with the firewall restricted to the Tailscale network |
| Installing Hermes *(coming soon)* | Notes on installing Hermes as a local executor on the PC |
| Ready-to-copy prompts *(coming soon)* | Tested prompts for Muse, such as prompts for building the dashboard and inspecting a PC |

The following are **not** shared: access to my live dashboard, credentials,
private keys, IP addresses, Wi-Fi names, usernames, or any other personal
data. All guides use placeholders, and each person performs the setup on
their own account and their own PC.

## Why I Share This

I originally built all of this for my own needs. However, the process —
particularly connecting Muse to a PC and building a real-time dashboard —
was not always straightforward, and many small details only became clear
after direct experimentation. This repository is a record of that process,
so that others who wish to build something similar do not need to start from
zero or repeat the same mistakes.

## Getting Started

1. Prepare your own Muse account and your own Windows PC.
2. Connect Muse to the PC through Tailscale and OpenSSH by following the
   [Guide to Connecting Tailscale and OpenSSH](guide/tailscale-openssh/).
3. Follow the [Dashboard PC Space Setup Guide](guide/dashboard-pc/) to
   build the dashboard, beginning with a read-only SSH test and then the
   ready-to-copy main prompt provided in the PDF.
4. Adjust the panels, colors, and update intervals to suit your needs.

## Security Principles

This setup grants Muse shell access to a PC. Security is therefore part of
the design, not an afterthought:

- **Never share** passwords, one-time codes, API keys, or SSH private keys
  with anyone, including an AI.
- **Do not publish personal data** in a public repository: Tailscale IP
  addresses, Windows usernames, Wi-Fi names (SSIDs), or the contents of
  private folders. Replace them with placeholders such as
  `<PC-TAILSCALE-IP>` and `<USERNAME>`.
- SSH access is restricted to the Tailscale network (`100.64.0.0/10`) rather
  than the public internet, and it uses an SSH key instead of the PC
  password.
- Understand the level of access being granted. A key placed in
  `administrators_authorized_keys` provides full administrator access. For
  lighter needs, a dedicated non-administrator Windows user is safer.
- The collector on the PC is read-only, and access can be revoked at any
  time by disabling the collector, removing the public key, or turning off
  OpenSSH or Tailscale.
- Always request confirmation before deleting files, installing programs, or
  changing important PC settings.

## Notes

- Official Muse availability varies by country. The guides in this
  repository do not alter any regional requirements or terms of service.
  Please use the account and official channels applicable to you.
- Product names and trademarks mentioned here belong to their respective
  owners. This repository is a personal and community record, not official
  Meta documentation.

## Contributing

If you have a tested guide, prompt, or improvement, please open an issue or
a pull request. Please ensure that it contains no personal data, keys, or
tokens before submitting it.
