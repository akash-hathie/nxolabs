# nxolabs

My home lab. It's a segmented network built on OPNsense, Proxmox and a managed switch, set up the way a small business network should be. Every type of device gets its own VLAN, nothing talks across VLANs unless I specifically allow it, and anything that gets blocked gets logged.

I built this to get hands-on with network infrastructure and security instead of just reading about it. Everything in here I set up, broke, troubleshot and fixed myself.

> **Note:** This repo is sanitized on purpose. IP addresses are masked as `10.X.[VLAN].0/24`, and hostnames, usernames and config exports are left out.

---

## Hardware

| Device | Role |
|---|---|
| Protectli VP2430e | Firewall/router running **OPNsense**. Handles routing between VLANs and enforces all the firewall rules |
| SODOLA 8-port 2.5GbE managed switch | Carries all the VLANs. 802.1Q trunk up to the firewall |
| Dell OptiPlex 3060 SFF (i5-8400, 16GB RAM) | **Proxmox VE** host that runs my VMs (Ubuntu Server 24 + UFW as the guest OS) |
| ISP router | Upstream only. Sends everything to the firewall's WAN through DMZ since it doesn't support IP passthrough |

---

## Network Diagram

*Full design breakdown: [docs/01-network-design.md](docs/01-network-design.md)*

```mermaid
flowchart LR
    ISP["ISP Router"] --> FW["OPNsense Firewall"]
    FW -- "802.1Q trunk" --> SW["SODOLA Switch"]

    subgraph VLANs
        direction TB
        MGMT["VLAN 10 · MGMT<br/>infrastructure"]
        TRUSTED["VLAN 20 · TRUSTED<br/>my devices"]
        SERVERS["VLAN 30 · SERVERS<br/>VMs and services"]
        CAMERAS["VLAN 40 · CAMERAS<br/>jailed, no internet"]
        IOT["VLAN 50 · IOT<br/>internet only"]
        GAME["VLAN 60 · GAME<br/>disabled"]
    end

    SW --> MGMT
    SW --> TRUSTED
    SW --> SERVERS
    SW --> CAMERAS
    SW --> IOT
    SW --> GAME

    classDef high stroke:#3fb950,stroke-width:2px
    classDef medium stroke:#d29922,stroke-width:2px
    classDef low stroke:#db6d28,stroke-width:2px
    classDef jail stroke:#f85149,stroke-width:3px
    classDef off stroke:#6e7681,stroke-dasharray:5 5

    class MGMT,TRUSTED high
    class SERVERS medium
    class IOT low
    class CAMERAS jail
    class GAME off
```

---

## VLAN Layout

Subnets follow a simple pattern: `10.X.[VLAN ID].0/24`. The VLAN ID is the third octet so I can tell what zone an IP is in just by looking at it.

| VLAN | Name | Purpose | What it can reach |
|---|---|---|---|
| 10 | MGMT | Firewall, switch and Proxmox management | DNS/NTP from the gateway, internet for updates. Nothing else |
| 20 | TRUSTED | My devices and the admin workstation | Internet, SERVERS, and MGMT **only** from the admin workstation |
| 30 | SERVERS | VMs and self-hosted services | DNS from the gateway and internet |
| 40 | CAMERAS | Security cameras | NTP from the gateway. That's it. No internet, no other VLANs |
| 50 | IOT | Smart plugs, lights, etc. | Internet only. DNS is forced through the firewall |
| 60 | GAME | Game servers | Internet only, no path to any private range. Rules disabled for now |

---

## Firewall Policy

*Full rule-by-rule breakdown: [docs/02-firewall-policy.md](docs/02-firewall-policy.md)*

The whole thing is built on **default deny**. If I didn't write a rule allowing it, it doesn't happen.

How I set the rules up:
- **Rules go on the interface where traffic comes in.** OPNsense filters traffic as it enters an interface, so an allow rule for TRUSTED → SERVERS lives on TRUSTED, not SERVERS.
- **Every VLAN ends with a block + log rule.** Anything that falls through gets dropped and I can see it in the logs.
- **Aliases instead of raw IPs.** Rules point to groups like `ADMIN_WS`, `MGMT_HOSTS`, `ADMIN_PORTS` and `RFC1918`, so if an IP changes I update one alias, not ten rules.
- **"Internet only" means destination `!RFC1918`.** The VLAN can reach anything that isn't a private address, so it gets out to the internet but can't get to the rest of my network.

### Per-zone rules

**MGMT**
1. DNS to gateway
2. NTP to gateway
3. Internet only (for updates)
4. Block + log everything else

The default "allow LAN to any" rules are disabled. I'm leaving them in for a week before deleting them in case I need to roll back.

**TRUSTED**
1. Admin workstation → MGMT hosts on admin ports (SSH, HTTPS, Proxmox GUI), logged
2. Admin workstation → switch GUI over HTTP (the switch only supports HTTP, so this is locked to one host and one port), logged
3. TRUSTED → SERVERS
4. DNS to gateway
5. Internet only
6. Block + log everything else

**SERVERS**
1. DNS to gateway
2. Internet only
3. Block + log everything else

I also have two rules staged but disabled for when those services go live: Frigate pulling RTSP streams from the cameras, and Home Assistant controlling IoT devices. When they get turned on they'll go above the block rule.

**CAMERAS**
1. NTP to gateway (so the timestamps on footage are right)
2. Block + log everything else

Cameras are one of the sketchiest devices you can put on a network, so they're in a jail. They can't call home and they can't reach anything else.

**IOT**
1. DNS to gateway
2. Internet only
3. Block + log everything else

On top of that there's a **destination NAT rule that forces all IoT DNS through the firewall**. A lot of smart devices have hardcoded DNS servers like 8.8.8.8 to get around your filtering. This rule catches any DNS request on port 53 that isn't going to the firewall and redirects it back to my resolver anyway.

---

## Hardening

- Firewall GUI uses a cert from my **own internal CA** instead of the default self-signed one
- Named admin account with **TOTP MFA**. Root is only kept for emergencies
- Admin access (SSH, HTTPS, Proxmox) only allowed from **one admin workstation**
- Removed port 80 from the admin ports so management is HTTPS only (except the switch, which is locked down separately)
- Shrunk the MGMT DHCP pool to a small range so random devices can't easily land on the management network

---

## Threat Detection and DNS Filtering

- **Suricata IDS** running with the ET Open rulesets. It's in detect-only mode right now so I can see what it flags and tune out false positives before switching it to blocking (IPS)
- **DNS blocklists in Unbound**: Hagezi Normal + Threat Intelligence Feeds, around **981k domains** blocked for ads, trackers and known malicious domains
- Because IoT DNS is forced through the firewall, the blocklists apply to those devices too, even the ones that try to get around it

---

## Testing / Validation

I don't trust a rule until I've tested it.

- ✅ Proxmox can run `apt update` (MGMT internet rule works)
- ✅ Proxmox pinging the admin workstation gets **blocked** and shows up in the logs under the MGMT block rule
- ✅ Switch GUI access hits the narrow HTTP rule and nothing broader
- ✅ TRUSTED and GAME VLANs tested end to end

---

## Lessons Learned

*Full write-ups for every lesson: [docs/03-lessons-learned.md](docs/03-lessons-learned.md)*

Some of the stuff that tripped me up and what I learned from it:

- **The switch was silently dropping traffic.** The SODOLA has a firmware bug where it drops tagged frames that match a port's native VLAN. I fixed it by parking the native VLAN on VLAN 1 and running all real traffic tagged.
- **Rules go on the source interface.** I originally thought about rules from the destination side. OPNsense filters where traffic *enters*, so once I flipped my thinking the rules made way more sense.
- **Saving isn't applying.** OPNsense, Dnsmasq and the switch all separate saving a change from applying it. More than once I "made a change" that wasn't actually live yet.
- **New rules land at the bottom.** In OPNsense new rules go to the end of the list, which is under the block rule, so they never match until you move them up. Rule order matters.
- **Feeds go dead.** One of the threat intel feeds I added started returning a 410 (gone), so I dropped it. Worth checking your blocklist sources actually update.

---

## Roadmap

### ✅ Done
- [x] VLAN segmentation across 6 zones
- [x] Default deny firewall policy with logging
- [x] Camera jail and IoT DNS enforcement
- [x] Internal CA, named admin account, and MFA on the firewall
- [x] Suricata IDS + DNS blocklists

### 🔨 Up next
- [ ] **Home Assistant**: the firewall rule is already staged, just waiting on the VM
- [ ] **Frigate NVR with Reolink cameras**: the firewall rule is staged, waiting on the camera setup
- [ ] **Monit email alerts for the firewall**: waiting on an alerts email address under my own domain
- [ ] **Switch Suricata from IDS to IPS** once it's tuned and I trust it not to block legit traffic

### 📋 Planned
- [ ] WireGuard for remote access (instead of exposing anything publicly)
- [ ] Wazuh SIEM, added after the first phase of my identity lab so it catches identity events
- [ ] Immich for photo backup

> The Active Directory identity lab has its own repo: [hybrid-identity-lab](https://github.com/akash-hathie/hybrid-identity-lab)
