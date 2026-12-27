---
layout: page
title: Vardhana Labs
permalink: /lab/
description: The home lab where I practice running servers, storage and networks.
lead: My home lab, where I practice running servers, storage and networks the way a real organization would.
---
<figure>
<div class="scroll">{% include lab_diagram.svg %}</div>
<figcaption>Simplified layout, December 2026. The UPS feeds both groups of servers.</figcaption>
</figure>

## Equipment

<table><tbody>
<tr><th scope="row">Large servers</th><td>Two HP ProLiant DL360p Gen8, 8 cores and 256 GB of RAM each</td></tr>
<tr><th scope="row">Storage servers</th><td>Dell C6100 with four nodes, 12 cores and 24 GB of RAM each, holding twelve 2 TB drives</td></tr>
<tr><th scope="row">Router</th><td>MikroTik RB5009, with WireGuard for remote access</td></tr>
<tr><th scope="row">Switches</th><td>Arista 7050S for 10G storage traffic, Juniper EX2200 for 1G management</td></tr>
<tr><th scope="row">Wireless</th><td>UniFi U7 Pro</td></tr>
<tr><th scope="row">Monitoring</th><td>Raspberry Pi 5 running the UniFi controller and Network UPS Tools</td></tr>
</tbody></table>

## How it runs

- **Five servers form one cluster.** They run Proxmox, with Ceph keeping three copies of all data across the drives.
- **One server stands alone.** It was reinstalled on December 22, 2026 to host a firewall and an isolated lab.
- **Servers are on only when I need them.** The storage drives have between four and seven and a half years of running time, so I don't add hours for nothing.
- **A power cut triggers a clean shutdown.** The [cluster project](/projects/cluster/) explains how it works and what went wrong the first time.

## Rules I follow

1. Every change gets logged with the time, the reason and how to undo it.
2. Storage changes happen one step at a time, with a health check between steps. I lost data once during a storage swap.
3. Keys over passwords, limited to only what they need wherever possible.
4. The home router stays a physical device, so a lab mistake can't take down the family's internet.

## How it got here

| When | What changed |
|---|---|
| August 2025 | First servers, bought at a college auction, and the first network plan |
| October 2025 | WireGuard remote access and the first UPS shutdown tests |
| January 2026 | Storage moved to 10G, and the cluster was rebuilt |
| December 2026 | Cluster brought back after months off, with a new automatic shutdown · one server became a firewall with an isolated lab behind it · phone alerts for power problems, hosted at home |

## Next

1. A practice company network with Active Directory, to attack and defend.
2. Phone alerts that also work away from home, over the VPN.
