# Guide to Connecting Tailscale and OpenSSH

This guide explains how to connect Muse directly to a Windows PC through a
private Tailscale network and OpenSSH terminal access, without opening a port
to the public internet and without requiring both devices to share the same
Wi-Fi network.

The connection path is:

**Muse → Tailscale → OpenSSH → Windows PC**

Once this path is working, Muse can read information from the PC and run
commands on it with the owner's permission. This is the prerequisite for
building the [Dashboard PC](../dashboard-pc/) described in this repository.

## Read the Guide

The complete step-by-step guide is available as a PDF:

**[Guide to Connecting Tailscale and OpenSSH (PDF)](tailscale-openssh-connection-guide.pdf)**

It covers:

- Understanding the shell access being granted before starting
- Choosing consciously between a standard Windows account and an
  administrator account, including the correct public-key file for each
- Installing Tailscale on the PC and enabling **Run unattended**
- Approving the Muse device in the owner's own tailnet
- Installing OpenSSH Server from an elevated, non-x86 PowerShell window
- Restricting the SSH firewall rule to the Tailscale address range
  (`100.64.0.0/10`)
- Installing the Muse public key and securing the authorized-keys file
- Verifying the connection with a ready-to-copy prompt and a `whoami` test
- Troubleshooting a full system drive, a missing `sshd` service, SSH
  timeouts, rejected keys, and firewall problems
- Temporarily disconnecting or permanently revoking access

## Security Notes

- Each person must use their own Muse account and their own Tailscale
  tailnet.
- Never send a PC password, one-time code, token, API key, or SSH private
  key to a chat. Only the Muse **public key** is installed on the PC.
- A key installed for an administrator account provides administrator-level
  shell access. For lighter needs, a dedicated standard Windows user is
  safer.
- The PC must be powered on, online, connected to Tailscale, and running the
  `sshd` service for the connection to work.
- Access can be disconnected or revoked at any time by the PC owner.

All personal values in the guide are placeholders, such as `<pc-name>`,
`<username>`, and `<muse-public-key>`. Replace them with your own values and
do not copy examples from another person's PC.

## Next Step

After the `whoami` verification succeeds, continue with the
[Dashboard PC Space Setup Guide](../dashboard-pc/) to build a real-time
dashboard for the connected PC.
