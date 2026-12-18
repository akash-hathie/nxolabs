# nxolabs Lessons Learned

This is the stuff that tripped me up while building the lab, what I figured out, and what I do differently now. Honestly I learned more from the things that broke than the things that worked the first time.

Each lesson follows the same format: **what happened**, **why it happened**, **how I fixed it**, and **the takeaway**.

For how everything is set up, check out [02-network-design.md](02-network-design.md) and [01-firewall-policy.md](01-firewall-policy.md).

---

## Quick List

| # | Lesson | Area |
|---|---|---|
| 1 | The switch was silently dropping traffic | Switching |
| 2 | Firewall rules go on the source interface, not the destination | Firewall |
| 3 | Saving a change isn't the same as applying it | General |
| 4 | New rules land at the bottom, and first match wins | Firewall |
| 5 | "Enabled" doesn't mean "working" | DNS filtering |
| 6 | Not every IDS alert is an attack | Threat detection |
| 7 | Where you point the IDS matters | Threat detection |
| 8 | Anything a rule points to needs a fixed IP | Addressing |
| 9 | Disable first, delete later | Change management |
| 10 | Build the rules before the service exists | Firewall |
| 11 | A half-configured IPv6 is a side door | Firewall |
| 12 | Tutorials don't always match your version | General |
| 13 | Plain-text admin was allowed and I didn't notice | Hardening |
| 14 | Some setups need things you don't have yet | Alerting |

---

## 1. The switch was silently dropping traffic

**What happened:** Traffic to my Proxmox host was just disappearing. No errors, nothing obvious. The port was up, the VLANs were configured, it just didn't work.

**Why:** The SODOLA switch has a firmware bug. If a trunk port's native VLAN matches a VLAN that's also tagged on that port, it drops those tagged frames. My Proxmox port had VLAN 10 as native *and* tagged, so VLAN 10 traffic went nowhere.

**Fix:** I parked that port's native VLAN on VLAN 1 (which nothing uses) and ran all the real traffic tagged. No more overlap, no more dropped frames.

**Takeaway:** Cheap hardware has quirks the manual won't tell you about. When the config looks right and it still doesn't work, the device itself might be the problem. Bonus: keeping VLAN 1 empty also shuts down native VLAN attacks like VLAN hopping, so the fix made the network more secure too.

---

## 2. Firewall rules go on the source interface, not the destination

**What happened:** When I first started writing rules, I thought about them from the destination side. "I want TRUSTED to reach SERVERS, so I'll put the rule on SERVERS." It didn't work.

**Why:** OPNsense filters traffic where it *enters* the firewall. Traffic from TRUSTED enters on the TRUSTED interface, so that's where the rule has to live.

**Fix:** I flipped my thinking. Every rule now lives on the interface where the conversation *starts*.

**Takeaway:** Think of each interface as a door with a bouncer. The bouncer checks you when you walk *in*, not when you walk out the other side. Once this clicked, the whole rule set made way more sense.

---

## 3. Saving a change isn't the same as applying it

**What happened:** More than once I "made a change," tested it, and nothing was different.

**Why:** OPNsense, Dnsmasq and the SODOLA switch all separate **saving** a change from **applying** it. Saving just writes it down. Applying is what actually makes it live. On the switch, if you apply but don't save, a reboot or power blip wipes it out.

**Fix:** My routine now is save, apply, then actually test before I call anything done. For the switch, I rebooted it once to prove the config survives.

**Takeaway:** Never assume a change is live just because you clicked a button. Verify it.

---

## 4. New rules land at the bottom, and first match wins

**What happened:** I added an allow rule and it didn't do anything. Traffic kept getting blocked.

**Why:** Two things combined. OPNsense adds new rules to the **bottom** of the list, and it reads rules **top to bottom and stops at the first match**. My new allow rule was sitting under the block + log rule, so the block rule caught the traffic first and the allow rule never got a chance.

**Fix:** Move new rules above the block rule (the ← arrow in OPNsense). I also wrote a note on my staged Frigate and Home Assistant rules reminding future me to move them up when I enable them.

**Takeaway:** Rule order *is* the policy. The same rules in a different order can do completely different things.

---

## 5. "Enabled" doesn't mean "working"

**What happened:** My DNS blocklists showed as enabled in the GUI, but they were actually loading nothing. Every domain was still resolving.

**Why:** One of the feeds I added (abuse.ch ThreatFox) started returning **HTTP 410 (Gone)**. Its download URL was dead, and that broke the whole blocklist from loading.

**Fix:** I found the 410 error in the Unbound log, removed the dead feed (Hagezi's threat feed already includes ThreatFox data anyway), and re-applied. Then I confirmed it with the log ("blocklist loaded. length is 981554") and the built-in Blocklist Tester, which showed an ad domain getting blocked.

**Takeaway:** This one stuck with me the most. A security control that *looks* on but isn't working is worse than one that's off, because you think you're protected. Always verify controls, don't assume them.

---

## 6. Not every IDS alert is an attack

**What happened:** Right after turning on Suricata, two alerts fired at the same time for my admin workstation: "Packed Executable Download" and "Dotted Quad Host MZ Response." Basically, a Windows `.exe` got downloaded over HTTP from a bare IP address with no domain name. That's a textbook malware dropper pattern.

**Why:** I dug into it instead of panicking. The file was a Microsoft Defender definition update, the request traced back to Windows Update, the user agent was the Windows update service, and the bare IP was most likely an ISP-hosted Microsoft cache server. Four separate clues all said the same thing: false positive.

**Fix:** Nothing to fix. I **kept the rule enabled**, because real malware looks exactly like this and I'd rather triage a false positive than miss the real thing.

**Takeaway:** The answer to a noisy alert isn't turning the rule off. It's investigating, writing down why it was benign, and moving on. That's the actual job of a SOC analyst.

---

## 7. Where you point the IDS matters

**What happened:** When setting up Suricata, I had to decide which interface it should watch.

**Why:** If I put it on the WAN, every alert would show my firewall's single outside IP, so I'd have no idea which device caused it. It would also flood me with alerts from internet scans that the firewall is already blocking anyway.

**Fix:** I put it on the internal interface that carries every VLAN. Now alerts show the real device IP, and since the VLAN ID is the third octet, I can tell the zone at a glance.

**Takeaway:** Visibility depends on where you look. Watching the right spot gives you useful alerts instead of noise.

---

## 8. Anything a rule points to needs a fixed IP

**What happened:** While building aliases, I realized a bunch of my rules depended on specific devices having specific IPs.

**Why:** If DHCP ever handed my admin workstation a different address, the admin rule would silently stop working. No error, just locked out.

**Fix:** Every device a rule references gets a fixed IP or DHCP reservation. I also pre-reserved IPs for Frigate and Home Assistant before they even exist.

**Takeaway:** Firewall rules and IP addresses are tied together. If one can drift, the other breaks quietly.

---

## 9. Disable first, delete later

**What happened:** When I locked down MGMT, I needed to get rid of the default "allow LAN to anything" rules.

**Why:** If I deleted them and something broke, I'd have to rebuild them from memory while possibly being locked out.

**Fix:** I **disabled** them instead of deleting them. If something breaks, it's a one-click rollback. After a week with no problems, they get deleted. Same thing with the retired GAME rules.

**Takeaway:** Always have a rollback plan. This is basically change management, same idea as at work.

---

## 10. Build the rules before the service exists

**What happened:** I'm planning to add Frigate and Home Assistant, and both need cross-VLAN access.

**Why:** If I wait until launch day, I'll be in a rush to get things working and probably write rules that are way too loose.

**Fix:** I built both rules ahead of time, disabled, with reserved IPs and aliases. When the services go live, I just flip them on and move them above the block rule.

**Takeaway:** Least privilege is easier to plan calmly than to retrofit under pressure.

---

## 11. A half-configured IPv6 is a side door

**What happened:** While reviewing the firewall, I found IPv6 was half set up on the WAN, and there was a default allow-any IPv6 rule on LAN.

**Why:** Every rule I wrote is IPv4. An IPv6 path I wasn't paying attention to could get around all of them.

**Fix:** Disabled IPv6 on the WAN and retired the IPv6 allow rule.

**Takeaway:** You can lock the front door really well and still forget the back door. If you're not actively securing something, turn it off.

---

## 12. Tutorials don't always match your version

**What happened:** Guides kept telling me to go to "Port Forward" in OPNsense, and I couldn't find it.

**Why:** My version of OPNsense calls it **Destination NAT** now. Same feature, new name.

**Fix:** Found it under the new name and set up the rule that forces IoT DNS through the firewall.

**Takeaway:** Software changes faster than tutorials do. Understand *what* the feature does, not just where the button is, and you'll be able to find it no matter what it's called.

---

## 13. Plain-text admin was allowed and I didn't notice

**What happened:** While reviewing my aliases, I noticed port 80 (plain HTTP) was in `ADMIN_PORTS`.

**Why:** That meant admin logins to the firewall and Proxmox could go over HTTP, which sends credentials in clear text.

**Fix:** Removed port 80 from `ADMIN_PORTS`. The SODOLA switch only supports HTTP, so it got its own separate rule locked to one PC, one device and one port.

**Takeaway:** Review your own work. Something that seemed fine when I built it was actually a gap when I came back to it.

---

## 14. Some setups need things you don't have yet

**What happened:** I tried to set up Monit email alerts on the firewall using Gmail, but app passwords weren't available on my account.

**Why:** Gmail locks app passwords behind certain account settings, so it wasn't an option.

**Fix:** Parked it. I'm going to set up an alerts email address on my own domain and use that instead.

**Takeaway:** Not everything has to be finished in one sitting. It's better to write it down as an open item than to force a sketchy workaround.

---

## Big Picture

If I had to sum all of this up:

- **Verify, don't assume.** Test every change, check the logs, and prove it works.
- **Order and placement matter.** Where a rule lives and where it sits in the list decide what it does.
- **Always have a way back.** Disable before deleting, and stage before launching.
- **Write it down.** Half of these I only remembered because I took notes while troubleshooting.
