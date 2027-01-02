---
layout: post
title: "One good password is not enough"
---
Let me start simply, with a question. Your main email: what could someone do if they had its password? I asked myself that over winter break and did not like the answer. So I spent a week fixing it.

### One password opened everything
**In short:** I had one long, strong password, and I used it in more than one place. That made it weak.

My email could reset almost every other account. The same password also protected my browser, which had my logins saved. One leak, and someone could go from one to the next, with the second-step codes landing in the same inbox.

"Looking back at it, it is really scary. There were so many ways of entry that someone could have into my entire account, and I would have been none the wiser."

The important accounts now each have their own random password from a generator, and they ask for a second step. I started with email, because email resets the rest.

### A laptop that is safe to lose
**In short:** if my laptop gets stolen, the thief gets a laptop, not my files.

The lock screen wants my finger and a hardware key together, or a long password. My private files moved into an encrypted vault (gocryptfs). Before I deleted the old copy, I compared all 7,551 files by content. Zero differences. My SSH key has a passphrase now too, so the laptop alone can't open my servers.

### I don't even trust my own laptop
**In short:** being on my Wi-Fi doesn't get you to my servers anymore.

Think of a door that only checks a key card. If someone copies my card and scans it, the system has no idea it was someone else. Network addresses work like that: IP and MAC addresses can be copied. So my router no longer trusts my laptop for having the right address. The way in is a VPN (WireGuard), where every device proves itself with a secret key that is never sent.

I also gave game servers their own network, closed off from the house. Then I put a test machine inside and tried to break out. Every attempt just hung. That alone proves nothing, it could have been a bad cable, so I checked the router. Its two drop rules had gone from 0 to 85 blocked packets.

### What I learned
- **A strong password used twice is a weak password.** Just because one password is secure doesn't mean all of them become secure just because you use the same one.
- **Compare before you delete.** 7,551 files, zero differences, then the old copy went.
- **"It didn't work" is not proof.** The counter going from 0 to 85 is.

### If this sounds like you
Act now, don't wait. Start with the big things: email, banking, your password manager. Don't make a password up in your head. Let a generator do it, write it down, put it somewhere safe, and go on your way.

### Next
Moving my game servers into their new network for good.

*Drafted with AI help from my own change log.*
