---
title: 'Setting Up a Free Oracle Cloud (OCI) Server'
date: 2026-09-18
last_modified_at: 2026-12-11
permalink: /posts/2026/09/free-oci-server-setup/
excerpt: 'A step-by-step, screenshot-heavy guide to launching an Always Free Ubuntu ARM server on Oracle Cloud Infrastructure, giving it a public IP, and logging in over SSH.'
tags:
  - cloud
  - oracle-cloud
  - linux
  - tutorial
---

Oracle Cloud Infrastructure (OCI) has one of the most generous free tiers around. Its **Always Free** Ampere (ARM) instances give you a small but capable always-on server for nothing.

I use mine as a personal self-hosted stack:

- **[NetBird](https://netbird.io)**, a WireGuard-based mesh VPN that ties my devices together, with this server as its always-reachable public anchor
- **[OmniRoute](https://github.com/cheaper-inference/OmniRoute)**, which routes my requests across AI model providers
- **[Open WebUI](https://openwebui.com)**, a self-hosted chat interface for those models
- **A [Hermes](https://github.com/nousresearch/hermes-agent) instance**, which I can reach only from inside my NetBird network and not from the public internet

Two things make a free OCI box a good fit for this. It has a **public IP**, which NetBird needs so that peers can find each other, and **12 GB of RAM** is plenty for a handful of lightweight services. This guide covers the first half of the job, getting the server itself ready: creating the instance, giving it a public IP address, connecting over SSH and adding your own user account. Installing the services on top comes afterward.

**What it costs:** usually nothing. Free-tier ARM capacity is often full in popular regions, though, and then instance creation fails with an *"Out of capacity"* error. If that happens, upgrade the account to **Pay As You Go**, which takes a one-time charge of about **$10**. Paid accounts get priority for capacity, and Always Free resources stay free after the upgrade.
{: .notice--info}

**What you'll need:**

- An Oracle Cloud account (sign-up asks for a credit card to verify your identity)
- About 20–30 minutes
- A terminal: Terminal on macOS/Linux, or PowerShell on Windows

---

## Step 0: Create an account and sign in

Go to [oracle.com](https://www.oracle.com), click the account icon in the top right, then create an Oracle Cloud account or **Sign in to Cloud**.

![Oracle homepage with the Cloud Account menu open and the sign-in option circled](/images/oci-setup/step-01.png)

## Step 1 (optional): Upgrade to Pay As You Go (one-time ~$10)

Skip this step for now and come back to it only if Step 2 fails with an *"Out of capacity"* error.

Open the **navigation menu** (the ☰ icon in the top left), then go to **Billing & Cost Management → Upgrade and Manage Payment**.

![Navigation menu with Billing & Cost Management highlighted](/images/oci-setup/step-02.png)
![Upgrade and Manage Payment option](/images/oci-setup/step-03.png)

Add a credit card and follow the prompts to upgrade to **Pay As You Go**.

**Heads up:** a Pay As You Go account *can* be billed if you create resources outside the Always Free limits. Keep to the shape and settings in this guide, and consider setting a budget alert under **Billing & Cost Management → Budgets**.
{: .notice--warning}

## Step 2: Create the instance

Open the **navigation menu**, then go to **Compute → Instances**.

![Navigation menu, Compute section, Instances link](/images/oci-setup/step-04.png)

Click **Create Instance**.

![Create Instance button on the Instances page](/images/oci-setup/step-05.png)

### 2.1 Basic information

Give the instance a name (optional, but it helps once you have more than one).

![Instance name field](/images/oci-setup/step-06.png)

Scroll down to **Image** and choose **Ubuntu**:

![Image selection with Ubuntu chosen](/images/oci-setup/step-07.png)

Select **Canonical Ubuntu 26.04**, then click **Select Image**.

![Canonical Ubuntu 26.04 image selected](/images/oci-setup/step-08.png)

Next, under **Shape**, click **Change shape → Virtual Machine → Ampere**.

![Change shape dialog with Virtual Machine and Ampere selected](/images/oci-setup/step-09.png)

Scroll down to **VM.Standard.A1.Flex** (labeled *Always Free-eligible*). Set **Number of OCPUs = 2**, the current free maximum, which comes with 12 GB of memory. Click **Select shape**.

![VM.Standard.A1.Flex shape with 2 OCPUs and 12 GB memory](/images/oci-setup/step-10.png)

Click **Next** in the bottom right.

![Next button](/images/oci-setup/step-11.png)

### 2.2 Security

Nothing to change here. Click **Next**.

### 2.3 Networking

Choose **Create new virtual cloud network** and **Create new public subnet**. The only reason to pick an existing network is if you want this instance on the same network as another one.

![Primary VNIC settings with new VCN and new public subnet selected](/images/oci-setup/step-12.png)

At the bottom, under **Add SSH keys**, keep *Generate a key pair for me* and click **Download private key**.

**Don't skip the download.** You need this private key to log in to the server, and Oracle won't show it to you again. Store it somewhere safe and don't share it.
{: .notice--danger}

![Add SSH keys section with the Download private key button](/images/oci-setup/step-13.png)

Click **Next**.

### 2.4 Storage

The defaults are fine, so skip this section. Click **Create** in the bottom right.

![Create button](/images/oci-setup/step-14.png)

Provisioning takes a minute or two. If you get an *"Out of capacity"* error, either try again later or do [Step 1](#step-1-optional-upgrade-to-pay-as-you-go-one-time-10) and retry.

## Step 3: Give the instance a public IPv4 address

To reach the server from your own computer, it needs a public IP. Go to **Navigation → Compute → Instances**:

![Navigation to Compute, then Instances](/images/oci-setup/step-15.png)

Click the name of your instance. It may need to finish provisioning first.

![Instance list with the instance name highlighted](/images/oci-setup/step-16.png)

Open the **Networking** tab, scroll down to **Attached VNICs** and click the VNIC name.

![Networking tab on the instance page](/images/oci-setup/step-17.png)
![Attached VNICs list with the primary VNIC highlighted](/images/oci-setup/step-18.png)

Open the **IP administration** tab, click the **⋯** menu on the primary IP and choose **Edit**.

![IP administration tab with the actions menu circled](/images/oci-setup/step-19.png)
![Edit option in the actions menu](/images/oci-setup/step-20.png)

Select **Ephemeral public IP** and click **Update**.

![Ephemeral public IP selected, with the Update button](/images/oci-setup/step-21.png)

An *ephemeral* IP is free and stays attached as long as the instance exists, but it can change if you terminate and recreate the instance. If you need an address that never changes, use a *reserved* public IP instead.
{: .notice}

Go back to **Instances → your instance**, scroll down to **Instance access**, and copy the **Public IP address**. The default username is `ubuntu`.

![Instance access section showing the public IP address and username ubuntu](/images/oci-setup/step-22.png)

## Step 4: Connect over SSH

On your own computer, open a terminal (Terminal, PowerShell or Command Prompt) and run:

```bash
ssh -i /path/to/your-private-key.key ubuntu@<PUBLIC_IP>
```

For example:

```bash
ssh -i ~/Downloads/ssh-key-2026-12-11.key ubuntu@203.0.113.10
```

**Permissions error on macOS/Linux?** If SSH complains that the key is *"unprotected"*, lock down its permissions first: `chmod 400 /path/to/your-private-key.key`.
{: .notice--info}

Type `yes` the first time SSH asks you to confirm the host. Once you're in, you should see the Ubuntu welcome banner:

![Ubuntu 26.04 welcome banner after logging in over SSH](/images/oci-setup/step-23.png)

To transfer files, use `sftp` with the same arguments, or `scp`:

```bash
sftp -i /path/to/your-private-key.key ubuntu@<PUBLIC_IP>
```

## Step 5 (optional): Create your own user with password login

Logging in with the `.key` file every time gets tedious, especially from several machines. These steps create a normal user that can log in with a password. **Run all of them on the server, while connected over SSH.**

### 5.1 Create the user

Replace `username` with the account name you want:

```bash
sudo adduser username
```

You'll be asked to set and confirm a **password**. The remaining fields (Full Name, Room Number, etc.) are optional; press <kbd>Enter</kbd> to skip them.

### 5.2 Grant sudo privileges

```bash
sudo usermod -aG sudo username
```

### 5.3 Enable password authentication for SSH

By default, Ubuntu cloud images turn off password logins. Find every place the setting appears:

```bash
sudo grep -Rni '^[[:space:]]*PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

Open each file it lists (for example with `sudo nano <file>`) and change `PasswordAuthentication no` to `PasswordAuthentication yes`. Then check the config for errors and reload SSH:

```bash
sudo sshd -t          # prints nothing if the config is valid
sudo systemctl reload ssh
```

**Security note:** any server with a public IP gets constant automated login attempts. If you turn on password login, pick a long, unique password. A safer option is to keep key-only login and copy your own public key to the new user with `ssh-copy-id`.
{: .notice--warning}

### 5.4 Verify

Type `exit` to log out, then log back in as the new user. No key file is needed:

```bash
ssh username@<PUBLIC_IP>
```

Enter the password you set, and you're in.

---

## Wrapping up

You now have an Ubuntu ARM server with 2 OCPUs and 12 GB of RAM running in the cloud, free of charge. A good first step is to bring it up to date:

```bash
sudo apt update && sudo apt upgrade -y
```

From here you can host a website, run long jobs, or use it as a remote development machine. To serve traffic on ports such as 80 or 443, you'll also need to open them in the subnet's **Security List** in OCI and in the server's own firewall.
