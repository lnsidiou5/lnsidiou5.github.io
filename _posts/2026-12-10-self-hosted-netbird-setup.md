---
title: 'Self-Hosting NetBird on a Free Oracle Cloud Server'
date: 2026-12-10
permalink: /posts/2026/12/self-hosted-netbird-setup/
excerpt: 'Host your own NetBird server on an Oracle Cloud VM, open the right ports, connect your devices, give them short names, and SSH between them from anywhere.'
tags:
  - netbird
  - vpn
  - oracle-cloud
  - linux
  - tutorial
---

**Contents**

* TOC
{:toc}

I originally used [Tailscale](https://tailscale.com/docs/install) to link my servers and home server together, but I recently took the time to set up a self-hosted alternative mesh VPN, and this post covers how.

[NetBird](https://netbird.io) is a WireGuard-based mesh VPN: every device you enroll gets a private IP and can reach the others directly, from anywhere. This is how I run my own NetBird server on a small cloud VM, so my home server and DGX Spark are reachable over SSH without exposing anything else to the internet.

I run this on the free Ubuntu server from my [Oracle Cloud setup post](/posts/2026/09/free-oci-server-setup/), but any Ubuntu VM with a public IP works. The Oracle-specific parts are only the firewall steps.

## 1. Open the ports

NetBird's server needs three ports reachable from the internet:

| Port | Protocol | Purpose |
| ----- | ----- | ----- |
| 80 | TCP | HTTP (certificate issuance) |
| 443 | TCP | Dashboard and API over HTTPS |
| 3478 | UDP | STUN/TURN, which helps devices connect to each other |

### On the VM

```sh
sudo iptables -I INPUT 2 -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 2 -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT 2 -p udp --dport 3478 -j ACCEPT
```

These rules disappear on reboot unless they are saved. If `/etc/iptables/rules.v4` exists, back it up and add the same rules there:

```sh
sudo cp /etc/iptables/rules.v4 /etc/iptables/rules.v4.bak
sudo nano /etc/iptables/rules.v4
```

Add these lines **before** the `INPUT` rejection rule:

```text
-A INPUT -p tcp --dport 80 -j ACCEPT
-A INPUT -p tcp --dport 443 -j ACCEPT
-A INPUT -p udp --dport 3478 -j ACCEPT
```

### In Oracle Cloud

Oracle has a second, separate firewall in front of the VM, and it must allow the same ports. In the [Oracle Cloud Console](https://cloud.oracle.com/), go to:

**Networking → Virtual Cloud Networks → your VCN → Security → Security Lists → Default Security List → Security Rules → Add Ingress Rules**

Add three stateful ingress rules:

| Setting | Rule 1 | Rule 2 | Rule 3 |
| ----- | ----- | ----- | ----- |
| Stateless | No | No | No |
| Source type | CIDR | CIDR | CIDR |
| Source CIDR | `0.0.0.0/0` | `0.0.0.0/0` | `0.0.0.0/0` |
| IP protocol | TCP | TCP | UDP |
| Source port | All | All | All |
| Destination port | 80 | 443 | 3478 |

## 2. Check the ports are free

Make sure nothing else is using them:

```sh
sudo ss -tulnp | grep -E ':(80|443|3478)\b'
{% raw %}docker ps --format "table {{.Names}}\t{{.Ports}}"{% endraw %}
```

If both come back empty, you can use the standard installation.

## 3. Pick a hostname

NetBird needs a domain name for its HTTPS certificate. If you don't own one, [sslip.io](https://sslip.io) gives you one for free: any hostname containing an IP address resolves to that IP. Generate yours from the VM's public IP:

```sh
PUBLIC_IP=$(curl -4fsS https://icanhazip.com)
NETBIRD_DOMAIN="netbird.${PUBLIC_IP//./-}.sslip.io"

echo "Public IP: $PUBLIC_IP"
echo "NetBird domain: $NETBIRD_DOMAIN"
```

It will look like `netbird.X-X-X-X.sslip.io`. Verify that it resolves:

```sh
getent ahostsv4 "$NETBIRD_DOMAIN"
```

## 4. Install the server

Download and run NetBird's getting-started script:

```sh
mkdir -p ~/netbird
cd ~/netbird

curl -fsSL \
  https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh \
  -o getting-started.sh

bash getting-started.sh
```

When it asks for a domain, enter the sslip.io hostname from the previous step. **Don't enable the reverse proxy option** unless you are hosting something to the public; for a private mesh you don't need it.

Once it finishes, check the containers are healthy:

```sh
docker compose logs --tail 100
```

Then confirm HTTPS works and print your dashboard URL:

```sh
curl -I "https://$NETBIRD_DOMAIN"
echo "https://$NETBIRD_DOMAIN"
```

Open that URL and create your admin account.

To update NetBird later, run this from `~/netbird`:

```sh
docker compose pull
docker compose up -d
```

## 5. Connect your devices

Your dashboard has an install page at `https://netbird.X-X-X-X.sslip.io/install` with instructions for each platform. Once the NetBird client is installed, point it at **your** server instead of NetBird's cloud:

```sh
netbird up --management-url https://netbird.X-X-X-X.sslip.io
```

Follow the login link it prints. To disconnect from the network at any time:

```sh
netbird down
```

## 6. Give devices short names

Typing `ssh user@100.x.x.x` gets old quickly. A custom DNS zone lets you use names instead:

| Nickname | NetBird IP | Device |
| ----- | ----- | ----- |
| `hermes` | `X.X.X.X` | Ubuntu server |
| `spark` | `X.X.X.X` | DGX Spark |

**Create the zone.** In the dashboard, go to **Networking → DNS → Zones → Add Zone** and configure:

| Setting | Value |
| ----- | ----- |
| Domain | `home.internal` |
| Distribution Groups | All (or your preferred device groups) |
| Enable Search Domain | On |
| Enable DNS Zone | On |

**Enable Search Domain** is the important one: it lets you type `spark` instead of `spark.home.internal`.

**Add records.** Inside the new zone, add an A record per device, with the device's NetBird IP as the value:

| Name | Type | Value |
| ----- | ----- | ----- |
| `hermes` | A | `X.X.X.X` |
| `spark` | A | `X.X.X.X` |

Save, and `ssh spark` should now work from any enrolled device, once SSH is set up in the next section.

## 7. SSH between devices

NetBird has its own built-in SSH feature, but I use standard OpenSSH, which is what this section covers.

### Enable OpenSSH on the target device

On the device you want to SSH **into** (Ubuntu):

```sh
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Then edit `/etc/ssh/sshd_config` and make sure these are set:

```text
PasswordAuthentication yes
UsePAM yes
```

Restart the service afterwards with `sudo systemctl restart ssh`. If you would rather use keys only, set up your keys first and then turn password login off.

### Create a group for your servers

NetBird blocks traffic between peers by default, so you need an access policy. First, make a group so the policy can target all your servers at once.

Click **Groups** in the left menu, then **Create Group**:

![NetBird Groups page with the Create Group button highlighted](/images/netbird-setup/step-03.png)

Once you create it, you land on the group's page. Go to **Peers** and click **Assign Peers** to add your devices:

![Group page with the Peers tab and Assign Peers button circled](/images/netbird-setup/step-04.png)

I made a group called `server` for all my servers. You can also pick a single device directly in the policy.

### Allow SSH with an access policy

Go to **Access Control → Policies** and click **Add Policy**:

![Access Control Policies page with Policies and Add Policy circled](/images/netbird-setup/step-01.png)

Configure the policy:

- **Protocol:** TCP
- **Source:** the group your client devices are in (I use **All**)
- **Destination:** your servers' group (`server`)
- **Ports:** `22`

You can skip the **Posture Checks** tab. Give the policy a name on the **Name & Description** tab, make sure **Enable Policy** is on, and save.

![Update Access Control Policy dialog: TCP from All to server on port 22](/images/netbird-setup/step-02.png)

## Done

From any enrolled device you can now run:

```sh
ssh your-username@spark
```

and reach the machine whether you are at home or on the other side of the world. Only the NetBird server's three ports are exposed to the internet; everything else stays on the private mesh.
