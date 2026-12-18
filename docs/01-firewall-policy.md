# nxolabs Firewall Policy

This is the full breakdown of how the firewall is set up in my lab. The [README](../README.md) has the quick version. This one goes rule by rule and explains why each rule is there.

> **Note:** This doc is sanitized on purpose. IPs are masked as `10.X.[VLAN].[host]`, and hostnames, usernames and config exports are left out.

---

## The Big Idea

Every zone runs on **default deny**. Each VLAN gets only the traffic it actually needs, and everything else gets blocked and logged by name.

The way I think about it: the network is an office building. Each VLAN is a floor, the firewall is the security desk every elevator ride has to pass, and the rules are each floor's guest list. If you're not on the list, you don't get off the elevator, and the desk writes down that you tried.

Three things explain basically every rule in here:

1. **Rules go on the door traffic walks in through.** OPNsense filters traffic where it *enters* an interface. So a rule on TRUSTED controls what TRUSTED devices are allowed to start, not what can reach them.
2. **First match wins.** The firewall reads a floor's rules top to bottom and stops at the first one that fits. That's why every floor ends with a block + log rule. Anything that makes it to the bottom wasn't allowed.
3. **Replies are automatic.** Once a connection is allowed, the return traffic comes back on its own without needing a rule (stateful firewall). So I only write rules for who can *start* a conversation.

---

## Zones

| VLAN | Zone | Subnet | Trust level |
|---|---|---|---|
| 10 | MGMT | `10.X.10.0/24` | Highest. Firewall, switch, Proxmox |
| 20 | TRUSTED | `10.X.20.0/24` | High. Admin workstation and personal devices |
| 30 | SERVERS | `10.X.30.0/24` | Medium. VMs and services (Home Assistant and Frigate planned) |
| 40 | CAMERAS | `10.X.40.0/24` | Zero. Cameras, no internet |
| 50 | IOT | `10.X.50.0/24` | Low. Smart plugs, TVs, etc. |
| 60 | GAME | `10.X.60.0/24` | Retired for now |

---

## Access Matrix

Read each row as "devices in this zone are allowed to start traffic to..."

| From ↓ / To → | MGMT | TRUSTED | SERVERS | CAMERAS | IOT | Internet | Firewall DNS/NTP |
|---|---|---|---|---|---|---|---|
| **MGMT** | — | Deny | Deny | Deny | Deny | Allow | DNS, NTP |
| **TRUSTED** | Admin PC only (22, 443, 8006, switch on 80) | — | Allow | Deny | Deny | Allow | DNS |
| **SERVERS** | Deny | Deny | — | Frigate on 554 (staged) | Home Assistant (staged) | Allow | DNS |
| **CAMERAS** | Deny | Deny | Deny | — | Deny | Deny | NTP only |
| **IOT** | Deny | Deny | Deny | Deny | — | Allow | DNS (forced) |

The two takeaways: nothing gets into MGMT except my admin workstation, and the cameras can't do anything except ask what time it is.

"Staged" means the rule is already built but disabled until that service exists. More on that [below](#staged-and-retired-rules).

---

## Aliases

Aliases are just named lists of IPs or ports. Rules point at the name instead of a raw IP, so if an IP ever changes I update one alias instead of hunting through every rule that uses it.

| Alias | Type | Contents | Why it exists |
|---|---|---|---|
| `ADMIN_WS` | Host | `10.X.20.10` | The one machine allowed to manage infrastructure |
| `MGMT_HOSTS` | Host | Firewall, switch and Proxmox IPs on VLAN 10 | The management plane, aka the stuff that runs the network |
| `ADMIN_PORTS` | Port | 22, 443, 8006 | SSH, HTTPS admin and the Proxmox GUI. I removed port 80 so plain-text admin logins aren't allowed by default |
| `RFC1918` | Network | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | All private address space. Flipped to `!RFC1918` it means "internet only" |
| `FRIGATE_HOST` | Host | `10.X.30.20` | Reserved IP for the planned Frigate NVR VM |
| `HA_HOST` | Host | `10.X.30.21` | Reserved IP for the planned Home Assistant VM |
| `CAMERA_HOSTS` | Network | `10.X.40.0/24` | The camera VLAN. I'll narrow this to individual camera IPs once they're installed |

The `!RFC1918` trick is used all over this policy. It means "any destination that is NOT a private address." So a zone can reach the internet but can't reach any of my other VLANs, because those are all private addresses.

---

## Rules by Zone

Rules are listed in the exact order the firewall reads them. Every zone ends with a block + log rule so anything refused gets recorded instead of just disappearing.

### MGMT: the server room

The management network can look up names, keep time and download updates. That's it.

| # | Rule | Source → Destination : Port | Why |
|---|---|---|---|
| 1 | MGMT DNS to gateway | MGMT net → MGMT address : 53 TCP/UDP | The switch and Proxmox can resolve names through the firewall |
| 2 | MGMT NTP to gateway | MGMT net → MGMT address : 123 UDP | Accurate clocks so logs line up across every device |
| 3 | MGMT to internet only (updates) | MGMT net → `!RFC1918` : any | Proxmox can run `apt update` but can't reach other zones |
| 4 | MGMT block and log all else | MGMT net → any, **block, log** | If something gets plugged into a MGMT port, it's stuck there and I can see what it tried |

### TRUSTED: the office floor

My personal devices browse freely and can use the servers. Only the admin PC can touch the infrastructure.

| # | Rule | Source → Destination : Port | Why |
|---|---|---|---|
| 1 | Admin workstation to management plane | `ADMIN_WS` → `MGMT_HOSTS` : `ADMIN_PORTS`, **log** | Only my admin PC can open the firewall, switch and Proxmox admin pages. My phone on the same VLAN can't |
| 2 | Trusted to services | TRUSTED net → SERVERS net : any | Devices can use home services. Broad for now, I'll narrow it to specific ports later |
| 3 | DNS to gateway | TRUSTED net → TRUSTED address : 53 | Name lookups go through the firewall so the blocklists apply |
| 4 | Trusted to internet only | TRUSTED net → `!RFC1918` : any | Browsing and streaming, with no path to CAMERAS or IOT |
| 5 | Admin WS to switch GUI (HTTP only) | `ADMIN_WS` → switch IP : 80, **log** | The SODOLA switch only serves HTTP, so plain-text access is locked to one PC, one device, one port |
| 6 | TRUSTED block and log all else | TRUSTED net → any, **block, log** | Records anything a personal device tries that isn't on the list |

### SERVERS: the back office

Servers can update and resolve names. They never start connections into my personal devices or MGMT.

| # | Rule | Source → Destination : Port | Why |
|---|---|---|---|
| 1 | SERVERS DNS to gateway | SERVERS net → SERVERS address : 53 TCP/UDP | VMs can resolve names from day one |
| 2 | SERVERS to internet only (updates) | SERVERS net → `!RFC1918` : any | VMs can patch themselves but can't reach other zones |
| 3 | SERVERS block and log all else | SERVERS net → any, **block, log** | If a server ever gets compromised it can't pivot to TRUSTED or MGMT |

### CAMERAS: the locked closet

Cameras can ask what time it is and nothing else. They never touch the internet.

| # | Rule | Source → Destination : Port | Why |
|---|---|---|---|
| 1 | NTP for camera timestamps | CAMERAS net → CAMERAS address : 123 UDP | Correct timestamps so the footage is actually usable as evidence |
| 2 | Camera jail, block and log everything | CAMERAS net → any, **block, log** | No phoning home to vendor clouds and no reaching other zones. The log shows me what the cameras *try* to do |

Cameras are some of the sketchiest devices you can put on a network. They run firmware that rarely gets updated and a lot of them love calling home. Locking them in a jail means even if one gets popped, it's a dead end.

### IOT: the lobby kiosks

Smart devices can reach their cloud services and nothing internal. A compromised smart plug is a dead end.

| # | Rule | Source → Destination : Port | Why |
|---|---|---|---|
| 1 | IoT to internet only | IOT net → `!RFC1918` : any | Devices reach their apps and clouds but not other zones |
| 2 | IoT DNS to gateway | IOT net → IOT address : 53 TCP/UDP | Lookups go through the firewall so the blocklists apply |
| 3 | IOT block and log all else | IOT net → any, **block, log** | Catches lateral movement, like a TV scanning the network for other devices |

---

## NAT: Forcing IoT DNS Through the Firewall

A lot of smart devices have a DNS server hardcoded into them, usually something like `8.8.8.8`. That's a problem because it lets them skip right past my DNS filtering. So there's one destination NAT rule that catches that and redirects it back to my firewall.

| Rule | Match | Redirect to | Filter rule |
|---|---|---|---|
| IoT force DNS to firewall | IOT net → NOT this firewall : 53 TCP/UDP | `127.0.0.1:53` (the firewall's own resolver) | Pass (associated) |

Think of it like a mail room. The device writes Google's address on the envelope, but the mail room grabs it anyway and answers it themselves. The device has no idea.

**The limit:** DNS-over-HTTPS hides DNS lookups inside normal port 443 web traffic, so this rule can't catch that. Most cheap IoT gear doesn't use it, but it's worth knowing.

---

## DNS Filtering

Unbound (the firewall's DNS resolver) blocks around **981,554** ad, tracker, malware and phishing domains for every VLAN.

| Setting | Value | Why |
|---|---|---|
| Hagezi Multi NORMAL | ~177k domains | Blocks ads and trackers. It leaves click-tracking links alone on purpose so links I actually choose to click still work |
| Hagezi Threat Intelligence Feeds | ~830k domains | Blocks known malware, phishing and command-and-control domains. If a device gets infected, it can't reach its controller by name |
| abuse.ch ThreatFox | Removed | The download URL started returning HTTP 410 (Gone) and broke the blocklist from loading. Hagezi's threat feed already includes ThreatFox data anyway |
| Source nets | All VLANs | One policy covers the whole network |
| DNSSEC | Enabled | Fake DNS answers get rejected |
| Hide identity and version | Enabled | Outsiders can't fingerprint what resolver software I'm running |

Blocked lookups get answered with `0.0.0.0`, so the request just goes nowhere. Combine that with the IoT DNS redirect and devices can't get around the blocklist by using an outside DNS server.

**Lesson learned:** the blocklist showed as "enabled" while it was actually loading nothing. I only caught it because I checked the Unbound log and saw the 410 error. Turning a security control on isn't the same as it working. You have to verify it.

---

## Intrusion Detection (Suricata)

Suricata is running in **detect-only mode (IDS)**. It alerts on suspicious traffic but doesn't block anything yet. That's on purpose. You want to learn what normal looks like on your network before you let something start blocking traffic, otherwise you end up breaking your own stuff.

| Setting | Value | Why |
|---|---|---|
| Mode | PCAP live mode (IDS), IPS off | Watch first, block later once I understand the alerts |
| Interface | The internal parent interface that carries every VLAN | Sees internal traffic with real device IPs. Watching WAN would show every device as the same IP and flood me with alerts from internet scans that are already getting blocked |
| Rulesets | ET Open (all categories) | Free, community-maintained detection rules |
| Rule updates | Daily | New threat signatures get pulled in automatically |
| Logging | Syslog alerts enabled | Ready to forward to Wazuh once it's running |

Because the VLAN ID is the third octet of every IP, I can still tell which zone an alert came from even though it's all one interface. `10.X.20.x` is TRUSTED, `10.X.50.x` is IOT, and so on.

### IDS triage example

On 12/17/2026, two alerts fired at the same time for my admin workstation. I dug in and it turned out to be a false positive.

| Step | What I found |
|---|---|
| Alerts | "ET INFO Packed Executable Download" and "ET HUNTING SUSPICIOUS Dotted Quad Host MZ Response". Basically a Windows `.exe` got downloaded over HTTP from a bare IP address with no domain name |
| File | An `am_delta_patch_...exe`, which is a Microsoft Defender definition update |
| Origin | The request pointed back to `download.windowsupdate.com` |
| User agent | `Microsoft-Delivery-Optimization`, the Windows update service |
| Explanation | The bare IP was most likely an ISP-hosted Microsoft cache server, which is why there was no domain name |
| Verdict | Benign. Four separate clues all pointed the same direction |
| Decision | Kept the rule enabled. Real malware droppers look exactly like this, so I'd rather triage a false positive than miss the real thing |

---

## DHCP and IPv6

| Change | Before | After | Why |
|---|---|---|---|
| MGMT DHCP pool | ~205 addresses | 11 addresses | All MGMT gear uses static IPs. A tiny pool means a random device on MGMT stands out right away |
| IPv6 | Half-configured on WAN, allow-any LAN rule present | Disabled on WAN, LAN rule retired | Every rule here is IPv4. A half-set-up IPv6 path is basically a second door with no guard |
| Timezone | UTC | America/New_York | Logs and alerts show my local time so I don't have to do math |

---

## Staged and Retired Rules

Disabled rules can't match any traffic. **Staged** rules are built ahead of time for services I haven't set up yet. **Retired** rules are kept around for a little bit as a one-click rollback.

| Rule | Zone | State | Why |
|---|---|---|---|
| Frigate pulls camera streams (`FRIGATE_HOST` → `CAMERA_HOSTS` : 554, **log**) | SERVERS | Staged | Frigate pulls RTSP video *from* the cameras. The cameras never start anything, so they stay jailed. Reolink might also need port 80 for HTTP-FLV streams |
| HA controls IoT devices (`HA_HOST` → IOT net) | SERVERS | Staged | Home Assistant needs to reach into IOT to control plugs and lights |
| Game server rules (DNS, internet, admin SSH) | GAME, TRUSTED | Retired | I'm not hosting a game server right now. Unused paths get removed to shrink the attack surface |
| Default allow LAN to any (IPv4 and IPv6) | MGMT | Retired | Replaced by the four MGMT rules. Deleting after a week with no problems |

**Important:** when a staged rule gets turned on, it has to be moved **above** that zone's block + log rule. New rules land at the bottom of the list in OPNsense, and since first match wins, the block rule would catch the traffic before it ever reached the new allow rule.

Why stage them at all? If I wait until launch day to write the rules, I'll be in a rush and probably make them too loose just to get things working. Building them now with reserved IPs means least-privilege access is ready before the service even exists.

---

## Hardening Impact

The biggest change was MGMT going from "reach anything" to "updates only," and every zone now logs what it gets refused.

| Area | Before | After | Risk reduced |
|---|---|---|---|
| MGMT egress | Allow any to any | DNS, NTP and internet only, then block + log | A device plugged into MGMT can't reach workstations, cameras or IoT |
| Admin access | Port 80 allowed, so plain-text admin to all of MGMT | Port 80 removed. HTTP only from admin PC to the switch | Logins aren't sent in clear text to the firewall or Proxmox |
| IoT DNS | No DNS rule, devices could use any outside resolver | DNS to gateway, outside DNS forcibly redirected | Hardcoded resolvers can't bypass filtering, and lookups are visible |
| Visibility | Implicit deny dropped traffic silently | Named block + log rule on every zone | Lateral movement attempts show up in Live View, ready for a SIEM |
| SERVERS | No rules, VMs couldn't even update | DNS and updates allowed, everything else blocked | Servers stay patched without being able to pivot |
| Attack surface | Game server rules active | Retired | Fewer open paths to defend |
| Future services | Rules would be written at launch under pressure | Aliases and disabled rules staged with reserved IPs | Least privilege is ready before the service exists |
| DNS filtering | Every domain resolved | ~981k bad domains blocked network-wide | Malware can't reach known C2 domains, ads and trackers cut |
| DNS integrity | No DNSSEC, resolver version exposed | DNSSEC on, identity and version hidden | Fake answers rejected, resolver harder to fingerprint |
| Threat detection | No inspection of traffic | Suricata IDS with daily ET Open updates | Suspicious internal traffic gets flagged with the real device IP |
| IPv6 | Half-configured | Disabled | No unguarded side door around the IPv4 rules |
| MGMT DHCP | 205-address pool | 11-address pool | Unknown devices on MGMT stand out immediately |

This whole design is least privilege at the network layer. Every zone gets the minimum it needs and nothing more. It's the same idea as scoping Azure RBAC to one storage account instead of handing someone the whole subscription, which is basically what I do at work every day.

---

## Validation

I don't trust a rule until I've tested it. Everything below was tested on 12/17/2026.

| Test | Expected | Result |
|---|---|---|
| `apt update` from the Proxmox host | Succeeds | ✅ Packages pulled from Debian and Proxmox mirrors |
| Ping the admin workstation from the Proxmox host | Fails and gets logged | ✅ Blocked by "MGMT block and log all else" in Live View |
| Open the switch GUI from the admin PC | Hits the narrow switch rule | ✅ Matched "Admin WS to switch GUI (HTTP only)" |
| Unbound log after applying blocklists | Blocklist loads | ✅ "blocklist loaded. length is 981554" |
| Blocklist Tester: `pagead2.googlesyndication.com` from the admin PC | Blocked | ✅ Blocked by Hagezi Multi NORMAL, answered `0.0.0.0` |
| Suricata Alerts tab | Alerts show internal device IPs | ✅ Alerts tied to the admin PC, including the Defender false positive |

---

## Open Items

- [ ] Delete the retired GAME and default LAN rules after a week with no problems
- [ ] Narrow "Trusted to services" down to the specific ports I actually use
- [ ] Narrow `CAMERA_HOSTS` to individual camera IPs once the cameras are installed
- [ ] **Home Assistant launch:** add the DHCP reservation, enable the staged rule, move it above the SERVERS block rule, add mDNS repeater or IoT → HA rules if needed
- [ ] **Cameras + Frigate launch:** add DHCP reservations, enable the staged rule, add port 80 if Reolink HTTP-FLV streams are used
- [ ] Set up Monit email alerts once I have an alerts address on my own domain
- [ ] Test the IoT DNS redirect: from an IoT device, a blocked domain queried at `8.8.8.8` should come back `0.0.0.0`
- [ ] Forward Suricata and firewall logs to Wazuh once it's running on SERVERS
- [ ] Look at switching Suricata to IPS (blocking) mode after a few weeks of reviewing alerts
