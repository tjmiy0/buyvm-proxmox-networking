# BuyVM Proxmox: Can You Run Proxmox VE on a BuyVM KVM Slice, Why Bridged Networking Breaks, and What a Subscription Actually Costs (IPv6 Setup Included)

Proxmox VE installs on a BuyVM KVM slice without much drama. The work starts when you try to give a guest VM a public address: BuyVM's switches filter MAC addresses, so the bridged setup you would use on a home lab box stops passing traffic there. The Proxmox software itself costs nothing in license fees, and every feature is available whether you pay for support or not.

Below is what can be verified right now: Proxmox's official subscription prices, the networking problem as documented in two LowEndTalk threads from 2020 and 2021 (neither of which ends with an official fix), and the panel-and-netplan sequence for getting IPv6 working, recorded in a 2023 walkthrough. Prices and plan details for BuyVM's own slices are not published in anything I could verify, so this article leaves them out rather than guess.

> **Quick version:** decide your networking model before you order. A handful of small VMs behind one public IP means routed addressing or NAT. One public IP per VM means extra IPs and, in practice, one bridge per address. Proxmox VE adds €0 in license cost on top.
>
> 👉 [Start with a BuyVM KVM slice and open Stallion](https://my.frantech.ca/aff.php?aff=7343)

## Proxmox VE subscription prices (these are Proxmox's, not BuyVM's)

Proxmox sells support, not software. Every tier below runs the same Proxmox VE build with the same feature set: HA, live migration, clustering, Ceph, ZFS replication, SDN with EVPN/VXLAN/BGP, the distributed firewall, PCIe passthrough, vGPU, UEFI Secure Boot and vTPM. What changes is how many tickets you may open and how fast someone answers.

Pricing is per occupied physical CPU socket per year, in euros, net of VAT, on a one-year term. Core count does not affect the price. In a cluster, every node needs coverage at the same level.

| Plan | Price (per socket/year) | Support tickets | First response | Enterprise repo | Get a host |
| --- | --- | --- | --- | --- | --- |
| Community | €120 | None, forum only | — | Yes | [BuyVM KVM slice](https://my.frantech.ca/aff.php?aff=7343) |
| Basic | €370 | 3 per year | 1 business day | Yes | [BuyVM KVM slice](https://my.frantech.ca/aff.php?aff=7343) |
| Standard | €550 | 10 per year | 4 hours | Yes | [BuyVM KVM slice](https://my.frantech.ca/aff.php?aff=7343) |
| Premium | €1,100 | Unlimited | 2 hours | Yes | [BuyVM KVM slice](https://my.frantech.ca/aff.php?aff=7343) |

Two timing details matter as of November 2026. Premium's 24/7 coverage took effect on 19 October 2026 and applies to existing Premium customers too. Standard moves to 24/7 by the end of 2026, so it is not there yet. Since that October date, North American customers get business-hours support on North American hours, APAC customers on Eastern Australian hours, and everyone else Monday to Friday, 07:00–17:00 CET/CEST on Austrian business days.

## Pick the right virtualization type first

BuyVM sells both OpenVZ and KVM, and only one of them can host Proxmox. OpenVZ is OS-level virtualization: containers share the host kernel, which is why a container is cheaper in memory and disk than a full VM. Proxmox VE ships its own Debian-based kernel with KVM and container support, and you cannot swap that into a shared-kernel container.

KVM is full virtualization and runs any operating system, supports custom kernels and patches, and handles advanced netfilter setups such as ipset and nftables. That is the product you want. Everything below assumes a KVM slice.

Proxmox's own minimums are modest but worth checking against what you buy: Intel VT or AMD-V in the CPU flags, 2 GB of RAM for the OS and Proxmox services before you allocate anything to guests, and roughly 1 GB extra per TB of storage if you run Ceph or ZFS. PCIe passthrough additionally needs VT-d or AMD-Vi.

## Networking is where these builds stall

A LowEndTalk poster in October 2020 described the situation plainly: Proxmox installed on a BuyVM instance, VMs working fine, but bridged networking unusable because of MAC filtering on the provider's side. Guests with arbitrary MAC addresses do not get their frames through.

Three approaches circulate in that thread and the ones around it:

1. **One bridge per IP.** Each public address gets its own bridge and its own VM. Simple to reason about, and the original poster said he would accept it, but it scales linearly with addresses and adds nothing for a second VM on the same IP.
2. **Routed addressing with proxy ARP.** The node keeps the public IP, guests get addresses routed to it, and the node answers ARP on their behalf. This is the configuration people actually post.
3. **NAT with internal addresses and iptables.** Guests sit on a private range behind the node. Workable, but inbound services need port forwards, and the 2020 poster explicitly wanted to avoid it.

Here is the routed variant as posted in an August 2021 LowEndTalk thread, guest side first:


auto eth0
iface eth0 inet static
    address 104.244.72.xxx/32
    gateway 107.189.30.xxx
    pointopoint 107.189.30.xxx
    netmask 255.255.255.255


And the Proxmox node side:


iface ens3 inet manual

auto vmbr0
iface vmbr0 inet static
    address 107.189.30.xxx/24
    gateway 107.189.30.1
    bridge-ports ens3
    bridge-stp off
    bridge-fd 0
    post-up ip route add 104.244.72.xxx/32 dev vmbr0
    post-up echo 1 > /proc/sys/net/ipv4/ip_forward
    post-up echo 1 > /proc/sys/net/ipv4/conf/ens3/proxy_arp


The same poster reported that it only worked temporarily. Traffic flowed, then roughly ten minutes later the ARP table shifted and picked up an entry mapping the upstream gateway to the guest's MAC address. During those windows outbound traffic still left the box while inbound connections stopped arriving. He described the behaviour; neither thread contains an official reply or a confirmed final fix, and I have not seen a provider statement resolving it.

Treat that config as a documented starting point from 2021, not a recipe with a guarantee. If you need stable inbound service on guest VMs, plan to test it under load for longer than ten minutes before you point anything important at it.

This is also where the IP count becomes a purchasing question rather than a technical one. Ask support how additional IPv4 addresses are billed and how many you can attach before you commit to the one-bridge-per-VM design.

👉 [Open a BuyVM slice and assign addresses in Stallion](https://my.frantech.ca/aff.php?aff=7343)

## Get IPv6 working before you touch Proxmox

A 2023 walkthrough of a BuyVM Ubuntu install found IPv4 live out of the box (`ping 8.8.8.8` returning 2.2–3.0 ms round trips) and IPv6 dead, with `ping6` failing as `Network is unreachable`. The panel menus in that write-up may have changed since, but the sequence is a useful map.

**In Stallion, the control panel you reach from the purchase email:**

1. Open `Networking` → `IPv6` → `Assign IPv6 Address`.
2. In the last of the four hex boxes, a single character is enough. The author used `BEEF`.
3. Click `Add IPv6 Address`.
4. Toggle the `Status` switch on, then `Save Changes`.
5. Confirm with `Save Changes` in the popup.
6. Use `Power State` → `Gracefully Restart` to reboot.

**On the VM, make it static** by editing `/etc/netplan/01-netcfg.yaml`. Replace the DHCP lines and add addresses, routes and nameservers. Copy the address and gateway from the gear icon next to the IP in the panel (`Network Settings`):

yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      dhcp6: no
      addresses:
        - 192.98.xxx.xxx/24
        - 2605:6400:10:xxxx::beef/48
      routes:
        - to: default
          via: 198.98.xxx.xxx
        - to: default
          via: 2605:6400:xxxx::1
      nameservers:
        addresses:
          - 8.8.8.8
          - 2001:4860:4860::8888


Run `netplan apply`. It will complain that the file's permissions are too open; `chmod 600 /etc/netplan/*.yaml` clears the warning. IPv6 connectivity after that showed about 13.5 ms to a Google address.

While you are in there, run `apt-get update && apt-get upgrade` on a fresh image. On the author's Ubuntu 22.04 template (number 6378 in the reinstall menu), that pulled 352 MB across 200 packages including 112 security updates, with `linux-image-generic`, `udev`, `libudev1` and `sosreport` held back. Reinstalling from `Stallion` → VM → `Reinstall` → filter `Ubuntu (7)` → `6378 Ubuntu 22.04 64bit` → `Reinstall Template` takes a few minutes in `Busy` before returning to `Online`.

## Do you need to buy anything from Proxmox?

For a single host in a home lab, no. The source is AGPLv3, the installer is free, and the feature list does not shrink at the free tier. The €120 Community plan buys access to the stable Enterprise repository, which means tested updates rather than the rolling ones, plus forum support instead of ticket support.

The paid tiers only make sense when downtime costs more than the subscription. Three tickets a year at €370 covers a small production box where you want a human on a severity-1 issue within a business day. Ten tickets and a four-hour first response at €550 fits a setup with paying users. The €1,100 Premium tier's unlimited tickets and two-hour response are priced for infrastructure someone's business depends on, and it is the only tier with round-the-clock coverage today.

Running a cluster multiplies the cost by socket count per node, and mixing tiers within a cluster is not allowed.

## Before you order

Match the plan to the job:

- **One node, a few test VMs, learning Proxmox** → Community subscription at most, or none at all. Put the money into RAM instead, since 2 GB goes to the host before any guest boots.
- **VMs that need to be reachable from outside** → sort out IP count and the routing model first, then buy. Expect to spend an evening on ARP behaviour.
- **Anything with users on it** → Basic or Standard, and confirm support hours for your region.

Two things to settle with BuyVM support before you pay, because neither is documented in what I could verify: whether nested virtualization is enabled on the slice you are buying (Proxmox guests need VT-x or AMD-V exposed to them, and providers differ on this), and how additional IPs are priced and how many you may hold.

👉 [Check current BuyVM KVM availability and open a slice](https://my.frantech.ca/aff.php?aff=7343)
