---
layout: project
title: Server cluster revival
permalink: /projects/cluster/
description: Bringing six used servers back to a healthy Proxmox and Ceph cluster, with automatic shutdown on power loss.
lead: Six used servers, brought back to a healthy cluster that can shut itself down when the power fails.
status: "Working, and powered on when needed. Since December 22, 2026 it runs as a five-node cluster plus one standalone server."
---
## Specifications

As revived on December 19, 2026:

<table><tbody>
<tr><th scope="row">Servers</th><td>Two HP ProLiant DL360p Gen8 and a four-node Dell C6100</td></tr>
<tr><th scope="row">Compute</th><td>64 cores, 112 threads, about 600 GB of RAM</td></tr>
<tr><th scope="row">Storage</th><td>Ceph across twelve 2 TB drives, eleven in service, three copies of all data</td></tr>
<tr><th scope="row">Network</th><td>10G Arista switch for storage, Juniper switch for management, MikroTik router</td></tr>
<tr><th scope="row">Power</th><td>About 600 W with all six running, on a battery backup (UPS)</td></tr>
<tr><th scope="row">Tools</th><td>Proxmox, Ceph, Network UPS Tools and Bash, with AI-assisted scripting and troubleshooting</td></tr>
</tbody></table>

## Bringing it back

- **One server never joined the network.** Its management chip had hung, and the system waited on it for so long at boot that networking never started. I stopped the related drivers from loading. The next boot took 71 seconds with no failed services.
- **One drive kept crashing.** The disk itself was healthy, but it had logged more than 8,800 connection errors. The cause is a bad drive bay. I took that drive out of service, and Ceph kept every copy of the data.
- **Two servers had features switched off.** One couldn't run virtual machines and another was using half its threads. Both were BIOS settings.

By the end of the day all storage was healthy.

## Shutting down before the battery dies

A Raspberry Pi watches the UPS. After 60 seconds on battery it starts a shutdown in a fixed order, so storage stops cleanly. The Pi's key can only ask a server for three things: answer a ping, pause Ceph recovery, or shut down.

<figure>
<div class="time">
<span>Four Dell nodes</span><i style="width:60%"></i><b>1 min 26 s</b>
<span>First ProLiant</span><i style="width:97%"></i><b>2 min 19 s</b>
<span>Second ProLiant</span><i style="width:100%"></i><b>2 min 23 s</b>
</div>
<figcaption>First live shutdown, December 19. The groups go one after another, about six minutes in total.</figcaption>
</figure>

## It shut down when it shouldn't have

Two days later the whole cluster turned itself off while the wall power was fine. Starting the servers together had pushed the load up, so the UPS estimated a short runtime and raised its low-battery flag. My script treated that flag as an outage.

Now a low-battery warning only counts when the UPS is actually running on battery. About twenty minutes after the fix, the same warning came up during the next boot. The script logged it and left the cluster running.

## Retiring a node

On December 22 I removed one ProLiant from the live cluster, with storage healthy at each step, then reinstalled it as a standalone Proxmox server. It will host a firewall and an isolated lab network.

## Next

1. Make the shutdown faster. At full load the battery lasts about as long as the shutdown takes, which leaves no margin.
2. Repair the bad drive bay and return the twelfth drive to service.
3. Build the firewall and the isolated lab network.
