---
layout: post
title: "The homelab comeback"
---
I haven't posted since January. Life filled up: I finished my associate degree, worked construction, did the STEM Catalyst program and started at UW–Madison. The lab sat switched off, and for a while I didn't know what to build next. Over winter break, I turned my servers back on. This is what broke, what I fixed, and what I built.

### Waking up six servers
**In short:** six old servers, months of sleep, and three different reasons they wouldn't start properly.

The cluster is six Proxmox nodes: two HP ProLiant DL360p Gen8 servers and a four-node Dell C6100, with Ceph spread across the C6100's drives. After months off, it didn't come back politely.

- **Stuck at boot:** a few nodes looped, looking for something to boot from. I fixed the boot order in the BIOS so the Proxmox drive comes first.
- **No network on one node:** its management chip (BMC) had hung. The IPMI drivers kept waiting for it, `udev` stalled for two minutes, and networking never started. I blacklisted those modules and rebuilt the initramfs. The next boot took 1 minute 11 seconds with zero failed units.
- **A failing drive connection:** one disk had logged 8,824 CRC errors (data getting damaged on the way between the disk and the server), but the disk itself was healthy. That points to the drive bay, so I masked that one Ceph OSD until I can fix it.

Ceph, which keeps copies of the data across the drives, finished with 97 of 97 placement groups active and clean.

### Teaching it to shut down by itself
**In short:** when the power goes out, everything should turn itself off safely before the battery is empty. My first version was a little too eager.

A Raspberry Pi running Network UPS Tools (NUT) watches the UPS over USB. After 60 seconds on battery, it sets the Ceph flags, shuts down the C6100 nodes together, then the ProLiants one at a time. The first live run took 6 minutes 12 seconds.

Two days later it shut everything down **while the power was on**. I was pretty confused: what? Why is everything shutting down? It wasn't a total surprise, because I'd run into something similar the last time I worked on the UPS. It was still spooky.

The cause was one status: `OL LB`, meaning on line power, low battery. The battery was at 100%, but all the servers booting at once pushed the estimated runtime under the 5-minute limit. My script saw `LB` and acted. Now it only acts if the status also says `OB`, on battery. The same warning came back about 20 minutes later, and this time it was ignored.

### A lab I'm allowed to attack
**In short:** I built a closed-off network where I can practice attacks without touching my family's internet.

I took one ProLiant out of the cluster and reinstalled it as a standalone Proxmox host. It runs an OPNsense firewall as a VM, with three separate networks: a transit network that can only reach the internet, a lab network, and an attack network.

Then I tried to break out of my own attack network. Five attempts, five blocked. The firewall log shows 187 tries and zero answers.

### What I learned
- **Test the bad day on purpose.** The shutdown script passed its dry run and still got a real morning wrong.
- **Stagger the boot.** Starting nodes one at a time cut the peak UPS load from 92% to 73%.
- **Log everything.** Every change gets the time, the reason and how to undo it. This post came straight out of that log.

### Next
A practice company network with Active Directory, to attack and defend, and a week of tightening security across the lab. I'm aiming for a post every two weeks.

*Drafted with AI help from my own change log.*
