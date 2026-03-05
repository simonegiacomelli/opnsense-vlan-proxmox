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
