---
title: "Retrofitting a Quickmill Orione with an Inkbird PID"
tags: [coffee]
description: "A PID controller replaces the Orione's coffee thermostat and holds the thermoblock within ±0.5 °C instead of letting it swing."
hero: /assets/img/posts/espresso-pid-mod/hero-wide-v2.jpeg
hero_alt: "The Inkbird PID controller mounted on top of the Quickmill Orione 3000, with both the measured and the set temperature reading 107.0 °C"
---

## Introduction

The Orione 3000 is a single-circuit machine, where the water is heated on its way through an aluminium thermoblock instead of a hot water tank. This has the appeal that the machine heats up very quickly, but at the cost of large temperature swings (people online report ±10 °C and more). This works as follows: a bimetal thermostat clicks the heater off whenever the temperature surpasses a certain value and only reconnects it to the circuit when it drops below a certain value. Due to the inertia of the heating process, the resulting temperature difference can be substantial. Getting the right temperature for shot extraction (or, if you're less picky, just reasonably reproducible shots) therefore requires what is called temperature surfing: heating up, flushing, extracting, repeat.

With a PID, a thermocouple on the block feeds a controller, which pulses the heater through a solid-state relay (SSR). The SSR switches the heater on and off more frequently, silently, and doesn't wear out like a mechanical contact. The result is much better temperature stability.

## Parts and tools

| Item                                                          | Notes                                                                             |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Inkbird ITC-106VH PID controller                              | The VH variant runs on mains voltage; commonly sold as a kit with sensor and SSR  |
| K-type thermocouple                                           | Kit sensor usually has an M6 thread; the block has M4 holes though                |
| Solid-state relay (SSR)                                       | DC control input, AC load side for the heater                                     |
| **Heat-resistant** high and low voltage wire, connectors etc. | Original thermostat wires are too short to reach the SSR                          |
| Thermal paste                                                 | CPU paste works; fills the sensor cavity                                          |
| Perforated metal strap                                        | Holds the sensor firmly on the block                                              |
| Housing for the controller                                    | A simple 50×50 mm metal square profile tube will do                               |
| Multimeter                                                    | Continuity checks                                                                 |

The kit I used is the [Inkbird ITC-106VH PID kit on AliExpress](https://www.aliexpress.com/item/1005008228145401.html), which comes with the SSR, thermocouple, and of course the controller itself.

## Safety note

This mod works on 230 V mains inside a machine full of water. Mistakes can kill you or start a fire, so only do it if you're qualified, or have someone who is check your work.

- Unplug the machine before opening it, every time.
- Everything metal must stay earthed. The lid is only grounded through its screws to the chassis, so an SSR mounted on the lid needs all screws in, or better, its own green-yellow earth lead.
- A metal controller housing needs the same treatment.
- Check with the multimeter (unplugged): the mains earth pin, chassis, lid and controller housing should all show continuity to each other.

## Wiring

The SSR takes over the coffee thermostat's job; the steam thermostat stays exactly as it was. No parts need removing, only the lid.

<div class="photo-pair">
  <figure>
    <img src="/assets/img/posts/espresso-pid-mod/coffee_machine_before.jpeg" alt="The Quickmill Orione 3000 with its lid off before the mod: the original wiring around the round aluminium thermoblock, with the PID controller on the table in front">
    <figcaption>Before</figcaption>
  </figure>
  <figure>
    <img src="/assets/img/posts/espresso-pid-mod/coffee_machine_after.jpeg" alt="The Orione 3000 after the mod: the Inkbird SSR-25 DA solid-state relay screwed to the underside of the open lid, with new wires running to the thermoblock and the thermocouple lead routed down to it">
    <figcaption>After: the relay on the lid, wired in place of the coffee thermostat</figcaption>
  </figure>
</div>

1. The block has two bimetal thermostats. Trace from the steam toggle switch to find the steam one and leave it alone. In my case it is the one towards the back of the machine. The other one is the coffee thermostat, which controls the brew temperature.
2. Pull both leads off the coffee thermostat and connect them to the SSR's load side. You will need new wires because the originals are too short. The old thermostat stays in place, but disconnected. For a first trial phase, I used the old thermostat to fix the thermocouple in place and later replaced it with a perforated metal strap.
3. Connect the controller's output to the SSR's control input, minding polarity.
4. Power the controller from the main switch so it turns on with the machine.
5. Connect the thermocouple to the controller's sensor terminals per the Inkbird manual. Be mindful here, since other versions of the Inkbird might have different terminal numbering.

Steaming still works as before: the steam thermostat decides when to heat.
## Sensor mounting

The sensor must be fixed so it cannot come loose. If it drops off and reads air temperature, the PID heats nonstop until the block's thermal fuse blows (best case scenario).

- Most kit sensors have an M6 thread, but the block has M4 bores. Some sensors have caps that unscrew, but unfortunately mine doesn't. Therefore, I needed the perforated metal strap to hold the sensor in place in one of the larger cavities.
- Fill the cavity with thermal paste first, insert the probe, then clamp it down with perforated strap.

## Controller housing

The 48×48 mm Inkbird fits snugly in a 50×50 mm aluminium square tube mounted on the machine's top. I used two longer screws and spacers to get the PID display a bit higher up for better legibility. The SSR is screwed to the underside of the lid, inside the machine.

## Settings and tuning

The Inkbird's auto-tune gives poor results, and values I found online often don't match my model's parameter ranges. After some back-and-forth tuning by hand, warmup is now fast and the block temperature recovers quickly during a shot. I started with settings I found online and ended up with the values in the right-most column. Note that the Inkbird manual isn't very clear about what these parameters concretely represent, so adjusting them is mostly an empirical process:

|Parameter|Meaning|Start|Final|
|---|---|---|---|
|P|Proportional band|60|40|
|I|Integral / reset time|1500|1 (the minimum)|
|d|Derivative / rate time|40|60|
|Ctl|Control cycle time|4 s|4 s|
|Setpoint|Block temperature|107 °C|107 °C for darker roasts, up to 109 °C for lighter ones|

I tried both extremes for I: dropping it from 1500 to its minimum of 1 brought the startup overshoot down to about 8 °C, at the cost of slightly more oscillation around the setpoint. At steady state the block holds within ±0.5 °C, but I never managed to eliminate the startup overshoot entirely.

## Results and credits

For this project I closely followed Michael Zöllner's guide linked below, written for the Quickmill 3035 Pegaso, which shares the Orione's thermoblock design. The machine now heats up fast and, despite the startup overshoot, is stable after about 5 minutes. It holds its setpoint within ±0.5 °C at idle, and responds quickly when pulling a shot. I made this mod in February 2026, and after nearly daily use since, I'm quite happy with the result.

{% comment %}
TODO(moritz): measure the temperature curve before and after the mod, and the shot-to-shot spread.
Add the plot once it exists (run scripts/optimize-images.sh on the folder first):
![Brew temperature before and after the PID mod](/assets/img/posts/espresso-pid-mod/temp-curve.png)
{% endcomment %}


Sources:

- [Einbau eines PID-Reglers in die Quickmill — Michael Zöllner](https://blog.zllnr.com/2020/04/14/einbau-eines-pid-reglers/) (article and comments)
- [Kaffee-Netz: Quickmill Orione 3000 PID thread](https://www.kaffee-netz.de/threads/quickmill-orione-3000-meine-erfahrungen-mit-pid-aufruestung.110061/) (Orione-specific builds; cycle-time tip on [page 3](https://www.kaffee-netz.de/threads/quickmill-orione-3000-meine-erfahrungen-mit-pid-aufruestung.110061/page-3))
