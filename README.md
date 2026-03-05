# OPNsense VLAN Isolation on Proxmox

## Current Setup

I have a Proxmox host with two bridges:

- **vmbr0**
- **vmbr1**

An **OPNsense** VM is configured on both networks and acts as the router.

## Goal

I want to create a configuration using **VLANs** to build isolated sub-networks, with the following constraints:

- **Scalability**: Adding a new VLAN should NOT require a quadratic number of rules/configurations relative to the number of VLANs. The rule count should grow linearly (or ideally stay constant) as new VLANs are added.
- **Default deny** is preferred.
- Each VLAN **can reach the Internet**, but **cannot reach other private VLANs** unless explicitly allowed.
- Clients in every VLAN should still be able to reach **OPNsense** for **DNS**, **NTP**, and **DHCP** services.

## Question

How can I configure my OPNsense firewall and the Proxmox VLAN(s) to achieve this?


Goal recap (what you asked for)

* Default deny.
* Every VLAN: Internet access allowed.
* No VLAN-to-VLAN access unless explicitly allowed.
* Clients must still reach OPNsense itself for DNS/NTP/DHCP.
* Avoid “rules grow quadratically with VLAN count”.

The trick is: don’t write per-VLAN rules; write one shared ruleset that applies to a “zone” (interface group), and use one alias that represents “all my internal nets”. When you add a VLAN, you only:

1. add the interface to the group, and
2. add its subnet to the alias.

This stays O(1) per VLAN.

────────────────────────────────────────

1. Proxmox side (VLAN trunk + VLAN-aware bridge)

A common clean layout in Proxmox is:

* vmbr0 = WAN (untagged, no VLANs; OPNsense WAN vNIC attached here)
* vmbr1 = LAN trunk (VLAN-aware bridge; OPNsense LAN/trunk vNIC attached here; all internal VLANs ride as tags)

On vmbr1:

* Enable “VLAN aware” on the Linux bridge.
* The physical NIC connected to your managed switch should be a trunk (tagged VLANs) on the switch side.
* For normal VMs/CTs: set the VLAN tag directly on the VM NIC in Proxmox (so you don’t create vmbr1.10, vmbr1.20… bridges everywhere). This is exactly what VLAN-aware bridge support is for. ([Proxmox VE][1])

For the OPNsense VM:

* Add a vNIC on vmbr0 for WAN (no VLAN tag).
* Add a vNIC on vmbr1 for LAN trunk (IMPORTANT: leave VLAN tag empty on this vNIC so it behaves as a trunk carrying all VLANs into OPNsense). This is the typical “router-on-a-stick” style for Proxmox+OPNsense VLAN setups. ([Proxmox Support Forum][2])

────────────────────────────────────────
2) OPNsense side (create VLAN interfaces)

On OPNsense:

* Interfaces → Devices → VLAN: create VLANs on the parent interface that corresponds to the vmbr1 vNIC (e.g., vtnet1). ([docs.opnsense.org][3])
* Interfaces → Assignments: assign each VLAN, enable it, give it an IP (gateway for that VLAN).
* If OPNsense will provide DHCP: enable DHCP server per VLAN interface (Services → DHCPv4 → [VLANx]).

Inter-VLAN routing is automatically possible once you have multiple L3 interfaces, so your firewall rules are what enforce isolation. ([docs.opnsense.org][3])

Also check NAT:

* Firewall → NAT → Outbound: “Automatic outbound NAT” usually “just works” for “many internal VLANs → one WAN”. If you’ve customized outbound NAT before, consider “Hybrid” so you can keep specific entries but still auto-add new VLANs cleanly.

────────────────────────────────────────
3) The scalable firewall design (one group ruleset + one alias)

Key OPNsense facts to use:

* You can group interfaces and apply one ruleset to the group. ([docs.opnsense.org][4])
* Rule processing order matters: Floating first, then Group rules, then per-interface rules. ([docs.opnsense.org][5])
* OPNsense even documents “security zones” using grouped interfaces (same idea). ([docs.opnsense.org][6])

3.1 Create an Interface Group (your “zone”)

* Firewall → Groups
* Create a group, e.g. “VLANS_INTERNAL”
* Add every internal VLAN interface to this group (not WAN).
  Now you can write the “default VLAN policy” once on the group tab.

3.2 Create one alias that represents “all internal networks”

* Firewall → Aliases
* Create an alias, e.g. “NET_LOCAL”
* Put every internal subnet in it (VLAN10 net, VLAN20 net, …).
  (You can include future/planned nets too.)

This alias is the secret sauce to stop VLAN-to-VLAN with one rule and not care how many VLANs exist. This “NET_LOCAL” pattern is commonly used for exactly your requirement. ([OPNsense Forum][7])

────────────────────────────────────────
4) The ruleset (put these on the GROUP: VLANS_INTERNAL)

Default deny is implicit in OPNsense if you don’t add pass rules.

Create these group rules in this order (top to bottom):

Rule A — allow clients to reach OPNsense services
Action: Pass
Interface: (group) VLANS_INTERNAL
Source: VLANS_INTERNAL net (or “any” within the group)
Destination: This Firewall
Ports (typical):

* DNS: TCP/UDP 53
* NTP: UDP 123
  If OPNsense is doing DHCP on each VLAN interface, also allow:
* DHCPv4: UDP 67-68 (client→server is 68→67, replies 67→68; easiest is “DHCP” predefined or 67-68 UDP)
  This “allow to This Firewall first” is important because later you will block access to other internal nets, and “This Firewall” traffic must still work. ([OPNsense Forum][8])

Rule B — allow Internet but deny access to any internal VLAN network (in one step)
Action: Pass
Interface: (group) VLANS_INTERNAL
Source: VLANS_INTERNAL net
Destination: ! NET_LOCAL   (destination inverted)
Destination port: any
This means: “from any VLAN, allow to anything that is NOT one of our internal subnets”. In practice, that’s Internet (and anything else not in NET_LOCAL), while all inter-VLAN destinations are excluded automatically.
This is the core rule that prevents cross-VLAN without needing per-VLAN deny rules, and adding a new VLAN only requires adding its subnet to NET_LOCAL. ([OPNsense Forum][7])

Optional Rule C — if you also want to block access to the Proxmox host management IP(s)
Add those IPs (or a “NET_MGMT” alias) into NET_LOCAL, or add a specific block rule above Rule B for those management addresses.

That’s it for the default policy: with just those two passes, everything else is denied by default.

What you do when adding a new VLAN:

* Add VLAN interface in OPNsense.
* Add interface to group VLANS_INTERNAL.
* Add its subnet to alias NET_LOCAL.
  No other rules required. ([docs.opnsense.org][4])

────────────────────────────────────────
5) Allowing explicit VLAN-to-VLAN exceptions (still scalable)

When you want an exception (e.g., VLAN20 can reach a server in VLAN10):

* Create an alias for the destination service(s) (e.g., “SRV_DNS”, “NAS”, “PRINTERS”) or for the destination VLAN net.
* Add a pass rule on the SOURCE VLAN interface tab (not the group) that allows only that needed traffic to the specific destination(s).
  Remember: rules are applied on the interface where the packet enters (source side). ([OPNsense Forum][9])

Because group rules are processed before interface rules, you can structure it either way:

* If your group rule “Pass to !NET_LOCAL” is the main Internet rule, then VLAN-to-VLAN is blocked by omission, so the per-VLAN exception should be an explicit allow to a specific internal destination placed on that VLAN interface (it will be evaluated after group rules). ([docs.opnsense.org][5])
  If you find ordering tricky, another pattern is:
* Use group rules for baseline (DNS/NTP + Internet),
* Use per-VLAN rules only for exceptions.

────────────────────────────────────────
6) Quick sanity checks / common gotchas

* If clients “have Internet IP and can ping 8.8.8.8 but DNS fails”, that’s usually because you blocked RFC1918/NET_LOCAL without first allowing DNS to “This Firewall”. Always keep Rule A above Rule B. ([OPNsense Forum][8])
* Make sure your switch port to Proxmox is a trunk (tagged VLANs allowed), otherwise VLANs will look “dead” no matter how perfect your firewall rules are.
* For troubleshooting: enable logging on the group rules and use Firewall → Log Files → Live View to see what rule is matching.

If you tell me:

* which bridge is WAN vs LAN trunk today (vmbr0/vmbr1),
* and whether OPNsense is doing DHCP/DNS or you have separate servers,
  I can suggest the exact minimal port set for Rule A (some people also allow ICMP to “This Firewall” for easier troubleshooting).

[1]: https://pve.proxmox.com/wiki/Network_Configuration?utm_source=chatgpt.com "Network Configuration"
[2]: https://forum.proxmox.com/threads/proxmox-opnsense-vlan.90634/?utm_source=chatgpt.com "[TUTORIAL] - Proxmox OPNsense VLAN"
[3]: https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html?utm_source=chatgpt.com "VLAN and LAGG Setup"
[4]: https://docs.opnsense.org/manual/firewall_groups.html?utm_source=chatgpt.com "[Interface] Groups"
[5]: https://docs.opnsense.org/manual/firewall.html?utm_source=chatgpt.com "Rules"
[6]: https://docs.opnsense.org/manual/how-tos/security-zones.html?utm_source=chatgpt.com "Security Zones"
[7]: https://forum.opnsense.org/index.php?topic=46094.0&utm_source=chatgpt.com "How to block inter vlan traffic?"
[8]: https://forum.opnsense.org/index.php?topic=30318.0&utm_source=chatgpt.com "Prevent communication between vlans with rfc1918"
[9]: https://forum.opnsense.org/index.php?topic=40972.0&utm_source=chatgpt.com "Firewall Rules Coming Through an Vlan Interface."
