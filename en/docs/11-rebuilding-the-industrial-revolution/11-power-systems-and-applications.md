# Power Systems and Applications

> **A generator is only a machine; connect it with wires, switches, fuses, earthing, lamps and motors into a network and you have electric power. This chapter covers starting from a small power station, getting electricity safely to every lamp and every machine, and using it for lighting, electroplating, refining copper and communication**

## ⚠️ Safety first

**Electricity cannot be seen, heard or smelled; you only find out when you touch it, and by then it may be too late.** This is the only chapter in all of part 11 whose hazard gives no outward sign at all in normal operation.

- ⚡ **Electric shock**: a few tens of milliamperes through the heart can cause ventricular fibrillation. Household 220 V is enough to kill, and DC of a few hundred volts is just as deadly; with wet hands or standing on damp ground, anything above 36 V is no longer reliably safe
- ⚡ **High voltage**: lines above 1000 V can discharge through the air when approached, and the ground round a fallen wire is live ("step voltage")
- 🔥 **Arcs**: opening a DC switch under load, short circuits and exploding fuses produce arcs of several thousand degrees Celsius that burn skin, spatter molten metal and set clothing alight; the ultraviolet from the arc burns the eyes
- 🔥 **Electrical fires**: wire too thin, loose joints, and fuses "uprated" with copper wire are the commonest causes of fire in self-built networks
- ☠️ **Electrolysis rooms**: chlorine is highly toxic; hydrogen mixed with air (or chlorine) explodes at a spark; the electrolytes are acids or alkalis
- 💡 **Vacuum glass**: evacuated bulbs and glass tubes implode when they break, then throw broken glass outwards
- 🪜 **Falls from height**: falling from poles while building or repairing lines is as common as electric shock, and often follows it (thrown off by the shock)

```
This chapter's three iron rules:
1. Use what exists first: salvaged wire, switches, fuses, residual-current devices and LED lamps
   are far safer and better than anything you make. This chapter's "home-made" is for when the ready-made has run out
2. Switch off, test for dead, earth, hang a sign: only then start work. No "quick job live"
3. Before touching anything above 36 V, read section 10 of this chapter in full
```

**This chapter is only for a civilisation-collapse scenario without a power utility or qualified electricians.** In a modern society, changing wiring or connecting a generator must be done by a qualified electrician; see [Household electrical safety – First, what you must not do yourself](../07-everyday-living-skills/08-household-electrical-safety.md#first-be-clear-what-not-to-do-yourself). **If someone is electrocuted, cut the power before rescuing, then call 120.** For electric shock first aid see [Acute symptoms – Electric shock injuries](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries); for CPR see [Basic first aid – Cardiopulmonary resuscitation (CPR)](../01-first-aid-and-family-health/00-basic-first-aid.md#cardiopulmonary-resuscitation-cpr); this chapter does not repeat them.

This chapter follows [Batteries and electromagnetism](09-batteries-and-electromagnetism.md) and [Generators and motors](10-generators-and-motors.md): those two chapters cover making power sources, instruments and machines; this one covers putting them together into a system that runs safely for a long time. For an introduction to the principles see [Electrical engineering and electronics – Transmission and distribution](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md#6-transmission-and-distribution); for Ohm's law and wire resistance see [Physics – Electricity and magnetism](../08-basic-science/02-physics.md#7-electricity-and-magnetism).

---

## 1. From one generator to a small network

### 1.1 What a power system is made of

```
generation ──► control and protection ──► distribution ──► use
                                                            │
                                                            └──► earthing (throughout)

Generation: water wheel or steam engine + generator (chapter 10); often with a storage battery (chapter 09)
Control and protection: voltmeter, ammeter, main switch and circuit fuses on the switchboard
Distribution: the wires, poles, insulators and joints from the station to every house and workshop
Use: lamps, motors, electric heating, electrolysis, the telegraph
Earthing: connecting one conductor of the system, and every metal case, reliably to earth

If any link is done badly, the result is not "not enough electricity" but "fire" or "death"
```

![Components of a small network](../../images/small-grid-overview.svg)

*Figure: Small network: water wheel and generator, switchboard, overhead line, users, with earthing throughout*

### 1.2 The road history took

```
Years are approximate

c. 1808  Davy lights a carbon arc with a large battery: only a demonstration (batteries too costly)
1870s    Gramme's and Siemens' self-excited generators make arc lamps practical: lighthouses, squares, factory workshops
1879     Swan and Edison each make workable carbon-filament incandescent lamps (Edison used carbonised bamboo filament,
         with a life of over about 1000 hours)
1882     Edison builds a DC station in New York, 110 V, supply radius about 1 km;
         the earliest public stations are also built in Britain the same year
1880s    three-wire DC (±110 V) extends the supply radius somewhat;
         electroplating and electrolytic refining of copper become industrial (wire needs high-purity copper)
c. 1886  AC with transformers, able to step up for long-distance transmission; Hall and Héroult invent electrolytic aluminium in the same year
1890s    AC wins; motors begin to replace lineshafts in factories
```

```
Three lessons from history for rebuilders:
1. Arc lamps came first, incandescent lamps later: arc lamps need no vacuum or special glass,
   and work as soon as the generator turns → we should order things the same way
2. DC stations are simple but cannot send far (within about 1 km). DC is enough for a village
3. The hard part of the incandescent lamp is not the filament but the vacuum and the glass seal:
   this step is harder than making a generator; be prepared for it to take several years
```

### 1.3 DC or AC, and what voltage

This is the most important decision before building a network, and very hard to change once made.

| Scheme | Suits | Advantages | Drawbacks |
|------|------|------|------|
| Low-voltage DC 12-36 V | One or a few households; battery lighting; telegraph | Shocks basically not fatal; connects straight to storage batteries | High current, wire must be very thick, reaches only a few tens of m |
| DC 110 V or 220 V | A village, radius several hundred m to about 1 km | Generators (commutator) and storage batteries used directly; paralleling generators simple; electrolysis, electroplating and arc lamps used directly | Voltage cannot be changed, cannot send far; the arc does not go out by itself when a switch opens |
| Three-wire DC ±110 V | As above, slightly larger radius | Same copper sends further | Three wires; if the neutral breaks, the voltages on the two sides become badly unbalanced |
| AC 220 V (single-phase, or three-phase 380 V) | With transformers and alternators | Salvaged appliances, motors and residual-current devices can be used | Generators need steady speed (frequency); paralleling is complicated |
| AC stepped up to 1-3 kV for sending, then down | Between several communities, several km | Sends far, low losses | Needs transformers and high-voltage insulators; high voltage is extremely dangerous |

```
Recommended order:
Step 1  12-36 V DC + storage battery: first light a few households and supply the telegraph.
        This is the stage for practice and training people; mistakes basically do not kill
Step 2  110 V or 220 V DC small network: the home-made commutator generator (chapter 10)
        used directly; arc lamps, carbon-filament lamps, motors and electroplating all work
Step 3  When you have salvaged alternators, transformers and residual-current devices, change to 220 V AC
        so that salvaged modern appliances can be used
Step 4  Only when power must be sent several km away, consider stepping up for transmission

If the ruins hold plenty of 220 V AC appliances, motors and residual-current devices,
you can start straight at step 3, but a system below 36 V is still recommended for training the first electricians
```

```
Why is 36 V the "safe voltage" line?
  When dry, the human body's resistance from hand to foot is above about 1000-2000 Ω
  36 V ÷ 1500 Ω ≈ 24 mA, usually still around the range where you can let go yourself
  But with wet hands, sweat, or standing in water, body resistance can fall to a few hundred Ω,
  and then even 36 V can be dangerous → in damp places (mines, bathrooms, waterside) use 12 V or 24 V
```

### 1.4 Scale, people and time

| Scale | Generator | Load it can carry (approx.) | People | Prerequisites |
|------|--------|---------------|------|------|
| One household's lighting system | Salvaged car alternator or home-made generator of a few hundred W + 12 V storage battery | A few lamps, telegraph, radio | 1-2 part-time | Chapters 09, 10 |
| Workshop station | 2-5 kW DC generator, water-wheel driven | A few arc lamps; motors for a few machine tools; electroplating tank | 2-4 | Chapter 01's water wheel |
| Village station | 10-50 kW, water wheel or steam engine | Several hundred lamps, or a dozen or so motors | Operation in 3 shifts, 1-2 per shift; with line building and maintenance about 10-30 in all | Steady power; enough copper |
| Multi-community network | Several hundred kW, AC, stepped up for transmission | Several villages | Over a hundred | Transformers, high-voltage insulators, rail or water transport |

```
Orders of time (counting from the first working generator):
- 12-36 V lighting system: a few months
- workshop station + arc lamps: 1-2 years
- village DC network: 3-5 years (most of the time spent drawing copper wire, making insulators, setting poles and training electricians)
- carbon-filament lamps in steady production: 5-10 years (vacuum and glass sealing are the bottleneck)

The bottlenecks, in order: copper → insulation → people → vacuum
```

---

## 2. Load estimate and station capacity

### 2.1 Draw up a load table first

Before building a station, list everything that will use electricity, item by item. **The size of the station is set by the load, not by "how big a generator we can build".**

```
How to write a load table: appliance × number × power each = installed power; then estimate the share used at the same time

Example: a village of about 500 people, 10 kW station (the same as the example in chapter 00)

| Appliance                       | Number | Power each | Total   | When used  |
|---------------------------------|--------|-----------|---------|------------|
| Carbon-filament lamps (homes)    | 80     | 50 W      | 4 kW    | Evening    |
| Carbon-filament lamps (school, clinic) | 10 | 50 W    | 0.5 kW  | Evening    |
| Arc lamps (square, workshop)     | 2      | 500 W     | 1 kW    | Evening    |
| Machine-shop motors              | 4      | 1 kW      | 4 kW    | Daytime    |
| Electroplating and refining tanks | 1 set | 1 kW      | 1 kW    | Daytime    |
| Telegraph                        | 2      | 20 W      | 0.04 kW | Any time   |

Installed total about 10.5 kW, but day and evening loads do not overlap:
  evening: 4 + 0.5 + 1 + 0.04 ≈ 5.5 kW
  daytime: 4 + 1 + 0.04 ≈ 5 kW (the 4 motors will not all be at full load together; in practice about 3-4 kW)
→ a 10 kW station has nearly double the margin, which can be used for:
  - making up line losses (about 5-10%)
  - motor starting surges (starting current is several times rated)
  - adding users in future
```

```
Experience:
✓ Rate the generator at about 1.3-1.5 times the maximum simultaneous load
✓ Work by day, light by night: staggering the loads makes one station do the work of two
✓ Before connecting each new user, add it to the load table and see whether the total will exceed the capacity
✗ Do not let the generator run overloaded for long: the windings overheat, the insulation (cotton, varnish) chars, and it finally shorts and burns out
```

### 2.2 Storage batteries: levelling the peaks

The water wheel turns day and night, but use is concentrated in a few evening hours. A storage battery stores the surplus of the day and gives it out in the evening.

```
Example: evening lighting 4 kW for 5 hours = 20 kWh
  if all of it came from storage batteries, discharging lead-acid cells to only half capacity,
  about 40 kWh of storage would be needed; at 110 V ≈ 360 Ah
  → 110 V needs 55 cells in series (about 2 V each), 360 Ah per cell
  → the whole battery about 1-4 t (home-made plates are much heavier than modern batteries), several tens of kg per cell

Conclusion: for a village station, relying wholly on storage batteries costs too much (too much lead).
The realistic way:
- in the evening, supply mainly from the generator directly; the battery only covers part of the peak
- in the night hours when nobody uses power, the generator keeps charging the battery
- small batteries (a few kWh) are kept only for the telegraph, the clinic and emergency lighting: they must not stop even when the generator does
```

For making lead-acid storage batteries see [Batteries and electromagnetism](09-batteries-and-electromagnetism.md); for charging, discharging and safety see [Lighting and energy – Storage battery safety](../07-everyday-living-skills/06-lighting-and-energy.md#battery-safety).

### 2.3 Keeping the voltage steady

With heavy use the generator's speed and voltage fall; with light use they rise. Unsteady voltage is very hard on carbon-filament lamps:

```
Carbon-filament lamps are very sensitive to voltage (empirical, approx.):
  voltage 5% high → about 20% brighter, life cut to about half
  voltage 5% low → about 15-20% dimmer; life much longer but the light yellow and dim

→ keep the voltage within ±5% of rated for lamps to last
```

```
Three ways to steady the voltage (they can be used together):
1. At the prime mover: a centrifugal governor on the water wheel or steam engine opens or closes the water or steam automatically as the load changes
   (see chapter 05)
2. At the generator: an adjustable resistance (field rheostat) in the field circuit of a self-excited generator;
   when the voltage is low, turn the resistance down: the field strengthens and the voltage rises again (see chapter 10)
3. In operation: a voltmeter on the switchboard; the attendant looks at it and adjusts at regular intervals.
   Historical stations were regulated by hand in just this way
```

For governors see [Steam engine principles and construction](05-steam-engine-principles-and-construction.md) and [Water wheels, windmills and early mechanisation](01-water-wheels-windmills-and-early-mechanisation.md); for field rheostats see [Generators and motors](10-generators-and-motors.md).

---

## 3. Calculating wire section and voltage drop

### 3.1 Principle

```
Wire resistance: R = ρ × L ÷ S
  ρ (resistivity): copper about 1.7 × 10⁻⁸ Ω·m, aluminium about 2.8 × 10⁻⁸ Ω·m,
              iron about 1.0 × 10⁻⁷ Ω·m (iron is about 6 times copper)
  L: wire length (m): for DC and single-phase AC count the total length of both wires, "there and back"!
  S: cross-section (m²), 1 mm² = 1 × 10⁻⁶ m²

When home-made copper wire is not pure enough, its resistivity may be 10-30% above these figures; use measured values

Voltage drop in the wire: ΔU = I × R
Power lost in the wire: P(loss) = I² × R (turned into heat)
```

The wire section must meet two conditions at once; take the thicker of the two:

```
Condition 1: the voltage drop must not be too large (usually decides long lines)
  lighting circuits: from the station to the furthest lamp, drop no more than about 5% of rated voltage
  motor circuits: no more than about 5-8%; no more than about 15% when starting
Condition 2: heating must not be too high (usually decides short lines with large currents)
  too hot a wire chars and ages the insulation, finally shorting and starting a fire → see the current-carrying table in 3.3
```

### 3.2 Example: supplying a group of houses 300 m away

```
Conditions: DC 220 V; load 8 kW; line 300 m one way; copper wire; allowed drop 5%

1. Current: I = P ÷ U = 8000 ÷ 220 ≈ 36 A
2. Allowed drop: 220 × 5% = 11 V
3. Allowed line resistance: R = 11 ÷ 36 ≈ 0.31 Ω
4. Total wire length there and back: L = 2 × 300 = 600 m
5. Section: S = ρ × L ÷ R = 1.7 × 10⁻⁸ × 600 ÷ 0.31 ≈ 3.3 × 10⁻⁵ m² = 33 mm²
   → choose 35 mm² copper wire (about 6.7 mm in diameter)
6. Copper used: 600 m × 35 × 10⁻⁶ m² × 8900 kg/m³ ≈ 190 kg of copper
7. Line loss: 36² × 0.31 ≈ 400 W (about 5%)

If the voltage is raised to 440 V (e.g. ±220 V three-wire, or AC stepped up):
  current halves → for the same 5% drop the section need be only about 1/4 → about 9 mm², about 50 kg of copper

If only 110 V is used:
  current doubles → about 4 times the section → about 130 mm², about 700 kg of copper: simply unaffordable
```

```
Remember from this example:
✓ Double the voltage and, for the same percentage drop, the copper falls to 1/4
✓ For the same power, double the distance: twice the section and twice the length → 4 times the copper
✓ Copper is the biggest cost of a small network. Build the station near the centre of the load,
  not "use electricity wherever the water wheel happens to be"; if the wheel is far from the village, rather raise the voltage and send it
```

![Voltage against copper used](../../images/voltage-vs-copper.svg)

*Figure: Sending the same 8 kW 300 m: about 700 kg of copper at 110 V, about 190 kg at 220 V, about 50 kg at 440 V*

### 3.3 Current-carrying capacity: how much current a wire can carry continuously

The table gives the **approximate** continuous current allowed for copper wire run in open air. Home-made insulation (cotton with varnish or wax) withstands heat poorly: use the "home-made insulation" column; where several wires are bundled together or run in a conduit, take another 20-30% off.

| Copper section (mm²) | Diameter (approx., mm) | Bare overhead (approx., A) | Rubber or plastic insulation (approx., A) | Home-made cotton, varnish and wax insulation (approx., A) | Typical use |
|---|---|---|---|---|---|
| 1 | 1.1 | 15 | 12 | 8 | Indoor lamp wiring |
| 1.5 | 1.4 | 20 | 16 | 10 | Lamp wiring |
| 2.5 | 1.8 | 30 | 25 | 16 | Sockets, small motors |
| 4 | 2.3 | 40 | 32 | 22 | Service to one household |
| 6 | 2.8 | 50 | 42 | 28 | |
| 10 | 3.6 | 75 | 60 | 40 | Branch to a row of houses |
| 16 | 4.5 | 100 | 80 | 55 | |
| 25 | 5.6 | 130 | 105 | 70 | Main line |
| 35 | 6.7 | 160 | 130 | 85 | Main line |

```
✓ The larger the section, the less current per mm² (thick wire sheds heat relatively worse)
✓ A wire too hot to touch (above about 60°C) is already overloaded: use thicker wire or reduce the load
✓ Aluminium carries about 0.75-0.8 times the current of copper of the same section; iron wire suits only very small currents (telegraph)
✗ Never bury home-made insulated wire in walls, bundle it, or run it in a thatched roof
```

### 3.4 When there is not enough copper

```
1. Salvage first: cables, transformers, motor windings and copper water pipes in the ruins
   are tens of times easier than smelting copper and drawing wire yourself. Keep enamelled wire for generators and motors; do not use it for lines
2. Aluminium: salvaged aluminium cable and wire can be used overhead. Note:
   - aluminium and copper twisted directly together corrode and heat up; joints need a transition of soldering or copper-aluminium connectors
   - aluminium wire is softer: use shorter spans
3. Iron wire: about 6 times the resistance of copper; suits only the telegraph (currents of only a few tens of mA) and very short low-voltage lines.
   Galvanise or paint it against rust (for galvanising see section 6)
4. Raise the voltage: see the example in 3.2; this is the way that saves most copper, at the price of more danger
5. Reduce the load: use motors first for the heaviest work, and salvaged LED lamps for lighting wherever possible
```

For drawing copper wire see [Sheet and wire – Wire](../05-metallurgy/11-sheet-and-wire.md#4-wire); for wire insulation see [Batteries and electromagnetism](09-batteries-and-electromagnetism.md).

### 3.5 Overhead lines

```
Materials:
- Poles: straight hardwood poles about 6-8 m long, about 12-15 cm across at the top;
  about 1/6 of the length in the ground; the buried part charred or tarred against rot
- Cross-arms: hardwood or angle iron, carrying the insulators
- Insulators: glazed porcelain is best (for firing see the link below);
  glass bottle necks and waxed dry hardwood blocks only temporarily, for low voltage
- Stays: angle and terminal poles need stays, with an insulator in the stay (so that it cannot become live)

Dimensions (low-voltage lines, approx.):
- Span (between two poles): 30-50 m
- Height of the wires above ground: generally not less than about 5 m, across roads not less than about 6 m
- Between two wires: not less than about 30 cm (so they cannot touch and short in high wind)
- From houses and trees: not less than about 1 m
- Sag: in summer about 1/50-1/30 of the span; it tightens in winter, so do not pull it too tight or it will break in winter
```

```
Building the line:
1. Survey the route first: as straight as possible, avoiding trees and houses; mark every pole position on a plan
2. Dig holes and set the poles: holes about 1.2-1.5 m deep, backfilled and rammed in layers
3. Fit the cross-arms and insulators
4. Run out the wire: from the drum, not dragged along the ground (scratches, kinks);
   hang it in pulleys on the cross-arms
5. Tension: fix one end and pull the other to the specified sag with a come-along (or windlass)
6. Binding: tie the wire to the insulators with soft binding wire of the same material
7. Joints: see 3.6
8. Before energising: check every wire for continuity, and for leakage between wires and between wire and earth, with a cell and galvanometer
   (insulation resistance should be several MΩ or more; if home-made instruments cannot measure it accurately, at least no current should be detectable at full voltage)
```

![Low-voltage overhead line](../../images/low-voltage-overhead-line.svg)

*Figure: Low-voltage overhead line: span 30-50 m, not less than about 5 m above ground, terminal pole stayed with an insulator in the stay*

```
⚠️ Line-building safety:
- When building new lines or repairing lines, confirm that the line is disconnected from the generator,
  and earth it temporarily at both ends (see section 10)
- Before climbing, check the foot of the pole for rot; use a safety belt
- No line work in thunderstorms or high wind
- New lines must not cross existing telegraph or other lines; where they must cross, the power line goes above,
  at least about 1.5 m apart
```

For firing and glazing porcelain insulators see [Pottery, glass and papermaking](../07-everyday-living-skills/11-pottery-glass-and-papermaking.md).

### 3.6 Joints

**Joints are where lines most often fail**: poor contact heats up, heat speeds oxidation, it gets hotter and hotter, and finally burns through or starts a fire.

```
Steps (copper wire):
1. Strip the insulation, scrape off the oxide and expose bright copper
2. Twist joint: cross the two wires and wind each tightly round the other at least 5-6 turns
   (for thick wire use a binding joint: lay the two wires together and bind them tightly with fine copper wire over a length of at least about 10 times the wire diameter)
3. Solder: once twisted, tin and solder it firmly (see the link below)
4. Insulate: bare overhead wire is left bare; wrap indoor wire with two or three layers of varnished cloth tape or rubber tape

Test: after half an hour at full load, feel the temperature with the back of the hand held near (not touching);
      the joint should not be noticeably hotter than the wire. Remake hot joints
```

For soldering see [Welding and joining – Joining wires](../05-metallurgy/06-welding-and-joining.md#43-joining-wires).

---

## 4. Protection: fuses, switches and earthing

### 4.1 Fuses: the cheapest life-saver

**Principle**: a fuse is a part of the circuit deliberately made the thinnest and easiest to melt. When the current exceeds a certain value it melts first and breaks the circuit, protecting the wire beyond it from glowing red and catching fire.

```
Empirical formula for fusing current (Preece's formula, approx.):
  I(fuse) ≈ a × d^1.5
  d: fuse-wire diameter (mm); a: a constant depending on the material
    copper about 80; tin about 13; lead-tin alloy (fuse wire) about 10; lead about 3

  the rated current of the fuse wire (carried continuously without melting) is about half the fusing current

Example: a circuit wired in 2.5 mm² copper with home-made insulation, current-carrying capacity about 16 A (see 3.3)
  → fuse rated current not above 16 A → fusing current about 30 A
  lead-tin wire: d = (30 ÷ 10)^(2/3) ≈ 2.1 mm
  fine copper wire: d = (30 ÷ 80)^(2/3) ≈ 0.52 mm
```

| Fuse wire | Diameter (approx., mm) | Fusing current (approx., A) | Rated current (approx., A) |
|------|------------|---------------|---------------|
| Lead-tin wire | 0.5 | 3.5 | 2 |
| Lead-tin wire | 1.0 | 10 | 5 |
| Lead-tin wire | 1.5 | 18 | 9 |
| Lead-tin wire | 2.0 | 28 | 14 |
| Fine copper wire | 0.2 | 7 | 3.5 |
| Fine copper wire | 0.3 | 13 | 6 |
| Fine copper wire | 0.5 | 28 | 14 |

```
Home-made fuse wire and fuses:
1. Material: lead-tin alloy (about 3 parts lead to 1 part tin) cast into thin rods and drawn into wire; or very fine copper wire
   lead-tin wire has a low melting point (about 200°C) and is unlikely to set fire to its surroundings when it blows: the best for fuses
2. Test every batch: with an ammeter (chapter 09) and an adjustable load (a row of resistance wires),
   raise the current slowly, record the current at which it blows, average several pieces, and write it on the reel label
3. Fuse holder: a porcelain block or slate base with copper terminals at both ends, the fuse wire clamped under screws;
   a porcelain cover or sheet-iron shield over it, so that metal spatter when it blows cannot hurt anyone or set things alight
4. Where: on every outgoing circuit at the station, where every branch enters a house, ahead of every motor

Test: once fitted, rated current for 1 hour should not blow it; twice rated current should blow it within a few tens of seconds
```

```
✗ Absolutely forbidden:
- after a fuse blows, replacing it with thick copper wire, iron wire or a nail ("it keeps blowing, so make it thicker")
  → this is the number-one cause of fires in self-built networks. A blown fuse means a short circuit or overload: find the cause first
- fuses on the neutral (the earthed conductor) and not on the live: when it blows, the appliance is still live
- changing a fuse without switching off
```

### 4.2 Switches and the switchboard

```
Switches: the knife switch is the easiest to make: a copper blade entering between two copper clips, on a porcelain or slate base,
      with a handle of dry wood or hard rubber well away from the metal parts

⚠️ DC arcs do not go out by themselves:
  AC passes through zero 100 times a second, so arcs go out easily; DC has no zero,
  so when a DC knife switch is opened under load the arc stretches and keeps burning, melting the blade and burning people
  → rule: switch off the appliances (or branches) first, and the main switch last
  → DC switches must open "quickly" (fit a spring so the blade snaps open),
    with enough distance between blade and clips (at least about 5 cm at 220 V),
    an arc shield or cover over the switch, and the operator standing to one side

Switchboards (one at the station and one in each workshop):
- material: slate, marble or thick porcelain slab (never wood: wood leaks when damp and catches fire from arcs)
- on the board: main switch, main fuse, voltmeter, ammeter, switch and fuse for each circuit
- dry boards or a rubber mat on the floor in front of the board; a passage behind it wide enough to walk through for maintenance
- write clearly under every switch which line it controls
```

![Small station switchboard layout](../../images/switchboard-layout.svg)

*Figure: Switchboard: incoming supply through the ammeter, main switch and main fuse to the busbars, then out to each circuit*

### 4.3 Earthing: let leakage go to earth, not through people

**Principle**: when an appliance's insulation fails, its case becomes live. When someone touches it, current flows through the body to earth. If the case is already connected to earth (or back to the source) by a thick conductor, most of the leakage current takes that path, and the current is large enough to blow the fuse at once, so the case is no longer live.

```
Two kinds of earthing; both are needed:

1. System earthing (working earth): at the station, earth one output conductor of the generator (the neutral)
   purpose: fixes the system's voltage to earth; the neutral is basically not live, the other conductor is the live one, and you can tell which at a glance

2. Protective earthing: the metal cases of all motors, switchboards, metal light fittings and electroplating tanks
   connected together by a separate protective conductor
```

```
Example: why must the protective conductor run back to the station's neutral, not just to a local earth rod?

DC 220 V; a motor's case touches the live conductor; circuit fuse rated 20 A (blows at about 40 A)

Case A: the case is connected only to an earth rod beside the workshop (about 4 Ω), with the station earth also about 4 Ω
  fault current ≈ 220 ÷ (4 + 4) ≈ 27 A → does not reach 40 A, the fuse does not blow!
  voltage of the case to earth ≈ 27 × 4 ≈ 110 V → a deadly voltage sustained for a long time

Case B: the case connected by a protective conductor back to the station's neutral (line resistance about 0.5 Ω)
  fault current ≈ 220 ÷ 0.5 ≈ 440 A → the fuse blows instantly and the case is no longer live

Conclusion: run the protective conductor with the live conductor, all the way back to the earthed neutral at the station;
      local earth rods are a second safeguard (if the protective conductor breaks) and cannot replace it
```

```
Making an earth electrode:
1. Material: galvanised steel pipe (about 40-50 mm in diameter) or angle steel about 2-2.5 m long;
   or bury a copper plate or thick iron plate of about 0.5 m²
2. Position: ground that is damp and never dries out (but not near wells or water sources); about 1-3 m from buildings
3. Drive it in with its top about 0.5-0.8 m below the surface; if one is not enough, drive 2-3, about 3-5 m apart,
   connected with flat iron or thick copper wire
4. Leads of thick copper wire (not less than about 16 mm²) or flat iron, with soldered or welded joints, never just twisted
5. Do not scatter salt round the electrode to lower the resistance: it works for a while, but soon corrodes the steel pipe away

Requirement: earth resistance about 4 Ω or less at the station, about 10 Ω or less at users;
      measure once a year in the driest season
```

```
A simple way to measure earth resistance (three-electrode method):
1. Drive an auxiliary earth rod C about 20 m beyond the electrode under test A,
   and a probe P between A and C, about 12 m from A (about 60% of the way)
2. Pass current between A and C from a battery (or low-voltage AC) and measure the current I with an ammeter
3. Measure the voltage U between A and P with a voltmeter
4. Earth resistance ≈ U ÷ I
5. Move P about 2 m either way and measure twice more; trust it only if the three results are close
With DC the electrodes polarise and the reading is high; after one measurement reverse the direction, measure again and average
```

![Fault current with protective conductor or earth rods](../../images/protective-earth-paths.svg)

*Figure: Case touching live: with only two earth rods about 27 A, the fuse does not blow; with a protective conductor back to the neutral about 440 A, it blows at once*

### 4.4 Residual-current devices

A residual-current device (see [Household electrical safety – Residual-current devices and circuit breakers](../07-everyday-living-skills/08-household-electrical-safety.md#rcds-and-circuit-breakers)) trips at a leakage of about 30 mA, far more sensitive than a fuse, and is the most effective device against electric shock. **But it is very hard to make yourself, and common household residual-current devices work only on AC.**

```
✓ On an AC network, salvaged residual-current devices are among the most precious electrical stores;
  fit them first on circuits in damp places (bathrooms, kitchens, waterside, electroplating room), and press the test button once a month
✓ On a DC network there is no usable residual-current device → rely only on: low voltage, good insulation, protective conductors,
  fuses, insulating floors and strict operating rules
```

### 4.5 Lightning protection

```
Overhead lines are long, and in thunderstorms easily pick up very high voltages that destroy generator windings and users' appliances
✓ Fit lightning arresters at the station and where each line enters a building: the simplest is a "spark gap":
  two copper electrodes with points facing each other, one to the line and one to earth, about 2-3 mm apart (low-voltage lines)
  normally it does not conduct; under a lightning overvoltage it breaks down and discharges, leading the lightning current to earth
✓ Telegraph and telephone lines likewise need a spark gap and earth where they enter the building
✓ Stop building and repairing lines in thunderstorms; telegraphists must not keep a hand on the key in a thunderstorm
✓ Fit a lightning rod to the station building, with its own earth electrode, at least about 5 m from the station's working earth
```

---

## 5. Electric light

### 5.1 Choosing between three kinds of lamp

| Lamp | Principle | Efficacy (approx.) | Difficulty to make | Suits |
|----|------|---------|---------|------|
| Salvaged LED lamps | Semiconductor emission | About 100 lm/W | Cannot be made | Everything; use them first if you have them |
| Arc lamp | An arc between two carbon rods | About 10-15 lm/W | ⭐⭐ | Squares, workshops, docks, lighthouses: where much light is needed and people are far away |
| Carbon-filament incandescent lamp | A carbon filament heated white-hot by current in vacuum | About 3 lm/W | ⭐⭐⭐⭐ | Homes, classrooms, clinics: where lamps are switched individually |
| Oil lamps, candles (for comparison) | Burning | About 0.1-0.3 lm/W | ⭐ | See [Lighting and energy](../07-everyday-living-skills/06-lighting-and-energy.md) |

```
A 50 W carbon-filament lamp gives about 150 lm, about a dozen or so candles;
the same 50 W to LED lamps gives about 5000 lm
→ once more: use salvaged LED lamps and low-voltage DC (12-36 V) supplies for as long as they last
```

### 5.2 The arc lamp: make this first

**Principle**: two carbon rods carrying current are touched together and then drawn a few millimetres apart, forming an arc between them. The tips of the rods are heated above about 3000°C and give intense white light. The rods burn away slowly and the gap widens, so the two rods must be continually fed together.

```
Data (open DC arc lamp, approx.):
- arc voltage: about 45-55 V
- current: about 5-10 A → power about 250-500 W
- carbon consumption: about 2-3 cm per hour (the positive burns about twice as fast as the negative)
- on DC a crater forms in the positive carbon and most of the light comes from it → put the positive on top so the light shines down

On a 220 V DC line: 3-4 lamps in series, plus a ballast resistance in series to take up the surplus voltage
  example: 4 lamps × 50 V = 200 V, leaving 20 V across the ballast resistance;
        current 8 A → resistance about 20 ÷ 8 = 2.5 Ω, able to dissipate 160 W
  ⚠️ An arc lamp must have a series resistance: the arc's resistance falls as the current rises,
    and without a resistance the current keeps rising to a short circuit
```

```
Making carbon rods:
1. Raw material: coke powder or lampblack (soot), finely ground and sieved
2. Binder: coal tar or pitch (see Coal and coke), about 20-30%
3. Heat and mix well, and press in an iron mould with a screw press into rods about 10-15 mm in diameter and about 20-30 cm long
4. Pack them in an iron or fireclay box surrounded with coke powder to exclude air,
   heat slowly to above about 1000°C, hold for several hours, then cool slowly (fast cooling cracks them)
5. Test: a clear ring when struck, no powdering; a trial burn of two rods with current: steady arc, no cracking, no thick smoke
Salvaged substitutes: carbon rods from the middle of old dry cells (short; only enough for experiments), carbon blocks from electric furnace and motor brushes
```

For the source of coal tar and pitch see [Coal and coke](03-coal-and-coke.md).

```
Regulator (keeping the gap automatically), principle:
- the upper carbon falls under its own weight; the lower carbon is fixed
- the upper carbon's holder hangs from an electromagnet whose coil is in series with the arc
- when current flows, the electromagnet lifts the upper carbon and strikes the arc
- as the carbons burn shorter and the gap widens → current falls → the electromagnet pulls less → the upper carbon drops a little
- so the gap is kept roughly constant automatically
At first it can be regulated by hand: feed it slowly with an insulated screw, with someone keeping watch beside it
```

![Construction of the arc lamp](../../images/arc-lamp.svg)

*Figure: DC arc lamp: a series electromagnet regulates the carbon gap automatically; on a 220 V line, 4 in series with a ballast resistance*

```
⚠️ Dangers of arc lamps:
- Ultraviolet: looking straight at the arc burns the eyes (as with arc welding: hours later the eyes are very painful and streaming)
  → put an opal or frosted glass globe over the lamp; wear welding goggles when adjusting it
- sparks and bits of carbon fall → a catch pan under the lamp; never mount the lamp above anything flammable
- indoors it produces carbon monoxide and nitrogen oxides → use only in large, well-ventilated spaces
- the lamps are in series: if one goes out, the whole string goes out; before changing carbons, disconnect that string
```

The arc is the same thing as the welding arc; for arc welding see [Welding and joining – Arc welding](../05-metallurgy/06-welding-and-joining.md#6-arc-welding).

### 5.3 The carbon-filament incandescent lamp: principle and difficulties

**Principle**: current through a fine carbon filament heats it to about 1800°C, giving white light. At that temperature carbon burns away in air in seconds, so the bulb must be evacuated.

```
A carbon-filament lamp needs four things, in increasing order of difficulty:
1. Filament: plant fibre (bamboo strip, cotton thread) carbonised with air excluded → not hard
2. Glass bulb: blow a small pear-shaped bulb with a thin glass exhaust tube → needs a glassblower
3. Lead-in wires through the glass: wire passing out through the glass must not leak as it heats and cools → hard
4. Vacuum: pump the air in the bulb down below about a hundred-thousandth of an atmosphere → hardest

Historically Swan had carbon filaments by 1860, but waited nearly twenty years,
until vacuum pumps improved, before he made usable lamps
```

```
Data (carbon-filament lamp, approx.):
- filament temperature about 1800°C, efficacy about 3 lm/W
- one lamp 50 W; at 110 V the current is about 0.45 A and the hot resistance about 240 Ω
- carbon's resistance falls as its temperature rises (the opposite of metals): cold resistance about twice the hot
- life: hundreds to over a thousand hours with a good vacuum and steady voltage; hours to tens of hours with a poor vacuum
- with long use the filament evaporates, forming a black film on the inside of the glass, and the lamp grows dimmer
```

### 5.4 Steps in making a carbon-filament lamp

```
1. Carbonising bamboo filaments
1. Material: bamboo with long, fine, even fibres (Edison tried thousands of materials and finally used Japanese bamboo);
   take the dense part just under the outer skin and split it into thin slips
2. Scrape with a knife and pull through a draw plate (a wooden or steel plate with holes) into fine strands about 0.1-0.3 mm in section
   and about 10-15 cm long; the thickness must be even, as the filament burns through first wherever it is thin
3. Thicken both ends (leave "feet" about 5 mm wide) for connecting to the lead-in wires
4. Bend into a U or horseshoe and clamp in a graphite or iron former to set the shape
5. Pack former and all into an iron or pottery box, surrounded with coke or graphite powder; close it tightly and seal with clay
6. Heat slowly to above about 1000°C, hold for about 1-2 hours, and cool slowly in the furnace (about a whole day)
7. Inspect with a magnifying glass: no cracks, even thickness at the bends; usually only part of a batch is usable

2. Lead-in wires and sealing
- the short length of lead-in wire passing through the glass must expand with heat much as the glass does, or it cracks or leaks when it cools
- historically platinum wire was used: its expansion is very close to that of lead glass and soda-lime glass, and it can be sealed straight into the glass
- where platinum comes from: salvaged old lamps, valves, laboratory ware, jewellery;
  the easiest way is to take the glass stem (with its sealed lead-ins) out of an old incandescent bulb and reuse it whole
- very fine copper wire (below about 0.2 mm in diameter) can just about be sealed into soft glass, but a high proportion leak
- between filament feet and lead-in wires: bind tightly with fine copper wire, then coat with carbon paste (lampblack mixed with syrup or tar);
  after assembly, heat it so that the joint turns to carbon

3. Assembling the bulb and evacuating (see 5.5)

4. Ageing and testing
1. After sealing, first light it at half voltage for a few minutes, then raise slowly to rated voltage
2. Test: the filament glows evenly, with no one point especially bright (an especially bright point is a thin spot about to burn through)
3. Take a few at random and run them continuously at rated voltage until they fail; record the life → estimate the quality of the batch
```

### 5.5 Evacuating

```
Vacuum needed (approx.): 0.1-1 Pa (atmospheric pressure is about 100000 Pa: i.e. about a hundred-thousandth to a millionth)

Method 1 (recommended): a salvaged vacuum pump
  - rotary-vane vacuum pumps from laboratories or air-conditioning service are best, reaching about 1-10 Pa or better
  - a refrigerator or air-conditioner compressor connected backwards (its suction to the bulb) reaches a few hundred to a few thousand Pa,
    only enough for the first, rough pumping

Method 2: a home-made piston air pump
  - a copper or cast-iron cylinder, a leather or oil-soaked piston, leather-flap non-return valves
  - a well-made one reaches about a few hundred Pa, much like method 1's compressor: rough pumping only
  - two in series (the outlet of one to the inlet of the other) do somewhat better

The historical way: the Sprengel mercury pump, where strings of falling mercury drops carry the air away,
  reaching about 0.1 Pa. But mercury vapour is highly toxic and spilt mercury is extremely hard to clean up;
  see Other metals – Mercury: only know its dangers
  → this book does not recommend making a mercury pump. Without a good vacuum pump, do not make incandescent lamps in quantity yet

Pumping:
1. Connect the bulb's exhaust tube to the vacuum pump, sealing the joint with vacuum grease (beeswax mixed with grease)
2. Rough-pump for a while
3. While pumping, pass current through the filament, raising it slowly from dull red to a little brighter than normal:
   gas absorbed in the filament and glass is driven out, and the vacuum first gets worse, then better
4. At the same time warm the glass bulb with a flame (below about 300°C; do not soften it)
5. When the vacuum no longer changes, soften the exhaust tube at its narrowest point with a blowlamp and pull it off to seal it
⚠️ An evacuated glass bulb bears an atmospheric pressure of about 10 N/cm²;
   glass with scratches or bubbles may suddenly implode and shatter → wear goggles while working,
   and do not stand facing the bulb
```

For the dangers of mercury see [Other metals – Mercury: only know its dangers](../05-metallurgy/10-other-metals.md#7-mercury-you-only-need-to-know-its-dangers).

![Construction of the carbon-filament lamp](../../images/carbon-filament-lamp.svg)

*Figure: Carbon-filament lamp: carbonised bamboo filament, carbon-paste joints, sealed lead-ins, glass stem, sealed-off exhaust tube*

### 5.6 Common lamp faults

| Symptom | Possible causes | Remedy |
|------|-----------|------|
| New lamp burns out as soon as it is lit | Leak (poor seal); thin spot in the filament | Check the seal; improve the drawing |
| Blue-white glow inside the bulb | Vacuum insufficient; residual gas conducting | Re-pump or scrap |
| Glass soon blackens | Voltage high; vacuum insufficient | Check station voltage; improve pumping |
| Brightness flickers | Generator speed unsteady; loose joint | Governor; remake the joint |
| Distant lamps clearly dimmer than near ones | Too much voltage drop on the line | Thicker wire or higher voltage, as in 3.2 |
| Arc lamp flickers and hisses | Poor carbons; gap too wide; unsteady current | Change the carbons; check the regulator |

---

## 6. Electrolysis

### 6.1 Principle and energy consumption

Electrolysis uses current to drive a chemical reaction: metal ions gain electrons at the cathode and are deposited as metal. How much is deposited is decided entirely by the quantity of electricity passed (Faraday's law; for the formula and examples see [Advanced chemistry – Electrolysis and Faraday's laws](../09-advanced-science-and-engineering/05-advanced-chemistry.md#53-electrolysis-and-faradays-law)). Here only the two figures needed in engineering: **how many ampere-hours, and how much energy, per kg of product**.

| Product | Electricity per kg (approx.) | Voltage per cell (approx.) | Energy per kg (approx.) | Can it be done on a small station? |
|------|-------------------|-------------|---------------|----------------|
| Electrolytic refining of copper | 850 Ah | 0.2-0.4 V | 0.2-0.4 kWh | ✓ Yes; the most worth doing |
| Zinc plating (rustproofing iron) | 820 Ah | 2-4 V | — (by area) | ✓ Yes |
| Copper plating | 850 Ah | 1-3 V | — (by area) | ✓ Yes |
| Chlorine (with caustic soda at the same time) | 760 Ah | 3.5-4.5 V | About 3 kWh | Possible in principle, very dangerous; see 6.4 |
| Aluminium | 3000 Ah | 4-5 V | 15-20 kWh | ✗ Almost impossible; see 6.5 |

```
What electrolysis has in common: low voltage, high current
  each cell needs only a few tenths of a volt to a few volts, but the current is tens to thousands of amperes

→ it cannot be connected straight to a 220 V network. The ways round it:
  1. many cells in series, so that the total voltage approaches the generator voltage
  2. wind a special low-voltage, high-current DC generator (few turns of thick wire, see chapter 10)
  3. it must be DC: with AC the anode and cathode keep changing places and nothing is deposited
     (an AC network must be rectified first; before rectifiers, only DC generators could be used)
```

### 6.2 Electrolytic refining of copper: better-conducting wire

Crude copper you smelt yourself contains iron, sulphur, arsenic and other impurities, and its resistivity may be tens of percent higher than pure copper. Electrolytic refining gives copper of over 99.9% purity: **wire of the same section has a markedly lower resistance, which amounts to saving copper**.

```
Principle:
  anode: crude copper plate; copper dissolves into the solution (Cu → Cu²⁺)
  cathode: thin pure copper sheet; copper from the solution is deposited on it (Cu²⁺ → Cu)
  impurities more reactive than copper (iron, zinc, nickel) stay in solution;
  less reactive ones (gold, silver) and insoluble matter sink to the bottom as "anode slime" (precious metals can be recovered)

Electrolyte: copper sulphate solution with a little sulphuric acid (about 150-200 g of copper sulphate and about 50-150 g of sulphuric acid per litre)
Tanks: lead-lined wooden tanks, glazed pottery jars, wooden tanks lined with pitch
Current density: about 200-300 A per square metre of cathode area
Temperature: the solution conducts better at about 50-60°C (the tanks can be put where the station has waste heat)
```

```
Example: a 1 kW, 6 V, about 160 A low-voltage generator
  20 tanks in series, about 0.3 V each (total about 6 V), 160 A through each
  copper deposited per tank per hour: 160 Ah ÷ 850 Ah/kg ≈ 0.19 kg
  20 tanks × 0.19 kg ≈ 3.8 kg/h; running 10 hours a day ≈ 38 kg of refined copper
  → about 1 t of refined copper in a month, enough for about 1 km of 35 mm² twin line (see the copper figure in 3.2)
  cathode area per tank: 160 A ÷ 250 A/m² ≈ 0.64 m² (e.g. cathode plates of 0.32 m² on each face)
```

```
Steps:
1. Cast the crude copper into anode plates about 2-3 cm thick, with lugs cast at the top for hanging
2. Make the cathode "starting sheets": first plate a thin layer of copper onto a smooth copper plate or an oiled iron plate and peel it off
3. Hang anodes and cathodes alternately in the tank, about 4-5 cm apart, never touching (touching means a short circuit)
4. All anodes to positive, cathodes to negative; tanks in series
5. Switch on. Check daily: any short circuits (a hot spot), any spikes growing on the cathodes
   (a spike reaching the anode shorts it; scrape them off in time)
6. Take out the cathodes when about 1-2 cm thick; replace the anodes when dissolved to about 1/5
7. Impurities build up in the solution; draw off and replace part of it regularly
8. Collect the anode slime, dry it and keep it for extracting gold and silver later
```

### 6.3 Electroplating

**Principle**: as in refining, except that the cathode is the part to be plated. Its surface gets a thin, even layer of metal.

```
Example: zinc-plating an iron part of 1 dm² (100 cm²) to 10 μm
  volume of zinc = 0.01 m² × 0.00001 m = 1 × 10⁻⁷ m³, mass about 0.71 g
  electricity needed ≈ 0.71 g × 0.82 Ah/g ≈ 0.58 Ah
  at 2 A (current density about 2 A/dm²): about 0.3 hours, i.e. about 20 minutes
  (efficiency is below 100% in practice; plate a few minutes longer)
```

| Coating | Use | Solution (approx.) | Current density (approx.) | Notes |
|------|------|---------|-------------|------|
| Zinc | Rustproofing iron parts, iron wire, telegraph wire | Zinc sulphate solution, about 250 g per litre, slightly acid | 1-3 A/dm² | Can be passivated afterwards in dilute chromate solution; leave it out if you cannot |
| Copper (acid) | Building up copper and brass parts; electroforming (copying printing plates, models) | About 200 g copper sulphate per litre, plus about 50 g sulphuric acid | 1-3 A/dm² | An iron part put straight in first gets a loose layer of copper by "displacement", which does not adhere; see below |

```
Steps:
1. Degrease: boil or scrub the parts in hot alkaline water (wood-ash water or soda water); rinse clean
2. Derust: dip briefly in dilute acid (dilute, "acid into water",
   see Chemistry – Diluting strong acid: acid into water); rinse clean
   → from this step on, do not touch the parts by hand; hang them on copper wire
3. Put them into the plating tank at once, live (switch on first, then put the part in, to prevent displacement)
4. The anode is the metal being plated (zinc plate, copper plate), about 1-2 times the area of the parts
5. Work out current and time from the area; during plating, move the parts gently or stir the solution
6. Take out, rinse and dry; a dull, blistered coating that rubs off means the preparation was not clean or the current too high

Copper-plating iron: historically an alkaline cyanide bath was used for the first coat; cyanide is highly toxic, and this book neither describes nor recommends it.
  When iron must be copper-plated, zinc-plate it first or use another method, or simply zinc-plate it against rust
```

For the right way to dilute acid see [Chemistry – Diluting strong acid: acid into water](../08-basic-science/03-chemistry.md#64-diluting-concentrated-acid-acid-into-water).

```
⚠️ Safety in the plating room:
- hydrogen is given off at the cathode in electrolysis: ventilate above the tanks; naked flames strictly forbidden
- acid plating solution on the skin or in the eyes: rinse at once with plenty of clean water: skin for more than 30 minutes, eyes for at least 15-20 minutes, then get medical help
- spent plating solution contains heavy metals: never pour it into rivers or soakaways; settle it centrally and bury the sludge far from water sources
- the plating-room floor is wet: wires and switches must be low-voltage (the tanks themselves need only a few volts)
```

### 6.4 Electrolysing brine: principle and conditions

```
Principle: electrolysing salt solution
  the anode (positive) gives off chlorine; the cathode (negative) gives off hydrogen, while caustic soda forms in the solution
  overall: salt + water → caustic soda + chlorine + hydrogen

Conditions:
- a diaphragm (historically asbestos, today an ion-exchange membrane) must separate the anode and cathode compartments;
  otherwise the chlorine and caustic soda react again, and hydrogen mixed with chlorine explodes
- the anode must resist chlorine: ordinary metals are eaten away; historically graphite or carbon was used
- about 3.5-4.5 V per cell, about 3 kWh per kg of chlorine (with about 1.1 kg of caustic soda at the same time)
```

```
⚠️ Why this book gives the principle only:
- chlorine is highly toxic and can kill within minutes; a leak in the workshop can poison a whole group of people
- a mixture of hydrogen and chlorine explodes in light or at a spark
- the caustic soda produced is a strong alkali that can blind if splashed in the eyes
→ get the disinfectants and caustic soda the community needs first by the routes in the basic chemical industry chapter,
  made by people who know chemistry in a special ventilated workshop
```

For other routes to disinfectants and caustic soda see [Basic chemical industry](08-basic-chemical-industry.md).

For disinfecting drinking water see [Water engineering and supply – Disinfection](../07-everyday-living-skills/10-water-supply.md#disinfection); for the dangers of chlorine poisoning see [Chemistry – Toxic gases](../08-basic-science/03-chemistry.md#92-toxic-gases).

### 6.5 Electrolytic aluminium: why it cannot be done for now

```
History: invented by Hall and Héroult in 1886. Before then aluminium was dearer than silver

Principle: alumina dissolved in molten cryolite (about 950-970°C),
      with carbon anodes and direct current; aluminium is deposited on the bottom of the cell
Conditions (all severe):
1. Pure alumina: extracted from bauxite with caustic soda (the Bayer process), needing chemical industry on a large scale
2. Cryolite: natural cryolite occurs in very few places; making it needs hydrofluoric acid (highly toxic, highly corrosive)
3. Electricity: about 15-20 kWh per kg of aluminium, about 4-5 V per cell, currents of thousands to hundreds of thousands of amperes,
   and no stopping, 24 hours a day: after a power cut the molten salt in the cell solidifies and the whole cell is ruined
4. Carbon anodes: about 0.5 kg of good carbon consumed per kg of aluminium

Example: a 10 kW village station given over entirely to aluminium, ignoring all the other difficulties,
      would still produce only about 0.5-0.7 kg of aluminium an hour, and needs a special generator of 5 V and about 2000 A

Conclusion: until the network reaches several thousand kW, aluminium can only be salvaged and remelted;
      see Scrap metal recycling and aluminium casting
```

For recycling and remelting scrap aluminium see [Scrap metal recycling and aluminium casting](../05-metallurgy/05-scrap-metal-recycling-and-aluminium-casting.md).

---

## 7. Electric heating and electric tools

### 7.1 Electric heating: convenient but wasteful

```
The principle of electric heating is the simplest: current through a resistance wire heats it, P = U² ÷ R

Example: a 220 V, 1 kW electric stove
  R = 220² ÷ 1000 ≈ 48 Ω
  with nickel-chromium resistance wire (resistivity about 1.1 × 10⁻⁶ Ω·m), 0.5 mm in diameter (section about 0.2 mm²):
    resistance per metre ≈ 1.1 × 10⁻⁶ ÷ (0.2 × 10⁻⁶) ≈ 5.6 Ω
    length needed ≈ 48 ÷ 5.6 ≈ 8.6 m, wound into a coil set in grooves in firebrick

Where resistance wire comes from:
✓ nickel-chromium and iron-chromium-aluminium resistance wire cannot be made yourself → salvage old stoves, hair dryers, ovens, water heaters
✓ iron wire can substitute, but oxidises and burns through quickly in air above about 500°C → only for low-temperature heating (drying, keeping warm)

Why it is wasteful:
  coal → steam engine (efficiency about 10%) → generator (about 85%) → wires → electric heat
  1 kg of coal burnt directly gives all its heat; turned into electricity and back into heat, less than a tenth is left
→ use electric heat only where nothing else will do:
  ✓ where precise temperature control is needed: incubators, medical sterilising, laboratories
  ✓ where naked flames are not allowed: drying near dust or flammables
  ✓ soldering irons, small stoves: little power, convenient
  ✓ surplus night-time power from a hydro station
  ✗ cooking and space heating by electricity (unless the power is hydro and there is a surplus)
```

```
Electric arc furnace: melting scrap steel with an arc, the main way steel is recycled today. The principle is the same as the arc lamp,
  only with far more power: melting 1 t of steel needs about 400-600 kWh, and the furnace must be at least several hundred kW
  → beyond a village station; the first step is arc welding for repairs and joining,
  see Welding and joining – Arc welding
```

For arc-welding equipment and protection see [Welding and joining – Arc welding](../05-metallurgy/06-welding-and-joining.md#6-arc-welding).

### 7.2 Motors in place of the lineshaft

Factories of the steam age had one large steam engine driving every machine through lineshafts and belts (see [Applications of steam power](07-applications-of-steam-power.md)). Motors give each machine its own power.

```
Advantages of motors:
✓ run only the machines in use; idle machines use no energy (the lineshaft running light itself takes about 20-40% of the power)
✓ machines can be placed anywhere, not lined up along a lineshaft
✓ no workshop full of belts; far fewer entanglement accidents
✓ the station can be far from the workshop (by the river), and the workshop built in the village

Transition: first replace the steam engine with one large motor driving the whole lineshaft, then gradually give each machine its own motor
```

```
Choosing motors:
- power about 1.2-1.5 times what the machine actually needs (reference values: small lathe about 0.5-1 kW,
  bench drill about 0.3-0.5 kW, grinder about 0.5-1 kW, circular saw about 1-3 kW, flour mill about 3-5 kW)
- speed: motors usually run at 1000-1500 revolutions per minute or more; reduce with pulleys (for pulley calculations see chapter 07)

Starting DC motors (important):
  a stationary motor has no back EMF, and the current is limited only by the armature resistance
  Example: a 220 V motor with an armature resistance of 0.5 Ω
    switched straight on: current ≈ 220 ÷ 0.5 = 440 A → fuse blows, commutator sparks, armature burns out
    with a starting resistance of about 4.5 Ω in series: current ≈ 220 ÷ 5 = 44 A;
    once the motor is turning, cut the resistance out in several steps
  → DC motors of 2 kW and over must have a starting rheostat; write the order of operation beside the switch

⚠️ A series-wound DC motor (strong starting force, suited to hoisting and tramcars) runs faster and faster with no load until it flies apart
   → a series motor must always stay loaded; do not drive through a belt (if the belt breaks it runs light); couple it directly with gears
```

For the principle and construction of motors see [Generators and motors](10-generators-and-motors.md).

### 7.3 Safety with electric tools and machines

```
✓ the metal frame of every motor is connected to the protective conductor (see 4.3)
✓ every motor has its own switch and fuse in front of it, mounted within arm's reach
✓ guards over belts, gears and couplings: a motor does not "slow down gently"; being caught is just as fatal
✓ hand-held electric tools (drills, grinders): low voltage of 36 V or below wherever possible, or salvaged double-insulated ones
✗ no 220 V hand-held electric tools on wet floors
✗ before working on a machine, switching off is not enough: open the switch, remove the fuse, and hang a "Men at work – do not switch on" sign
```

---

## 8. Telegraph and telephone

### 8.1 Telegraph lines

The telegraph was the first use of electricity in communication and asks the least of it: a few cells, one iron wire and an electromagnet are enough. For making the cells, key and receiver see [Batteries and electromagnetism](09-batteries-and-electromagnetism.md); for Morse code see [Electrical engineering and electronics – Morse code](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md#82-morse-code). Here only the **line**.

```
Single wire with earth return: string only one wire, drive an earth electrode at each end, and use the earth as the return
  → saves half the wire; historical telegraphs were almost all like this

Estimating line resistance:
  galvanised iron wire 4 mm in diameter, section about 12.6 mm², resistivity about 1.0 × 10⁻⁷ Ω·m
  resistance per km ≈ 1.0 × 10⁻⁷ × 1000 ÷ (12.6 × 10⁻⁶) ≈ 8 Ω
  a 20 km line is about 160 Ω; with the earth resistance at both ends and the receiver coil, about 300-500 Ω in all
  the receiver needs about 20-50 mA to work reliably
  → battery voltage about 0.03 × 400 ≈ 12 V (about 8-10 copper-zinc or Daniell cells)

Longer distances: put a relay part way: a sensitive electromagnet that closes a contact on a weak current,
  sending out a strong signal again from the local battery. One station every few tens of km, relaying without limit

Line requirements:
✓ on insulators, separate from power lines (not on the same poles; where they must cross, the power line goes above)
✓ leakage is worst in rain: glaze the insulators and make them umbrella-shaped (keeping the underside dry)
✓ fit a spark gap where the line enters the building, against lightning (see 4.5)
```

### 8.2 The telephone

```
Principle: sound → varying current → sound
Transmitter (carbon microphone): a layer of carbon granules (crushed and sieved carbon rods) between two carbon plates,
  one plate attached to a thin diaphragm. Sound pushes the diaphragm, the granules are pressed tighter and looser,
  the resistance changes with them, and so the battery current varies with the sound
Receiver: a small electromagnet with a very thin soft-iron plate (about 0.2 mm) in front of it.
  The varying current makes the electromagnet stronger and weaker, pulling the plate so that it vibrates and gives out sound

The simplest telephone (one set at each end):
  transmitter + receiver + 3-6 V battery + an induction coil (a small transformer
  that steps up the varying current of the transmitter circuit before it goes on to the line, so that it carries further)
  add a small hand-cranked generator and bell for calling the other end

Distance: a few km to a dozen or so km with iron wire; further with copper wire
A telephone on a single wire with earth return is very noisy (a nearby power line brings in a hum)
  → use two wires for telephones wherever possible, and transpose (cross over) the two wires every few poles
```

![The simplest telephone](../../images/simple-telephone.svg)

*Figure: The simplest telephone: carbon transmitter and battery on the induction-coil primary; the secondary goes through the line to the receivers at both ends*

```
Priorities:
- where salvaged telephones, walkie-talkies or radios exist, use them first
  (see Emergency communication and family tracing)
- a home-made telephone is much harder than a telegraph (transmitter sensitivity, noise); link communities by telegraph first
```

For using ready-made communication equipment see [Emergency communication and family tracing](../02-disaster-response/06-emergency-communication-and-family-reunification.md).

---

## 9. Operation, maintenance and fault-finding

### 9.1 Duty and records

```
Station operating rules (the minimum):
1. At least one person on duty each shift; the attendant must have read section 10 of this chapter and passed a test
2. Record every hour: voltage, current, generator and bearing temperatures (by hand or thermometer),
   water level or boiler pressure
3. On abnormal voltage, smoke or a burning smell from the generator, or heavy sparking at the brushes → shed load first, stop if necessary
4. At handover, tell the next shift face to face: which line is under repair, which switch has a sign on it, anything abnormal
5. Write down every accident and outage: time, cause, what was done, how to prevent it in future
```

### 9.2 Routine maintenance

| Interval | Items |
|------|------|
| Daily | Heavy sparking at generator brushes and commutator; bearing oil level and temperature; switchboard meter readings |
| Weekly | Clean carbon dust off the commutator; check fuses and switch contacts for blackening or overheating; battery electrolyte level and specific gravity |
| Monthly | Patrol the line: poles leaning, wires touched by branches, insulators broken; joint temperatures |
| Quarterly | Consumers' lamp wiring, switches, protective conductors on motor frames; wiring in the plating room and damp places |
| Yearly (in the driest season) | Measure earth resistance; test line insulation; rot at the foot of poles; lightning gaps |

### 9.3 Fault-finding

| Symptom | Possible causes | How to check and what to do |
|------|-----------|-----------|
| No power on the whole network | Generator not exciting (residual magnetism lost); main fuse blown; drive belt off | Look at the voltmeter first; "flash" the field coils from a storage battery (see chapter 10) |
| No power on one circuit | That circuit's fuse blown | **Find the cause first** (short circuit, overload), then fit a fuse of the same rating |
| Fuse keeps blowing | Short circuit on the line; leakage in some appliance; overload | Disconnect section by section to find it; use an insulation test to find the leak |
| Voltage low everywhere | Load too great; speed too low; field rheostat set wrongly | Shed load; check the prime mover; adjust excitation |
| Voltage low at the far end | Line too thin and too long; poor contact at joints | Recalculate as in 3.2; measure the voltage drop across each joint |
| Tingling when touching an appliance's case | Insulation damaged, case live, and the protective conductor broken or missing | **Stop using it at once**; check the protective conductor and insulation |
| Wire or joint hot, burning smell | Overload; loose joint | Shed load; remake the joint |
| Heavy sparking at generator brushes | Commutator dirty or out of round; wrong brush pressure; overload | Clean and true the commutator; adjust the brushes |

---

## 10. Electrical safety

### 10.1 Effects of current on the body

**It is the current that harms; the voltage decides how much current it can push through the body.**

| Current through the body (AC 50 Hz, approx.) | Effect |
|---------------------------|------|
| 1 mA | Just perceptible, tingling |
| 5-10 mA | Pain; above about 10 mA the hand muscles go into spasm and you cannot let go of a wire you are holding |
| 20-30 mA | Spasm of the breathing muscles, difficulty breathing; residual-current devices are set to trip here |
| 50-100 mA and over | A fraction of a second through the heart can cause ventricular fibrillation and cardiac arrest |
| A few A and over | Severe deep burns |

```
The perception and fibrillation thresholds for DC are roughly 2-4 times those for AC, but that does not make DC safe:
- a few hundred volts DC can kill just as well
- the shock is strongest at the moment DC is switched on and off, and a DC arc does not go out, so burns are worse

Body resistance (hand to foot, approx.):
  skin dry and unbroken: several thousand Ω and over
  skin damp, sweating: about 1000 Ω
  standing in water, wound in contact: a few hundred Ω
  → at the same 220 V: tens of mA when dry (still possibly fatal), hundreds of mA when wet (certain death)
```

### 10.2 Five steps for working dead

**For any repair, wiring, lamp change or fuse change, follow this order, and leave out no step:**

```
1. Isolate: open the switch for this line, and remove the fuse
   (someone else may close the switch; only removing the fuse is safe)
2. Test: with a voltage tester (or a lamp matched to the voltage) test every wire at the place you will work,
   and confirm it really is dead. Try the tester on a live point first to prove it works
3. Earth: with a heavy temporary earthing lead, connect the earth end first, then short all the conductors you will work on together and to earth
   → if someone closes the switch by mistake or the line picks up induced voltage, the current goes through the earthing lead, not through a person
4. Sign: hang a "Men at work – do not switch on" sign on the open switch; lock it if it can be locked,
   and the person working keeps the key on them
5. When the work is finished: all people and tools clear → remove the temporary earth → take down the sign → the person who hung the sign closes the switch personally
```

```
Other rules:
✓ electrical work needs at least two people: one working, one watching (watching, able to pull the switch at any moment, trained in first aid)
✓ tool handles insulated; dry rubber-soled shoes; stand on a dry board or rubber mat
✓ when you must touch something that may be live, touch it lightly with the back of the hand (if live, the muscle contraction pulls the hand away),
  with the other hand behind your back touching nothing (so current cannot go from one hand through the heart to the other)
✓ capacitors and long lines may hold a charge after switching off; discharge them with the earthing lead before touching
✓ warning signs on the station, switchboards and battery room; keep children and anyone with no business there out
✗ no "quick job while it's live"; no work after drinking; no one climbs a pole alone
✗ do not borrow an outage someone else has signed for to do your own work
```

```
Rules for all residents (put on the notice board, teach every child):
- do not touch wires, climb poles or fly kites under wires
- if you see a fallen wire, keep at least 10 m away and tell the station;
  see Household electrical safety – Electricity in damp places
- when a bulb fails, have the electrician change it; do not take lampholders apart yourself
- if someone gets a shock: switch off first; do not pull the person with your hands
```

For dealing with fallen wires see [Household electrical safety – Electricity in damp places](../07-everyday-living-skills/08-household-electrical-safety.md#electricity-in-damp-places).

### 10.3 First aid for electric shock

**Switch off first, then rescue.** If you cannot switch off, push the wire away with a dry wooden stick while standing on something dry and insulating; do not go near high-voltage lines until they are confirmed dead. Then check breathing; if there is none, start CPR at once, use an AED as soon as you can, and call 120.

The details are not repeated here; every electrician and attendant must learn them:
- [Acute symptoms – Electric shock injury](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries) (switching off, rescue, checking the casualty, burns)
- [Acute symptoms – Low voltage and high voltage](../01-first-aid-and-family-health/05-acute-symptoms.md#low-voltage-versus-high-voltage) (step voltage, fallen wires, trapped in a car under a wire)
- [Basic first aid – Cardiopulmonary resuscitation (CPR)](../01-first-aid-and-family-health/00-basic-first-aid.md#cardiopulmonary-resuscitation-cpr)
- Electrical fires: switch off first, never use water: [Fire – Electrical fires](../02-disaster-response/04-fire.md#electrical-fires)

```
The station and every workshop must have:
- [ ] a main switch that can be found at once, clearly marked
- [ ] a dry wooden stick (about 1.5 m) hanging beside the switchboard
- [ ] at least one attendant trained in CPR
- [ ] a dry-powder or carbon-dioxide extinguisher, or a box of dry sand; no water on electrical fires
- [ ] the shock first-aid steps posted on the wall
```

---

## 11. Difficulty and risk overview

| Item | Difficulty | Risk | Main dangers | Prerequisites |
|------|------|------|---------|------|
| 12-36 V battery lighting | ⭐ | ☠️ | Battery short circuit and fire, hydrogen | Salvaged or home-made batteries |
| Fuses, switches, switchboard | ⭐⭐ | ☠️☠️ | Arc burns | Lead-tin, copper, porcelain or slate |
| 220 V DC small grid | ⭐⭐⭐ | ☠️☠️☠️☠️ | Electric shock, electrical fire, falls from height | Generator, lots of copper wire, insulators, earthing |
| Earthing and protective conductors | ⭐⭐ | ☠️ (done well, it saves lives) | Live cases if done badly | Steel pipe, copper wire |
| Arc lamp | ⭐⭐ | ☠️☠️ | Ultraviolet, sparks, carbon monoxide | Carbon rods, DC supply |
| Carbon-filament lamp | ⭐⭐⭐⭐ | ☠️☠️ | Glass implosion, mercury (if a mercury pump is used) | Glassworker, platinum lead-ins, vacuum pump |
| Electrolytic copper refining, electroplating | ⭐⭐⭐ | ☠️☠️ | Acid, hydrogen, heavy-metal waste | Sulphuric acid, low-voltage high-current generator |
| Electrolysing brine | ⭐⭐⭐⭐ | ☠️☠️☠️☠️☠️ | Chlorine, hydrogen-chlorine explosion, caustic soda | Diaphragm, graphite anodes, chemical workshop |
| Electrolytic aluminium | ⭐⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Molten salt, fluorides, heavy current | Grid of several thousand kW, complete chemical industry |
| Motors in place of the lineshaft | ⭐⭐⭐ | ☠️☠️☠️ | Electric shock, starting surge, being caught in machinery | Motors, starting resistances |
| Telegraph lines | ⭐⭐ | ☠️ | Lightning, falls from height | Iron wire, batteries, insulators |
| Telephone | ⭐⭐⭐ | ☠️ | As above | Carbon granules, thin iron plate, induction coil |
| Stepping up for long distance (over 1 kV) | ⭐⭐⭐⭐ | ☠️☠️☠️☠️☠️ | High-voltage shock, flashover | Alternator, transformers, high-voltage insulators |

Difficulty: ⭐ one or two people can learn it in a few days → ⭐⭐⭐⭐⭐ needs a large team and complete industry; risk: ☠️ low → ☠️☠️☠️☠️☠️ one mistake can kill several people.

---

## 12. Checklists

### 12.1 Before building a grid

- [ ] A load list has been drawn up, the maximum simultaneous load calculated, and the generator has about 30-50% in hand
- [ ] Voltage and DC/AC decided, uniform across the whole network, written into the standard
- [ ] The section of every length of wire calculated for voltage drop and current rating; there is enough copper
- [ ] Every circuit has a fuse; fuse wire tested and its rating marked
- [ ] The station has a working earth, every line carries a protective conductor, earth resistance measured
- [ ] Switchboard of slate or porcelain, with a voltmeter and an ammeter
- [ ] At least two electricians have read section 10 of this chapter and can demonstrate the five steps for working dead
- [ ] At least one attendant trained in CPR

### 12.2 Before every energising

- [ ] Everyone clear of the line, all temporary earths removed, signs taken down
- [ ] Insulation tested between wires and between each wire and earth
- [ ] Fuse ratings match the wires; no copper or iron wire substituted
- [ ] Close the main switch first, then the branches one by one; start motors in the proper sequence

### 12.3 Before every repair

- [ ] Isolate, remove the fuse
- [ ] Test, proving the tester works
- [ ] Fit temporary earths
- [ ] Hang the sign, lock off
- [ ] Someone watching

---

## Related chapters

- ⏮️ [Generators and motors](10-generators-and-motors.md) - Where the generators, motors and transformers used in this chapter come from
- ⏮️ [Batteries and electromagnetism](09-batteries-and-electromagnetism.md) - Storage batteries, home-made instruments, wire insulation, telegraph equipment
- ⏭️ [Internal combustion engines and petroleum](13-internal-combustion-engines-and-petroleum.md) - Small engines that can drive a generator
- 🔗 [Radio and vacuum tubes](14-radio-and-vacuum-tubes.md) - From the vacuum of carbon-filament lamps to vacuum tubes
- 🔗 [From technology to industry](12-from-technology-to-industry.md) - Standards, training, records and worker protection
- 🔗 [Overview and roadmap](00-overview-and-roadmap.md) - Stage six: aims, manpower and time for electric power
- 🔗 [Basic chemical industry](08-basic-chemical-industry.md) - Sulphuric acid, caustic soda, bleaching powder: raw materials for electrolysis and alternative routes
- 🔗 [Applications of steam power](07-applications-of-steam-power.md) - Lineshafts, belts and guarding against being caught in machinery
- 🔗 [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) - Principles of AC, transformers and transmission
- 🔗 [Household electrical safety](../07-everyday-living-skills/08-household-electrical-safety.md) - Residual-current devices, sockets, restoring power after a disaster
- 🔗 [Sheet and wire](../05-metallurgy/11-sheet-and-wire.md) - Drawing copper wire
- 🔗 [Acute symptoms – Electric shock injury](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries) - First aid for electric shock
- 🔗 [Rebuilding measurement standards – Electricity](../08-basic-science/09-rebuilding-measurement-standards.md#72-electricity) - Calibrating the ampere with electrolytic copper, calibrating meters

---

**Remember: a grid is judged not by how big its generator is, but by whether every wire is thick enough, every fuse is as specified, every case is earthed, and every electrician switches off before touching. Electricity can light up a whole village, and in an instant it can take its most experienced person.**
