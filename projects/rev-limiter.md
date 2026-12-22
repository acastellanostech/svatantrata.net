---
layout: project
title: Go-kart rev limiter
permalink: /projects/rev-limiter/
description: An analog circuit designed to cut spark above 7,200 RPM on a modified Honda GX290.
lead: An analog circuit to cut the spark above 7,200 RPM, for a friend's go-kart.
status: "Designed and checked against the datasheet. Not built or tested yet."
---
The kart runs a heavily modified Honda GX290. Above roughly 7,200 RPM the valve springs can't close the valves fast enough, which costs power and can damage the engine. The limiter should cut the spark at that speed and let it back in as soon as the engine slows down.

<figure>
<div class="scroll">
<svg viewBox="0 0 960 150" role="img" aria-labelledby="rev-t"><title id="rev-t">Signal path: spark plug lead pickup, to LM2917 converting speed to voltage, to comparison with a dial, to an SCR that grounds the kill wire.</title>
<defs><marker id="b" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path class="arrow" d="M0 0L8 4L0 8Z"/></marker></defs>
<path class="wire" d="M200 75H258" marker-end="url(#b)"/><path class="wire" d="M440 75H498" marker-end="url(#b)"/><path class="wire" d="M680 75H738" marker-end="url(#b)"/>
<rect class="part" x="20" y="35" width="180" height="80"/><text x="110" y="70">Pickup</text><text class="s" x="110" y="92">5 turns on the plug lead</text>
<rect class="part hot" x="260" y="35" width="180" height="80"/><text class="w" x="350" y="70">Speed to voltage</text><text class="s w" x="350" y="92">120 Hz gives 2.0 V</text>
<rect class="part" x="500" y="35" width="180" height="80"/><text x="590" y="70">Compare</text><text class="s" x="590" y="92">against the dial setting</text>
<rect class="part" x="740" y="35" width="200" height="80"/><text x="840" y="70">SCR switch</text><text class="s" x="840" y="92">grounds the kill wire</text>
</svg></div>
<figcaption>One spark per turn means 7,200 RPM arrives as 120 pulses a second. An LM2917 chip handles the middle two steps.</figcaption>
</figure>

## Two mistakes caught on paper

I started from an AI-generated draft. Before ordering any parts, each pin and value was checked against the Texas Instruments datasheet, and two things had to change.

| Problem | Why it matters | Change |
|---|---|---|
| The supply resistor was too large for a 9 V battery | The chip would get about 4.4 mA, too little to hold its internal voltage steady | 330 Ω became 150 Ω, for about 9.6 mA |
| The output transistor had no supply connection | It couldn't have driven the switch that cuts the spark | Added a feed from the battery through a resistor |

One part of the original design is worth keeping. The dial and the speed signal both scale with the chip's supply voltage, so the limit shouldn't drift if that voltage changes.

## What could still go wrong

- **A dead battery means no limiter.** The battery has to be checked before each ride.
- **The kill wire's polarity is unknown.** The switch conducts in one direction only. If the ignition pulse is negative, the output stage has to change, so I'll measure it first.

## Next

1. Order parts and build the board.
2. Test it on the bench with a 120 Hz signal, away from the engine.
3. Measure the kill wire, then install and tune it with the rear wheels off the ground.
