---
title: "Building a Functional AD Homelab from Scratch - Part 1"
date: 2026-03-11T23:47:00+05:30
draft: false # Change to false when you want it to appear on the site
tags: ["Active Directory", "HomeLab", "Red Team Dairy", "Red Teaming", "Windows Server"]
showToc: true
TocOpen: false
description: "Building a cost-effective, high-performance Active Directory Home lab for Red Team research and CRTP practice."
---

---

## Summary

What’s up folks! In this post, we're going to set up a simple, small AD homelab for **CRTP** prep and polishing our Red Team skills. There are already a number of practical AD homelab guides and YouTube videos out there, but for some reason, I found most of them difficult to follow. That's why I decided to create my own and document the process here (so I don't forget it myself!)

Setting up an AD homelab is crucial if you are serious about Red Teaming. Homelabbing helps you understand both sides of the coin; you'll understand why an attack works because you were the one who set up that misconfiguration in the first place. This changed my perspective on how I approach AD environments and truly helped me in my **CRTP journey**.

I'm not a big fan of theory, so let's get our hands dirty!

## Network Diagram

![Network Map](network.png)

<p style="color: #ff2e2e; background: #1a1a1a; padding: 10px; border: 1px dashed #ff5555; font-family: monospace;">
    Keep in mind: The attacker machine sits outside the domain. We're starting as an outsider with no "built-in" trust.
</p>

---

## Prerequisites

* I am using Windows Server 2022 Evaluation in this blog because Server 2022 is a stable option for building an AD lab. It also comes with a 180-day evaluation period.
* We would have 2 client machines to set up and practice misconfigurations: Windows 11 Enterprise and Ubuntu Desktop.
* For AD homelabbing, Windows 11 Pro or Enterprise is suitable. Windows 11 Home does not support traditional Active Directory Domain Join, so it is not suitable for this particular lab setup.

<br>

Download Links:

1. Server 2022: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022
2. Windows 11: https://www.microsoft.com/en-in/evalcenter/evaluate-windows-11-enterprise
3. Ubuntu: https://ubuntu.com/download/desktop

---

## AD configuration and setup

### Server 2022 setup

Download and Install [Windows Server 2022 Evaluation](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022)

<br>

* Select Desktop Experience During installation.

![Select Desktop Experience During installation](image.png)

* Select Custom Installation.

![Custom Installation](image-1.png)

Select your Disk and Install. It might take a few minutes to completely install.

After the installation completes, set up a new Password and Login to the server.

First thing we need to do after login is to Configure IP settings:

Internal IP of Server would be `192.168.122.10` According to our [Network Diagram](#summary).

Go to:

```
Control Panel → Network and Internet → Network and Sharing Center → Change
adapter settings → Right click (Properties)
```

There, Click properties of `IPv4`.

We can leave `IPv6` enabled. Disabling IPv6 is not required for this lab.

Edit and add:

```
IP Address : 192.168.122.10
Subnet     : 255.255.255.0
Gateway    : 192.168.122.1
DNS        : 192.168.122.10
```

![IP Configuration](image-2.png)

---

Next Rename our Computer.

```
Server Manager → Local Server → Computer Name → Change
```

Change it to `DC01` and this will prompt a `Restart`.

![Rename Computer](image-3.png)

<br>

Now the most important Step: Install Active Directory Domain Services.

Go to:

```
Server Manager → Manage → Add Roles and Features
```

There, select `Active Directory Domain Services` and Install.

After Successful installation, Click `Promote this server to a domain controller` Option in Server Manager. It will promote our computer to DC (Domain Controller).

![Promote Server to Domain Controller](image-4.png)

Select `Add a New Forest` and Name the domain `corp.local` (You can name anything you like).

![Add a New Forest](image-5.png)

Create a new DSRM password and click Install.

> The DSRM password is a recovery credential used to access a Domain Controller in Directory Services Restore Mode. It is required for certain Active Directory recovery and maintenance operations when the normal directory services are unavailable.

Leave everything else by Default and click Next.

Install and it will force a `Restart`.

If you have done everything correctly, you will see the screen below:

![Domain Controller Setup](image-6.png)

Done!

* We have finished the `Windows Server` installation.
* Promoted the server to a `Domain Controller`.
* Established the `corp.local` forest.

<p style="color: #99c5a3; background: #1a1a1a; padding: 10px; border: 1px dashed #a34545; font-family: monospace;">
    We still need to configure the Firewall and some additional settings in order to start "Attacking" the DC. Those will be covered in the Second Part of the Blog.
</p>

---

### Windows Client Domain Join

So that we created a new forest `corp.local` and a new DC, let's add some client machines to the domain.

We are installing and joining our [Windows 11](https://www.microsoft.com/en-in/evalcenter/evaluate-windows-11-enterprise) machine to the DC and forming our attack chain.

After selecting the disk and everything, Windows will start installing.

![Windows Installation](image-7.png)

During the final setup, click `Sign-in Options` to Join Domain.

![Sign-in Options](image-8.png)

Then Select `Domain Join Instead` and Create a local account.

![Domain Join Instead](image-9.png)

Wait for the installation to finish and login to Windows 11.

Same as in Server, here also we need to Configure IP settings first.

```
Control Panel → Network and Internet → Network and Sharing Center → Change
adapter settings → Right click (Properties)
```

Change it to:

```
IP Address : 192.168.122.15
Subnet     : 255.255.255.0
Gateway    : 192.168.122.1
DNS        : 192.168.122.10
```

> In Active Directory, computers don't directly know where the Domain Controller is. Instead, they use DNS to discover Domain Controllers and services. That's why clients must use the DC as their DNS server.

![Windows Client IP Configuration](image-10.png)

Next Rename the PC inside:

`Settings → System → About → Rename this PC`

Rename it to `Win-Client` and `Restart`.

![Rename Windows Client](image-12.png)

Now We Join the Windows client to Domain.

Navigate to:

```
Settings → System → About → Domain or Workgroup → Computer Name → Change
```

Here select Member of `Domain` and type the domain name `corp.local`. Save it and it will ask for the Administrator credentials of the DC.

![Join Windows Domain](image-13.png)

If you succeed, you will get a similar message as below.

![Successful Domain Join](image-15.png)

The system will restart and Done!

We have joined our Windows client machine to the Domain!!

---

### Linux Client Domain Join

Now let's install [Ubuntu](https://ubuntu.com/download/desktop) and Join Domain.

Configure Ubuntu and start Installation.

Once the installation completes, we need to configure the DNS server.

Open:

`Settings → Network → Select your active connection → IPv4`

Set:

```
IPv4 Method → Automatic (DHCP)
DNS         → 192.168.122.10
```

If you are using a static IP instead of DHCP, configure the IP address, subnet mask and gateway according to your network.

![Ubuntu DNS Configuration](image-18.png)

Next Change Computer name.

```
sudo hostnamectl set-hostname ubuntu-client.corp.local
```

Now an important step. We need to make sure Ubuntu is using our Domain Controller as its DNS server.

On modern Ubuntu Desktop installations, `/etc/resolv.conf` is commonly managed by `systemd-resolved`. Directly editing this file is not a reliable way to configure permanent DNS settings because it can be overwritten by the network manager.

Instead, we can configure `systemd-resolved`.

Open:

```
sudo nano /etc/systemd/resolved.conf
```

Add or modify the following entries:

```ini
[Resolve]
DNS=192.168.122.10
Domains=corp.local
```

Save the file and restart the service:

```
sudo systemctl restart systemd-resolved
```

Now verify the DNS configuration:

```
resolvectl status
```

Make sure `192.168.122.10` is listed as a DNS server and that `corp.local` is configured as a search domain.

**Note:** If your network interface receives DNS settings through DHCP or NetworkManager, it may also provide additional DNS servers. For AD domain operations, make sure the Domain Controller is actually being used to resolve the AD domain and its service records.

Now let's check if the Client can communicate with the DC.

First, check basic domain name resolution:

```
nslookup corp.local
```

The output should resolve to the IP address of our Domain Controller.

![DNS Resolution](image-20.png)

But that's not enough. Active Directory uses DNS SRV records to help clients discover Domain Controllers and services such as LDAP and Kerberos.

So let's verify those records as well:

```
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.local
```

```
nslookup -type=SRV _kerberos._tcp.corp.local
```

Both queries should return the relevant service records for our Domain Controller.

<br>

Now We Join the Ubuntu client to Domain.

First, let's discover the domain:

```
realm discover corp.local
```

This should display information about the domain, including the Active Directory server software and the client software that will be used.

![Realm Discover](image-21.png)

Now join the domain:

```
sudo realm join corp.local -U Administrator
```

This will prompt for the Domain Administrator password.

![Realm Join](image-22.png)

During the join process, `realmd` may automatically install the required packages, including `adcli` and SSSD.

A quick explanation of what happens behind the scenes:

* `realmd` is responsible for discovering and managing the domain join process.
* `adcli` communicates with Active Directory to create and manage the computer account.
* `SSSD` handles domain identity lookup and authentication integration with Linux.
* `NSS` and `PAM` allow Linux applications and login services to use domain identities.

After joining the domain, make sure SSSD is enabled so that it starts automatically after a reboot.

```
sudo systemctl enable sssd
sudo systemctl restart sssd
```

Check the service status:

```
systemctl status sssd
```

We should see `Active: active (running)` and `Loaded: enabled`.

Now let's verify whether the domain join was successful.

```
realm list
```

We should see `corp.local` listed with:

```
configured: kerberos-member
```

Next, verify whether Linux can resolve a domain user:

```
id Administrator@corp.local
```

You should see the user's UID, GID and group memberships.

We can also check the domain status through SSSD:

```
sssctl domain-status corp.local
```

<br>

Done!!! We have now joined 2 client machines into the Domain.

<br><br>

Alternatively, we can check from the DC if both machines have joined successfully.

Open `Active Directory Users and Computers` and select `Computers`.

![Active Directory Computers](image-23.png)

Here we can see both the computers are present.

<br>

**One final step: Verify everything after a reboot.**

Domain joining is not just about getting a successful message once. We also need to make sure the configuration survives a system restart.

Restart the Ubuntu client:

```
sudo reboot
```

After logging in again, run:

```
systemctl is-enabled sssd
systemctl is-active sssd
realm list
id Administrator@corp.local
```

Expected results:

* SSSD should be `enabled`.
* SSSD should be `active`.
* `corp.local` should still appear as a configured domain.
* Domain users should still be resolvable.

If all these checks pass, our Ubuntu client is successfully joined to the domain and the configuration is persistent across reboots.

---

## Conclusion

And that's a wrap for Part 1!

At this stage we have successfully:

* Installed Windows Server 2022.
* Promoted it to a Domain Controller.
* Created our `corp.local` forest.
* Configured DNS for our Active Directory environment.
* Joined two client machines to the domain:
    * Windows 11 Client.
    * Ubuntu Client.
* Configured SSSD to start automatically on Ubuntu.
* Verified domain user resolution and persistence after reboot.

We now have a Domain Controller and two client machines successfully joined to the `corp.local` domain, forming the foundation for our Red Team practice environment.

In `Part 2`, we'll start making the lab more realistic by adding users, groups, and intentional misconfigurations, and begin exploring Active Directory enumeration and attack paths.

Stay tuned. 🚀

---

If you found this guide helpful or want to follow along with more Active Directory, Red Teaming, and homelab research, feel free to connect with me.