# nxolabs Network Design

This doc covers how the network is physically and logically put together: the topology, the IP plan, how VLANs get from the firewall to each device, and why I made the choices I did. For the actual firewall rules, check out [02-firewall-policy.md](02-firewall-policy.md).

> **Note:** This doc is sanitized on purpose. IPs are masked as `10.X.[VLAN].[host]`, and hostnames, usernames, interface names and config exports are left out.

---

## Design Goals

Everything in this network comes back to three ideas:

1. **Segment by blast radius.** Devices get grouped by how much I trust them and how bad it would be if one got compromised. A hacked smart plug should be a dead end, not a way into my PC.
2. **Default deny.** Nothing talks across VLANs unless I wrote a rule for it. New VLANs start with zero access.
3. **Keep the management plane isolated.** The stuff that *runs* the network (firewall, switch, Proxmox) lives on its own VLAN, and only one machine is allowed to manage it.

---

## Topology

The setup is what's called **router-on-a-stick**. One cable (a trunk) carries every VLAN between the firewall and the switch. The firewall does all the routing and filtering, and the switch hands each device the right VLAN based on what port it's plugged into.

Easiest way I think about it: **the router does the thinking, the switch does the sorting.** The switch is like a mail sorter putting letters into the right bins. The firewall is the one actually deciding which bins are allowed to send mail to each other.

```mermaid
flowchart LR
    ISP["ISP Router<br/>(DMZ to firewall)"] --> FW["OPNsense Firewall<br/>Protectli VP2430e"]
    FW -- "Trunk: all VLANs" --> P1

    subgraph SW["SODOLA 8-port 2.5GbE Switch"]
        direction TB
        P1["Port 1 · Trunk uplink"]
        P2["Port 2 · Trunk 10/30/60"]
        P3["Port 3 · Access 20"]
        P4["Port 4 · Access 30"]
        P5["Port 5 · Access 40"]
        P6["Port 6 · Trunk 50 + 20"]
        P7["Port 7 · Access 20"]
        P8["Port 8 · Access 10"]
        P9["Port 9 SFP+ · Access 30"]
    end

    P2 --> PVE["Proxmox VE<br/>OptiPlex 3060"]
    P3 --> WS["Admin Workstation"]
    P5 --> CAM["Camera PoE Switch<br/>(planned)"]
    P6 --> AP["WiFi AP<br/>(planned)"]
```

### Why the ISP router is in DMZ mode

My ISP's router doesn't support IP passthrough, so I can't hand the public IP straight to OPNsense. Instead, the firewall's WAN gets a static IP on the ISP router's network, and DMZ mode forwards everything to it. That means there's a double NAT, but in practice it doesn't matter much since I'm not exposing any services publicly. When I set up remote access it'll be through WireGuard, not port forwards to random services.

---

## IP Addressing Plan

Every VLAN gets a `/24`, and the **VLAN ID is the third octet**. So `10.X.40.x` is always CAMERAS, `10.X.50.x` is always IOT, etc. I can look at any IP in a log and instantly know what zone it came from without looking anything up.

| VLAN | Zone | Subnet | Gateway | Notes |
|---|---|---|---|---|
| 10 | MGMT | `10.X.10.0/24` | `10.X.10.1` | Static IPs only. Tiny DHCP pool so unknown devices stand out |
| 20 | TRUSTED | `10.X.20.0/24` | `10.X.20.1` | Admin workstation has a fixed IP |
| 30 | SERVERS | `10.X.30.0/24` | `10.X.30.1` | IPs reserved for planned VMs |
| 40 | CAMERAS | `10.X.40.0/24` | `10.X.40.1` | Cameras will get static reservations once installed |
| 50 | IOT | `10.X.50.0/24` | `10.X.50.1` | Dynamic DHCP |
| 60 | GAME | `10.X.60.0/24` | `10.X.60.1` | Retired for now |

The gateway for every VLAN is always `.1`, which is the firewall's interface on that VLAN.

### Reserved addresses

| Address | Device | Why it's fixed |
|---|---|---|
| `10.X.10.2` | SODOLA switch | Management IP, referenced in firewall aliases |
| `10.X.10.10` | Proxmox host | Management IP, referenced in firewall aliases |
| `10.X.20.10` | Admin workstation | The only device allowed to manage infrastructure. If this IP drifted, the admin rule would break |
| `10.X.30.20` | Frigate (planned) | Already referenced in a staged firewall rule |
| `10.X.30.21` | Home Assistant (planned) | Already referenced in a staged firewall rule |

Anything that a firewall rule points to needs a fixed IP. Otherwise one day DHCP hands it a different address and the rule silently stops working.

---

## Why Each Zone Exists

| Zone | What lives there | The threat it's protecting against |
|---|---|---|
| **MGMT** | Firewall, switch, Proxmox | If someone gets control of these, they own the whole network. So they're locked down tighter than anything else |
| **TRUSTED** | My PC, phone, laptop | These are mine and I trust them, but they still can't touch infrastructure unless it's the admin PC |
| **SERVERS** | VMs and self-hosted services | Services that need to be reachable from TRUSTED, but shouldn't be able to reach back into it |
| **CAMERAS** | Security cameras | Cheap cameras run old firmware and love phoning home. They get zero internet and zero access to anything |
| **IOT** | Smart plugs, lights, TVs | Need the internet for their apps, but are some of the least secure devices out there. Internet only, nothing internal |
| **GAME** | Game servers | Built for hosting game servers that face other players. Retired for now but kept around in case I need it again |

---

## How VLANs Travel: Trunk vs Access Ports

This was one of the biggest "click" moments for me.

- **Trunk port:** carries traffic for *multiple* VLANs. Each frame gets a small 802.1Q tag stamped on it that says "I belong to VLAN 30" (or whatever). Used between devices that understand VLANs, like the firewall, switch and Proxmox.
- **Access port:** belongs to exactly *one* VLAN. The switch strips the tag off before it hands the traffic to the device, so the device has no idea VLANs even exist. When the device sends traffic back, the switch stamps the tag back on.

Think of it like a building with color-coded badges. On the trunk (the main hallway), everyone wears their badge so the security desk knows which floor they belong to. When someone walks into their own office (an access port), they take the badge off because everyone in that room is on the same floor anyway.

**Native VLAN** is the one VLAN on a trunk that's allowed to travel *without* a tag. That turned out to matter a lot (see below).

---

## Switch Port Map

| Port | Type | Access / Native VLAN | Tagged VLANs | Connected to |
|---|---|---|---|---|
| 1 | Trunk | Native 10 | 10, 20, 30, 40, 50, 60 | Uplink to the OPNsense firewall |
| 2 | Trunk | Native 1 (parked) | 10, 30, 60 | Proxmox host |
| 3 | Access | 20 | — | Admin workstation (TRUSTED) |
| 4 | Access | 30 | — | SERVERS device (reserved for a NAS) |
| 5 | Access | 40 | — | Camera PoE switch (planned) |
| 6 | Trunk | Native 50 | 20 | WiFi AP (planned): IoT SSID untagged, trusted SSID tagged |
| 7 | Access | 20 | — | Spare TRUSTED port |
| 8 | Access | 10 | — | Spare MGMT port for emergency access |
| 9 (SFP+) | Access | 30 | — | Reserved for a faster SERVERS link later |

The nice thing about doing it this way is the cabling documents itself. If something is plugged into port 5, it's on the camera VLAN, period. It can't accidentally end up somewhere else.

---

## The Native VLAN Problem (and Why VLAN 1 is Parked)

**What happened:** traffic to Proxmox was getting silently dropped. After a lot of troubleshooting, I figured out the SODOLA switch has a firmware bug. It drops *tagged* frames when the tag matches the port's native VLAN. So when port 2 had VLAN 10 as native and VLAN 10 was also tagged, VLAN 10 traffic just vanished.

**The fix:** I parked port 2's native VLAN on VLAN 1, which nothing actually uses, and run all the real traffic tagged. No overlap, no dropped frames.

**Why that's also a security win:** every port on a cheap switch defaults to VLAN 1, which makes it kind of a skeleton key. Classic Layer 2 attacks like VLAN hopping and double tagging take advantage of the native VLAN. Keeping VLAN 1 empty and unused means there's nothing to hop into.

**The other lesson:** this switch, OPNsense and Dnsmasq all separate *saving* a change from *applying* it. More than once I thought I fixed something and it wasn't actually live yet. Now I save, apply, and then actually test before I call anything done.

---

## Virtualization Layer (Proxmox)

The Proxmox host uses a **VLAN-aware bridge**. Basically, the bridge acts like a virtual switch inside the server. Instead of needing a separate cable or network card for every VLAN, I just set a VLAN tag on each VM's virtual network card and it lands on that VLAN.

```
auto vmbr0
iface vmbr0 inet manual
    bridge-ports <physical NIC>
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
```

The one line doing all the work is `bridge-vlan-aware yes`. One cable, one bridge, every zone available.

| VM | VLAN tag | Status |
|---|---|---|
| Home Assistant | 30 | Planned |
| Frigate NVR | 30 | Planned |

So even though the VMs all live on the same physical box, the firewall still treats them like they're on different networks. A VM on VLAN 30 has to go through the firewall to talk to anything else, same as a physical device would.

The Proxmox host itself sits on MGMT, the same way you'd keep a VMware host's management on its own network at work.

---

## Design Decisions and Tradeoffs

| Decision | Why I went this way | The tradeoff |
|---|---|---|
| Router-on-a-stick with one trunk | Only one cable between the firewall and switch, and every VLAN gets routed and filtered in one place | All inter-VLAN traffic shares one 2.5GbE link. Fine for a home lab, would be a bottleneck at scale |
| Firewall does all inter-VLAN routing | Every cross-VLAN conversation has to pass through firewall rules and logging | The switch can't route on its own, so if the firewall goes down, VLANs can't talk to each other at all (which is honestly fine) |
| VLAN ID = third octet | Instantly know the zone from any IP in a log | Locks me into a `/24` per VLAN, which is way more than enough here |
| Separate CAMERAS and IOT zones | Cameras don't need the internet at all, IoT devices do. Different trust, different zone | One more VLAN to manage |
| VLAN 1 left empty | Works around the switch bug and closes off native VLAN attacks | Have to remember to never use VLAN 1 for anything |
| WireGuard instead of port forwarding | Nothing exposed to the internet except one VPN port | Need the VPN set up before I can reach anything remotely |
| IPv6 disabled | Every firewall rule is IPv4. A half-set-up IPv6 path would be an unguarded side door | No IPv6 in the lab for now |

---

## What's Next

- [ ] WireGuard for remote access
- [ ] Camera PoE switch on port 5 and static reservations for each camera
- [ ] WiFi AP on port 6 with a separate SSID per VLAN
- [ ] Home Assistant and Frigate VMs on VLAN 30
- [ ] Active Directory identity lab on SERVERS
- [ ] Wazuh SIEM pulling in firewall and Suricata logs

---

## Related Docs

- [02-Firewall Policy](02-firewall-policy.md): every rule, alias and the reason behind it
- [README](../README.md): the quick overview of the whole lab
