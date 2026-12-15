# Generators and Motors

> **A generator turns the rotation of water wheels and steam engines into electricity, and a motor turns electricity back into rotation: they are the same machine. Their principle fits on one page; the hard parts are the magnets, the iron cores, several tens of kg of copper wire, the insulation and the commutator. This chapter starts with magnets and goes as far as calculating, winding, assembling and testing**

## ⚠️ Safety first

**Generators and motors carry two dangers at once: electricity and rotation.**

- ⚡ **High voltage**: as a self-excited generator speeds up, its voltage rises with it. A generator designed for 110 V gives over 160 V at half as fast again; most machines in this chapter are above the 36 V safe voltage
- ⚡ **High voltage when a field coil is opened**: a field coil is a large inductance; opened suddenly while live, it throws several thousand volts across its ends for an instant, puncturing insulation, drawing an arc at the switch, and able to knock down the person holding it (see [3.6](#36-energy-in-the-field-coil))
- 🌀 **Motor "runaway"**: if the field of a shunt motor breaks while running, or a series motor runs without load, the speed keeps rising until the armature bands burst and the commutator flies apart
- ⚙️ **Being caught in the machine**: belts, pulleys, couplings and the armature itself catch clothing, hair and gloves; a generator of a few kW takes a good while to stop
- 🔥 **Sparks and fire**: sparking at the commutator and brushes can ignite varnish solvents (alcohol, turpentine), wood dust and hydrogen given off by storage batteries
- ☠️ **Fumes from baking varnish and burning insulation**: dipping and baking varnish, and burning the insulation off old coils, give off toxic fumes; do it only outdoors or with good ventilation
- 🔋 **Storage batteries**: short-circuit currents of several hundred amperes can make a spanner red hot; charging gives off hydrogen, which explodes at a spark

```
This chapter's bottom lines:
1. Use what exists first: car alternators, salvaged motors and transformers are far better than anything you wind yourself
2. Make the first home-made machine below 36 V (this chapter's example A); learn before raising the voltage
3. Before touching anything above 36 V, read the electrical safety part of the Power systems and applications chapter in full
4. Never connect wires live; before removing or changing wiring, stop, disconnect, discharge, then confirm dead with a meter
5. Guard every rotating part of the machine; during trial runs stand outside the plane of rotation
6. If someone is electrocuted: cut the power first, then rescue; call 120 at once; if breathing and heartbeat have stopped, do CPR
```

For electric shock first aid see [Acute symptoms – Electric shock injuries](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries) and [Basic first aid – CPR](../01-first-aid-and-family-health/00-basic-first-aid.md#cardiopulmonary-resuscitation-cpr). For the basic concepts of electricity see [Physics – Electricity and magnetism](../08-basic-science/02-physics.md#7-electricity-and-magnetism); for an introduction to the principles see [Electrical engineering and electronics – Generators](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md#3-generators); for cells, electromagnetic experiments and home-made instruments see [Batteries and electromagnetism](09-batteries-and-electromagnetism.md); for distribution and electrical safety see [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md).

**This chapter is only for a civilisation-collapse scenario without existing electric power.** In a modern society, generation and connection to lines must be done by licensed electricians to code; never connect a home-made generator to the public grid or to a house's distribution board.

---

## 1. Why generators

### 1.1 The limit of cells

The copper-zinc and Daniell cells in [Batteries and electromagnetism](09-batteries-and-electromagnetism.md) make electricity, but they **burn zinc**.

```
Zinc's atomic weight is about 65.4, and each zinc atom gives up 2 electrons:
  each 1 Ah delivered consumes about 1.22 g of zinc in theory
  a copper-zinc cell gives about 1 V → 1 kWh = 1000 Ah → about 1.2 kg of zinc in theory,
  plus about 1.8 kg of sulphuric acid; utilisation is low in practice, so 2-3 times that

The 10 kW station in the overview generates 100 kWh a day:
  replaced by cells → several hundred kg of zinc and more sulphuric acid every day
  → impossible. Cells are only for the telegraph, instruments, experiments and storage
```

Generators burn water and coal: a water wheel or steam engine turns them and they make electricity, with the copper and iron themselves hardly consumed. **The electrical age really began with the generator, not the cell.**

### 1.2 The road history took

```
1820  Oersted: a current deflects a magnetic needle
1821  Faraday: the first "motor" (a wire turning round a magnet)
1831  Faraday: electromagnetic induction; the copper disc generator
1832  Pixii: hand-turned permanent-magnet generator with a commutator, giving current in one direction
1830s-1860s permanent-magnet generators (magnetos) grow larger; from 1858 used for lighthouse arc lamps
          → steel magnets are too weak; the machines are cumbersome, several t giving only one or two kW
1860  Pacinotti: the ring armature
c. 1866 Siemens, Wheatstone and others: the self-excited generator: no permanent magnets;
          the generator's own output excites its electromagnets
1870  Gramme: the ring-armature generator, the first practical industrial generator
1873  at the Vienna exhibition it is found that a generator turns when current is fed to it → practical motors
1872-1880 the drum armature; machine efficiency rises to about 85-90%
1882  the first commercial power stations (DC)
mid to late 1880s transformers, alternators, induction motors → long-distance AC transmission
```

**The key step was self-excitation**: before it, the size of generators was capped by permanent magnets; after it, with iron and copper alone, generators could be built to tens or hundreds of kW.

### 1.3 Route to rebuilding, and short cuts

| Step | What to do | Prerequisites | Voltage and power | Difficulty |
|------|--------|------|-----------|------|
| 0 | Salvage: car alternators, motors run backwards as generators, old transformers | Still in the ruins | 12-24 V, several hundred W | ⭐ |
| 1 | Repeat Faraday's disc and the hand-turned magneto (teaching) | Copper, steel magnets, galvanometer | A few tenths of a volt to a few volts | ⭐⭐ |
| 2 | Separately excited DC generator (field supplied by a storage battery), charging storage batteries | Soft iron, several kg of copper wire, commutator, lathe | About 32 V, about 300 W (example A) | ⭐⭐⭐ |
| 3 | Self-excited shunt DC generator, DC motor | Success at the previous step; several tens of kg of copper | 110 V, a few to a dozen or so kW (example B) | ⭐⭐⭐⭐ |
| 4 | Alternators and transformers | Laminated cores, better insulation | Several hundred to several thousand volts | ⭐⭐⭐⭐ |
| 5 | Three-phase AC and induction motors | A complete AC system | — | ⭐⭐⭐⭐⭐ |

```
Short cuts you can take:
✓ No need to follow the old road of permanent-magnet generators: permanent magnets are too weak; build machines with electromagnet fields
  (separately excited or self-excited) straight away; the first one will beat the historical magnetos weighing several t
✓ Build drum armatures directly, without first building ring ones (a ring can be a simplification for the first machine, see 4.1)
✓ Do DC first: DC can charge storage batteries, light arc lamps, electroplate and electrolyse,
  and is the easiest to understand; leave AC until you need to send power more than 1 km

Steps you cannot skip:
✗ Without a lathe you cannot make an acceptable commutator or journals
✗ Without a galvanometer and voltmeter you cannot adjust or repair (read the Batteries and electromagnetism chapter first)
✗ Without reliable insulation you cannot raise the voltage
```

---

## 2. Magnets

### 2.1 A few basic quantities

```
Magnetic flux Φ: the total "lines of force" through a surface, unit Wb (weber)
Flux density B: flux per square metre, unit T (tesla), 1 T = 1 Wb/m²
  Φ = B × area

Some reference values (approx.):
  earth's field                              0.00005 T
  surface of natural lodestone               0.01-0.05 T
  between the poles of a steel horseshoe magnet (with a gap)  0.05-0.15 T
  generator air gap (electromagnet field)    0.3-0.7 T
  wrought iron, mild steel begin to saturate about 1.5-1.8 T
  cast iron begins to saturate               about 0.8-1.0 T

Permeability of free space μ₀ = 4π × 10⁻⁷ ≈ 1.257 × 10⁻⁶ (T·m/A)
```

A generator's voltage is proportional to the flux. **The strength of the magnets directly decides how much electricity a machine of a given size can make.**

### 2.2 Natural lodestone

Natural lodestone is magnetised magnetite (iron(II,III) oxide): black, very heavy, with a metallic lustre, able to pick up small iron filings. For finding it see [Geology, minerals and soil](../08-basic-science/06-geology-minerals-and-soil.md).

```
Uses:
✓ magnetising sewing needles, making compass and galvanometer needles
✓ "starting off" steel magnets: rub hardened steel bars with it to get the first artificial magnet
✗ generators: too weak; not worth it
```

### 2.3 Making permanent magnets of steel

Soft iron is easily magnetised and easily loses its magnetism; **hardened high-carbon steel** is hard to magnetise but keeps it. Historical permanent magnets were all hardened steel (later with tungsten, chromium or cobalt, which are better).

```
Making steel permanent magnets:
1. Material: high-carbon steel of about 0.8-1.2% carbon (steel from files, springs, old blades)
   forged into bars or horseshoes; a horseshoe can be built up from several thin plates 3-6 mm thick,
   which harden through and magnetise better than one thick piece
2. Hardening: heat to cherry red (about 780-820°C) and quench in water or brine to full hardness, without tempering
   (for hardening see the metalworking chapter)
3. Magnetising (any one of):
   a. Coil magnetising (best): put the steel in a coil of about 300 turns
      and pass a few tens of amperes from a 12 V storage battery briefly, breaking after 1-2 seconds; repeat 2-3 times
      the field strength in the coil H = turns × current ÷ coil length
      e.g. 300 turns × 30 A ÷ 0.1 m = 90000 A/m, enough to saturate carbon steel
   b. Electromagnet magnetising: lay the steel bar across the poles of a strong electromagnet and slide it back and forth a few times
   c. Rubbing (weakest): rub several tens of times in one direction with one pole of a lodestone or magnet
4. Stabilising: boil for a few hours, so that the unstable part of the magnetism goes first; afterwards it decays little
5. Keeping: store horseshoe magnets with a piece of soft iron (keeper) across the poles;
   do not drop, knock or heat them: all these weaken the magnetism
```

⚠️ Coil magnetising uses a large current: the wires and joints get hot, and the coil sparks at the instant of breaking. Keep away from storage battery filler holes (hydrogen).

### 2.4 Electromagnets: the magnets generators really use

The strength of an electromagnet is set by its **ampere-turns** (turns × current). If the magnetic circuit includes a length of air (an air gap), almost all the ampere-turns are spent on the gap and only a small part in the iron.

```
Ampere-turns needed for the gap ≈ B × gap length ÷ μ₀

Example: to get 0.5 T in two 2 mm gaps (the circuit crosses air twice, 4 mm in all):
  ampere-turns ≈ 0.5 × 0.004 ÷ (1.257 × 10⁻⁶) ≈ 1590 ampere-turns
  add about 20-30% for the iron → about 2000 ampere-turns
  with a 1000-turn coil, 2 A is needed; with 500 turns, 4 A

Conclusions:
✓ every extra 1 mm of gap greatly increases the ampere-turns needed → keep generator air gaps as small as possible,
  but not so small that the armature touches the poles. For hand-made machines take about 2-4 mm per side
✓ once the iron is near saturation, more ampere-turns add almost no flux → the iron section must be large enough
```

### 2.5 Core materials

| Material | Saturation flux density (approx.) | Where used | Notes |
|------|----------------|---------|------|
| Wrought iron (annealed) | 1.6-1.8 T | Poles, armature cores | The best home-made material; from puddling, see [Scaling up iron and steel](04-scaling-up-iron-and-steel.md) |
| Low-carbon mild steel (annealed) | 1.5-1.7 T | Poles, armature, frame | Much like wrought iron |
| Cast iron | 0.8-1.0 T | Frame (yoke) | Cheap and easy to cast, but needs about twice the section of wrought iron |
| Silicon steel laminations (salvaged) | 1.5-1.8 T, low losses | Armatures, transformers | Best; strip from old transformers and motors |
| Hardened steel | — | Cannot be used for cores | High hysteresis, heats up |

```
Annealing: after machining, heat core parts to about 800-900°C and cool slowly in the furnace (or buried in ash)
  → cold working and hammering "harden" iron and spoil its magnetic properties; annealing restores them
```

---

## 3. The principle of the generator

### 3.1 A wire cutting lines of force

A wire moving across a magnetic field at right angles to the lines of force has an EMF between its ends:

```
e = B × l × v
  B: flux density (T); l: length of wire in the field (m); v: speed (m/s)

e.g. B = 0.5 T, l = 0.25 m, v = 13 m/s
  → e = 0.5 × 0.25 × 13 ≈ 1.6 V
  one wire gives only a volt or two → to get 110 V, several tens of wires must be in series
  → this is why the armature is wound with many turns
```

### 3.2 Faraday's disc: why it is not practical

```
A copper disc turns in a magnetic field, with one wire taken from the axle and one from the rim:
  e = ½ × B × ω × r² (ω = 2π × revolutions per minute ÷ 60)

e.g. radius 0.15 m, B = 0.1 T (steel horseshoe magnet), 600 revolutions per minute
  ω ≈ 62.8 rad/s → e = 0.5 × 0.1 × 62.8 × 0.0225 ≈ 0.07 V

Only a few tenths of a volt, and discs cannot be put in series.
→ suitable as a teaching experiment (visible on a galvanometer), not for generating
```

![Faraday disc generator](../../images/faraday-disc.svg)

*Figure: Faraday's disc: brushes on the axle and the rim give only a few tenths of a volt*

### 3.3 A turning coil: alternating current

A coil turning once between two poles has the flux through it go from positive to negative and back, so its ends give alternating current, first one way, then the other.

```
Frequency of the AC: f = pairs of poles × revolutions per minute ÷ 60
  2 poles (1 pair) at 3000 revolutions per minute → 50 Hz
  8 poles (4 pairs) at 750 revolutions per minute → 50 Hz

RMS value of the AC EMF:
  E = 4.44 × f × N × Φ
  N: turns in the coil; Φ: flux per pole (Wb)
```

### 3.4 The commutator: turning AC into DC

Between the coil and the external circuit, fit a copper ring split into two halves (the commutator) that turns with the shaft, with two fixed brushes pressing on it. At the instant the EMF in the coil reverses, the two halves of the ring also change brushes, so the current in the external circuit always flows the same way.

```
With only one coil and two commutator segments: the output is a string of "half waves", rising and falling,
  dropping to zero twice per revolution
With many coils and many segments, each coil connected between two adjacent segments:
  the brushes are always connected to the coils whose EMF is near its maximum
  → almost steady DC output
  → practical generators have from a dozen or so to several tens of segments
```

![Commutator output waveforms compared](../../images/commutator-output.svg)

*Figure: One coil with two segments gives a string of half waves; many coils and segments give almost steady DC*

### 3.5 Excitation: where the field comes from

| Type | Connection | Advantages | Drawbacks | Where used |
|------|------|------|------|---------|
| Permanent magnet | Steel magnets | No excitation supply needed | Steel magnets are weak; the machine is large and heavy | Teaching, magnetos, ignition |
| Separately excited | Field coils fed from an independent source (storage battery) | Easiest to build up; voltage easy to adjust | Needs a storage battery | The first home-made generator (example A) |
| Shunt | Field coils in parallel with the armature | No outside source; voltage fairly steady as load changes | Needs residual magnetism to build up | Lighting, charging; most common |
| Series | Field coils in series with the load | Simple construction | Voltage varies greatly with load; unsuitable for generating | Historical series arc-lamp circuits; series motors |
| Compound | Shunt plus a little series | Voltage does not fall at full load | Complicated to wind | Later power stations |

```
How a self-excited (shunt) generator "builds up by itself":
1. The pole cores always keep a little residual magnetism (left from the last magnetising)
2. As soon as the armature turns, the residual magnetism induces a few volts
3. These few volts across the field coils produce a little field current
4. If the field from this current is in the same direction as the residual magnetism → stronger field → higher voltage → more current
5. This continues until the iron nears saturation and it settles, usually in under half a minute

Three conditions for building up:
✓ Residual magnetism (with a new machine or one long unused, first pass current through the field coils from a storage battery)
✓ Field connections matched correctly to the direction of rotation (connected the wrong way, the residual magnetism is cancelled and it will not build up)
✓ Total field-circuit resistance below the "critical resistance", and speed not less than most of rated speed
```

### 3.6 Energy in the field coil

Field coils have many turns wound on iron cores: a large inductance.

```
Inductance L ≈ total turns × flux ÷ current

The generator of example B (see 4.4): about 2200 turns for the two poles, about 0.038 Wb per pole, field current about 2 A
  L ≈ 2200 × 0.038 ÷ 2 ≈ 42 H (henry)
  stored energy = ½ × L × I² = 0.5 × 42 × 2² ≈ 84 J

When the switch is opened, these 84 J must go within a few milliseconds → several thousand volts across the coil,
  a long arc at the switch, able to puncture the coil insulation

The right way:
✓ connect a discharge resistance (about 1-3 times the field-coil resistance) across the field coil,
  or make the switch "connect the discharge resistance first, then disconnect the supply"
✓ first turn the field current down to minimum with the field rheostat, then open
✗ never pull apart live field leads with bare hands
```

---

## 4. Construction and design calculations of the DC generator

### 4.1 Main parts

```
Stationary part (stator):
  Frame (yoke): cast iron or mild steel; forms the magnetic circuit and is also the machine frame
  Poles: wrought iron or mild steel, carrying the field coils; the pole faces are curved to follow the armature
  Brush gear: holds the brushes; can be turned through an angle to adjust the brush position
  End covers and bearings

Rotating part (rotor):
  Armature core: a cylinder of thin iron laminations stacked together, slotted round the outside
  Armature winding: coils laid in the slots
  Commutator: a ring of copper segments insulated from each other, each connected to the leads of two coils
  Shaft, fan, pulley
```

| Armature type | How made | Advantages | Drawbacks |
|---------|------|------|------|
| Double-T (shuttle) armature | One coil wound on an H-shaped core | Simplest | Only 2 commutator segments; very pulsating output; heats up |
| Ring (Gramme) armature | Coils wound round an iron ring, turn after turn like winding a doughnut | No need to understand winding rules; every coil the same; the core can be wound from iron wire | The copper inside the ring cuts no lines of force, wasting about half the copper |
| Drum armature | Coils laid in slots round the outside of a cylindrical core | All the copper is useful; high efficiency; mechanically strong | Winding rules must be mastered (see 5.4) |

```
Recommendation: with little copper and little experience, the first machine can have a ring armature, easy to wind and repair;
     from the second on, use a drum. The examples in this chapter are all calculated for drum armatures
```

![Two-pole DC generator, cross-section](../../images/dc-generator-section.svg)

*Figure: Two-pole DC generator: frame, poles and field coils, slotted armature core, air gap, and commutator and brushes*

### 4.2 Design formulae

```
EMF of a DC generator (two poles, lap winding):
  E = Φ × Z × n ÷ 60
  Φ: flux per pole (Wb); Z: total conductors on the armature (each turn counts as 2); n: revolutions per minute

Multipolar machines: E = (p ÷ a) × Φ × Z × n ÷ 60
  p: pairs of poles; 2a: number of parallel paths in the armature winding (a = p for lap winding)

Flux per pole:
  Φ = B(air gap) × pole arc × core length
  pole arc = pole-arc ratio (about 0.6-0.7) × π × armature diameter ÷ number of poles

Terminal voltage = E − armature current × armature resistance − brush drop (about 2 V)

Current density (current allowed per square millimetre of conductor section):
  armature coils about 3-5 A/mm² (rotating, well ventilated)
  field coils about 1.5-2.5 A/mm² (stationary, many layers, poor cooling)

Resistivity of copper: about 0.0175 Ω·mm²/m (20°C), about 20% higher at working temperature

Armature surface speed: not more than about 20-25 m/s (take about 10-15 m/s for home-made machines);
  faster needs very good banding and balancing
```

### 4.3 Example A: a 32 V, 300 W charging generator (the first machine)

**Aim**: to charge a 24 V lead-acid battery (12 cells, about 2.4 V per cell on charge, about 29 V in all), driven by belt from a small water wheel. Below 36 V: suitable for practice.

```
Chosen:
  two poles, separately excited (field coils fed from the storage battery)
  1500 revolutions per minute
  armature diameter D = 0.10 m, core length L = 0.10 m
  air-gap flux density B = 0.35 T (hand-made machine, gap about 2 mm per side: a conservative value)
  pole-arc ratio 0.65

1. Flux per pole
   pole arc = 0.65 × 3.14 × 0.10 ÷ 2 ≈ 0.102 m
   Φ = 0.35 × 0.102 × 0.10 ≈ 0.00357 Wb

2. Number of conductors
   for a no-load EMF of about 32 V:
   Z = 60 × E ÷ (Φ × n) = 60 × 32 ÷ (0.00357 × 1500) ≈ 358 conductors
   take 16 slots, 16 commutator segments, 11 turns per coil → 176 turns in all, Z = 352 conductors
   check: E = 0.00357 × 352 × 1500 ÷ 60 ≈ 31.4 V ✓

   check with e = B l v: surface speed v = 3.14 × 0.10 × 1500 ÷ 60 ≈ 7.9 m/s
     per conductor 0.35 × 0.10 × 7.9 ≈ 0.28 V
     176 conductors in series per path, about 0.65 of them under the poles → 0.28 × 176 × 0.65 ≈ 32 V ✓

3. Armature wire
   output current about 10 A, two parallel paths, 5 A per conductor
   at 4 A/mm² → section about 1.25 mm², copper wire about 1.25 mm in diameter

4. Slots
   2 layers of coil sides per slot × 11 conductors = 22 conductors, copper section about 27.5 mm²
   allowing for insulation, slot area about 3 times the copper → about 80 mm²; slot about 7 mm wide and 11 mm deep
   slot pitch = 3.14 × 100 ÷ 16 ≈ 19.6 mm, tooth width about 12 mm ✓

5. Field
   gap 2 mm per side, 4 mm for the two gaps:
   ampere-turns ≈ 0.35 × 0.004 ÷ (1.257 × 10⁻⁶) ≈ 1110; adding the iron and a margin → about 1500 ampere-turns (both poles together)
   take a field current of about 1 A (from the 24 V battery, through a rheostat for adjustment)
   → about 1500 turns for the two poles, about 750 per pole
   wire at 2 A/mm² → 0.5 mm², about 0.8 mm in diameter

6. Copper used (approx.): armature about 1.5 kg, field about 3 kg, plus leads → about 5 kg in all

7. Power
   output 32 V × 10 A ≈ 300 W; small machines are about 65-75% efficient
   → the prime mover needs about 450 W; a small water wheel has plenty to spare
   human pedalling gives only 75-100 W, not enough for full load
```

```
Key points:
✓ At rated speed this machine's open-circuit voltage is about 32 V;
  half as fast again and it exceeds 36 V → the water wheel needs sluice control; do not let it run free and overspeed
✓ With separate excitation the voltage is proportional to speed, and can also be adjusted with the field rheostat
✓ A reverse-current cut-out (see 6.4) is essential between battery and generator; otherwise, when the wheel stops,
  the battery drives the generator as a motor and soon runs flat
```

### 4.4 Example B: a 110 V, 10 kW shunt DC generator

**Aim**: the 10 kW station in the [Overview and roadmap](00-overview-and-roadmap.md). 110 V was the voltage commonly used by the first DC lighting stations in history, and carbon-filament lamps are made for it too. **110 V can kill**: before building and running it, read the safety part of [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md) in full.

```
Chosen:
  two poles, shunt, 1000 revolutions per minute (steam-engine flywheel, belt step-up)
  armature diameter D = 0.25 m, core length L = 0.25 m
  armature surface speed = 3.14 × 0.25 × 1000 ÷ 60 ≈ 13 m/s ✓
  air-gap flux density B = 0.5 T, pole-arc ratio 0.65

1. Flux per pole
   pole arc = 0.65 × 3.14 × 0.25 ÷ 2 ≈ 0.255 m
   Φ = 0.5 × 0.255 × 0.25 ≈ 0.032 Wb

2. Current and resistance drop
   rated current I = 10000 ÷ 110 ≈ 91 A, about 45 A per path
   estimated armature drop about 6 V, brushes about 2 V → EMF needed about 118 V

3. Number of conductors
   Z = 60 × 118 ÷ (0.032 × 1000) ≈ 221 conductors
   take 38 slots, 38 commutator segments, 3 turns per coil → 114 turns, Z = 228 conductors
   check: E = 0.032 × 228 × 1000 ÷ 60 ≈ 122 V ✓ (a little margin, brought back to 110 V with the field rheostat)

4. Armature wire
   45 A per conductor, at 4 A/mm² → about 11 mm², round copper wire about 3.8 mm in diameter
   or flat copper strip about 2.5 mm × 4.5 mm (packs more tightly in the slots)

5. Armature resistance
   mean length per turn about 1.3 m (0.25 m for each side in the slots, about 0.4 m for each end)
   57 turns per path → 74 m
   resistance per path = 0.0175 × 74 ÷ 11.3 ≈ 0.115 Ω; two in parallel ≈ 0.057 Ω
   about 0.07 Ω at working temperature → full-load drop 91 × 0.07 ≈ 6.4 V ✓
   armature copper loss = 91² × 0.07 ≈ 580 W

6. Slots
   2 layers of coil sides per slot × 3 conductors = 6 conductors, copper about 68 mm², slot area about 170 mm²
   → slot about 9 mm wide and 19 mm deep; slot pitch about 20.7 mm, tooth tip about 12 mm wide

7. Commutator
   mean voltage between segments ≈ 2 × 122 ÷ 38 ≈ 6.4 V (should not exceed about 15 V, or flashover between segments becomes likely)
   commutator diameter about 0.15 m

8. Field
   gap 3 mm per side (with an armature this large, hand machining can hardly get it smaller):
   gap ampere-turns per pole ≈ 0.5 × 0.003 ÷ (1.257 × 10⁻⁶) × 1.15 (slotting correction) ≈ 1370
   adding the teeth, poles, frame and armature reaction → about 2200 ampere-turns per pole
   take a field current of about 2 A (about 2% of rated current) → about 1100 turns per pole, about 2200 for the two
   total field-circuit resistance = 110 ÷ 2 = 55 Ω: coils about 45 Ω, about 10 Ω on the rheostat for adjustment
   mean length per turn about 1.0 m → total wire length about 2200 m
   section = 0.0175 × 2200 ÷ 45 ≈ 0.86 mm² → about 1.05 mm in diameter
   field copper loss = 110 × 2 = 220 W

9. Iron sections
   Poles: flux plus about 20% leakage ≈ 0.038 Wb; wrought iron at 1.2 T → about 0.032 m²
         → pole body about 0.13 m wide and 0.25 m long
   Frame: each side carries half the flux, about 0.019 Wb
         mild steel at 1.0 T → 0.019 m²; cast iron can take only about 0.7 T → about 0.027 m²
   Armature core: below the slots each side carries about 0.016 Wb, at 1.2 T
         → iron about 0.053 m thick below the slots, leaving about 0.1 m in the middle for the shaft and spider

10. Copper used (approx.)
   Armature: 148 m × 11.3 mm² ≈ 1.7 L → about 15 kg
   Field: 2200 m × 0.86 mm² ≈ 1.9 L → about 17 kg
   Commutator, leads, brushes → about 5 kg
   In all about 35-40 kg of copper. The whole machine with its iron about 0.5-1 t

11. Efficiency
   armature copper loss about 580 W + field about 220 W + iron loss about 250 W + friction and brushes about 200 W
   ≈ 1.25 kW → efficiency about 89%; estimate about 85% for a home-made machine
   → the prime mover must be at least about 12 kW; with a margin, 15 kW
```

```
What this example shows:
✓ Copper is the bottleneck: a 10 kW generator needs about 40 kg of copper, and the outside lines more still (see the Power systems and applications chapter)
✓ The prime mover must be big enough: one water wheel in the overview gives about 4.7 kW, enough for a generator of only about 4 kW;
  a 10 kW station needs a steam engine of about 15 kW, or several water wheels each driving a generator
✓ Dimensions, flux density and current density were all taken conservatively. With salvaged silicon steel laminations and enamelled wire,
  the same armature can be made smaller and lighter
✓ To change the voltage: the number of conductors is proportional to voltage and the wire section inversely so; the total copper hardly changes
```

![Main dimensions of the example B generator](../../images/dc-generator-example-b.svg)

*Figure: Main dimensions of the example B 10 kW, 110 V generator*

### 4.5 Rough sizing

When there is no time for a full calculation, first estimate the armature size from an empirical relation:

```
armature power ≈ C × D² × L × n
  D and L in m, n in revolutions per minute, power in kW
  C: about 0.2 for small hand-made machines of a few hundred W (example A);
     about 0.4-0.7 for a few kW to a dozen or so kW (example B: 10 ÷ (0.25² × 0.25 × 1000) ≈ 0.64);
     about 1-2 for good factory-made machines

e.g. for a 5 kW machine at 1200 revolutions per minute, with C = 0.5
  D² × L = 5 ÷ (0.5 × 1200) ≈ 0.0083 m³
  with D = L → D ≈ 0.20 m; or D = 0.18 m, L ≈ 0.26 m

Conclusion: the higher the speed, the smaller the machine; double the speed and the armature volume halves
  → so use belts to step up slow prime movers
```

---
## 5. Making it

### 5.1 What is needed

```
Equipment:
  a metal lathe able to turn work over 0.3 m in diameter and about 1 m long (commutator, journals, armature outside diameter, end-cover spigots)
  a drilling machine, files, sheet-cutting tools, a furnace able to reach about 900°C (annealing)
  a winding frame (wooden, hand-turned, with a counter, or keep count with tally marks on paper)
  an oven or drying room (able to hold about 80-110°C)
Materials (example B): about 40 kg of copper (for wire drawing see the Sheet and wire chapter), about 0.5-1 t of iron,
  cotton yarn or silk thread, paper, mica, shellac or linseed-oil varnish, hardwood, graphite or carbon blocks (brushes)
Instruments: galvanometer, voltmeter, ammeter (see the Batteries and electromagnetism chapter)
People: one skilled turner, two or three winders, one founder or smith; about half a year to a year for example B
```

For lathes see [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md); for drawing copper wire see [Sheet and wire – Wire](../05-metallurgy/11-sheet-and-wire.md#4-wire); for iron castings see [Advanced casting – Cast iron](../05-metallurgy/07-advanced-casting.md#7-cast-iron).

### 5.2 The armature core: why laminate

As the armature turns, the iron in it is magnetised alternately one way and the other (a two-pole machine at 1000 revolutions per minute, about 17 times a second). A solid piece of iron has circulating currents (eddy currents) induced in it, heating the core and wasting power. Cut the core into thin laminations insulated from each other, and the eddy currents are broken up.

```
Lamination thickness:
  DC machine armatures (a dozen to several tens of times a second): 0.5-1 mm
  50 Hz AC machines, transformers: 0.35-0.5 mm
  Without thin sheet: wind annealed soft iron wire (about 1 mm in diameter) into a ring or tie it in bundles (Gramme armatures and
  early transformers both used iron-wire cores); the oxide or varnish on the wire is the insulation

Steps (drum armature):
1. Prepare thin iron sheet (for rolling see the Scaling up iron and steel chapter, or salvaged sheet iron, old silicon steel laminations)
2. Make a template from a thick steel plate: outside diameter, slots, centre hole and keyway all accurate to the drawing
3. Mark out each lamination from the template and cut the outside and centre hole; leave the slots to be machined in the whole stack,
   or drill each lamination to the template and file out the slots (with a press, a punch and die is tens of times faster)
4. Anneal (about 800-900°C, slow cooling) to remove the hardening from cutting
5. Insulation between laminations: brush a thin coat of varnish on one side, or stick on thin paper, or heat in air until blue (oxide film)
6. Stack them true on the shaft (or a spider on the shaft), with thick iron end plates, clamped with bolts or nuts
   leave a ventilating duct about 10 mm wide every 50-80 mm or so (separated by spacers)
7. Turn the outside diameter of the whole stack on the lathe; true up the slots with a file or planer and deburr the slot mouths (burrs connect laminations and cut wire insulation)
Test: the stacked core must not move on the shaft; between neighbouring laminations, a cell and galvanometer should show almost no continuity
```

```
Common failures:
✗ Laminations not clamped tight → they work loose in running, vibrate and wear the wire insulation
✗ Burrs at the slot mouths → shorts between laminations, local hot spots in the core; or cut wire causing an earth fault
✗ No annealing → high iron loss; the generator heats up even running light
```

### 5.3 Poles and frame

```
1. Frame: cast in one piece of cast iron (or mild steel plate bent into a cylinder and welded or riveted), with feet and pole seatings
   a cast-iron section must be about twice that of mild steel (see 2.5, 4.4)
2. Poles: forged from wrought iron or mild steel, or built up from thin steel laminations (laminated pole shoes reduce pole-face heating)
   the pole body carries the field coil; the pole face is turned to an arc concentric with the armature
3. Bolt the poles inside the frame and, once fitted, bore out the pole faces together on a lathe or boring machine,
   so that every pole has the same air gap to the armature (differing by no more than about 10%)
4. Anneal all iron parts before assembly
```

### 5.4 Winding rules and laying the coils

The commonest winding for drum armatures is the **lap winding**: the two sides of each coil lie in two slots about one pole pitch apart, and each coil's start and finish go to adjacent commutator segments.

```
Lap winding for two poles, 16 slots, 16 segments (example A):
  coil span = slots ÷ poles = 16 ÷ 2 = 8 slots
    (the first coil lies in slots 1 and 9; a span one slot short (7 slots) shortens the end windings and saves copper)
  double layer: in each slot the top layer holds one side of one coil, the bottom layer one side of another
  connections: the start of coil k goes to segment k, its finish to segment k+1
  → round the whole armature, every coil joins the next end to end, forming a closed ring
  → the two brushes divide this ring into two parallel paths

Laying the coils:
1. Make the coils first: wind each on a wooden former to the span and end shape (11 turns each for example A),
   tie them and wrap them with cotton tape, half-lapped
2. Line the slots with slot insulation (thick paper, varnished cloth; mica is better), projecting a few millimetres at each end
3. Lay the bottom sides in turn, then the top sides, with insulation between layers
4. Drive hardwood or bamboo wedges into the slot mouths to hold the coils down
5. As each coil is laid, check it at once with a cell and galvanometer: continuous, and insulated from the core
6. Solder the leads in order into the slots in the commutator risers (soft solder; brazing for large currents),
   marking every lead before soldering: not one may be connected wrongly
```

```
Consequences of wrong connections:
✗ One coil's start and finish reversed → that coil's EMF opposes the others: lower voltage, sparking at commutation
✗ A coil skipped or left out → open circuit between two segments, arcing there continuously and soon burning out
Test: after laying and soldering, do the bar-to-bar drop test (see 10.2)
```

![16-slot two-pole lap winding, developed view](../../images/lap-winding-16-slot.svg)

*Figure: 16-slot two-pole lap winding: span 8 slots; coil k connects to segments k and k+1*

### 5.5 Insulation and varnishing

**Insulation decides how high a voltage a machine can take and how long it lasts.** Home-made materials reach the historical "class A" insulation: long-term working temperature not above about 90-105°C.

| Material | How obtained | Where used | Notes |
|------|---------|---------|------|
| Cotton- or silk-covered wire | Fine cotton yarn or silk thread wound tightly round the copper wire in one or two layers | Armature and field wire | Must be varnished, or it absorbs damp |
| Paper, pressboard | Papermaking; see [Pottery, glass and papermaking](../07-everyday-living-skills/11-pottery-glass-and-papermaking.md) | Slot insulation, insulation between layers | Dry and varnish before use |
| Shellac varnish | Shellac dissolved in alcohol | Varnishing, sticking mica sheets | Alcohol is flammable |
| Linseed-oil varnish | Boiled linseed oil, oxidised by heating | Varnishing, covering wire | Long drying time |
| Mica | Natural mineral that splits into thin sheets | Between commutator segments, hot places | The best natural insulating material |
| Hardwood, bamboo | Boiled in wax or soaked in oil, then dried | Slot wedges, brush-gear insulation, low-voltage commutators | Cannot take heat |
| Natural rubber | Latex from rubber trees | Lead-out wires | Swells in oil; fears heat |

```
Varnishing and baking:
1. First dry the wound armature and field coils: 80-100°C, a few hours to a day, to drive out moisture
2. While hot, dip in varnish until no more bubbles rise; take out and drain
3. Bake at about 100°C until the varnish is fully hard (shellac a few hours, linseed-oil varnish one to two days)
4. Repeat 2-3 times
5. When cool, measure the insulation resistance (see 10.1)

⚠️ Varnish solvents (alcohol, turpentine) are flammable: no naked flames in the drying room, good ventilation
⚠️ Insulation long overheated becomes brittle and carbonises; control the machine's temperature rise (see 10.4)
```

### 5.6 The commutator

The commutator is the part of the whole machine with the highest machining demands and the most trouble.

```
Construction: a ring of hard copper segments, wedge-shaped (trapezoidal in section), with mica sheets (about 0.5-1 mm) between them,
  clamped at both ends by V-rings, with mica cones between the V-rings and the copper;
  each segment has a slotted riser at one end, where the armature leads are soldered

Steps:
1. Forge or draw hard-drawn copper bar to the wedge section and cut it into equal lengths
2. Split mica sheets of even thickness (or shellac-bonded micanite), a little larger than the segments
3. In a round jig, lay copper segments and mica sheets alternately in a ring and clamp them with a steel band
4. Heat to about 150°C and tighten again (to consolidate the shellac and mica); tighten again when cool
5. Turn the V-grooves at both ends, fit the V-rings, lock with the nut, and remove the steel band
6. Fit it on the shaft and turn the outside; runout must not exceed about 0.05 mm
7. With a small saw blade, scrape the mica between segments to about 1 mm below the copper ("undercutting"); otherwise, as the copper wears,
   the mica stands proud, lifts the brushes and causes sparking
8. Test: every segment insulated from the shaft; no continuity between adjacent segments

Simplified method for low-voltage machines (below 36 V):
  copper segments set in a hub of hardwood boiled in wax and dried, held by copper screws, with gaps between segments
  → only for low-voltage, low-current machines that do not run fast
```

### 5.7 Brushes and brush gear

| Brush | Current density (approx.) | Advantages | Drawbacks |
|------|------------|------|------|
| Copper gauze or laminated copper strip | 15-20 A/cm² | Low resistance; suits low voltage and high current | Wears the commutator; sparks badly |
| Carbon brush | 6-8 A/cm² | Self-lubricating, good commutation, little sparking | About 1 V drop per brush; must be large for high currents |

```
Sources of carbon brushes: carbon rods from old cells, arc-lamp carbons;
  or press coke powder and pitch into blocks and bake above about 1000°C with air excluded (for coking see the Coal and coke chapter),
  then grind to square blocks
Size: in example B each set of brushes carries about 91 A; at 7 A/cm² → about 13 cm²,
  two 25 mm × 25 mm carbon brushes side by side
Brush pressure: about 15-20 kPa, held down by springs, free to slide up and down in the brush holder
Brush rocker: can be turned through an angle round the shaft to find the "neutral position" (see 6.3)
```

### 5.8 Shaft, bearings, banding and balancing

```
1. Shaft: mild steel; for example B about 50 mm in diameter (at the journals); turn the journals, keyway and pulley seat
2. Bearings: bronze or babbitt plain bearings with ring oiling;
   use salvaged rolling bearings if you have them
3. Banding: wind steel or copper wire tightly round the coil ends several times (over insulation),
   so that centrifugal force cannot throw the coils out
4. Balancing: roll the whole rotor on two level knife edges; when it stops, the heaviest side is always at the bottom;
   add a counterweight opposite (or drill a little iron off the heavy side) until it no longer rolls from any position
5. Overspeed test: before first energising, run the rotor light, behind guards, to about 1.2 times rated speed
   for a few minutes, then stop and check whether the banding, wedges or commutator have worked loose
   ⚠️ During the test stand outside the plane of rotation of the rotor, behind a strong guard
```

---

## 6. Matching the prime mover, and running

### 6.1 Speed: stepping up with belts

Generators must run fast, water wheels and steam engines run slowly; belts or gears step up the speed in between.

```
Belt drive: driver diameter × driver speed = driven diameter × driven speed
  belt speed about 10-25 m/s; one stage should not step up by more than about 1:5-1:6

Example 1: a steam engine at 100 revolutions per minute, with a 2.0 m flywheel as the pulley,
  and a 0.2 m pulley on the generator → the generator runs at 1000 revolutions per minute
  belt speed = 3.14 × 2.0 × 100 ÷ 60 ≈ 10.5 m/s ✓

Example 2: an overshot water wheel at 6 revolutions per minute (see the Water wheels and windmills chapter) to drive example A at 1500 revolutions per minute: a total step-up of 250
  stage 1: a large gear on the wheel shaft drives a pinion, 1:8 → 48 revolutions per minute
  stage 2: belt 1:5.5 → about 264 revolutions per minute
  stage 3: belt 1:5.7 → about 1500 revolutions per minute
  → three stages, each losing about 3-5% of the power, and each needing a guard
  Alternatively: use a horizontal water wheel or turbine running much faster, saving a stage or two
```

For water wheels and transmission see [Water wheels, windmills and early mechanisation](01-water-wheels-windmills-and-early-mechanisation.md); for belts and lineshafts see [Applications of steam power](07-applications-of-steam-power.md).

![Flywheel driving a generator by belt](../../images/flywheel-belt-generator.svg)

*Figure: A 2.0 m flywheel at 100 revolutions per minute drives, by belt, a generator with a 0.2 m pulley at 1000 revolutions per minute*

### 6.2 Power and speed regulation

```
Prime-mover power ≥ generator output ÷ generator efficiency ÷ transmission efficiency, plus about 20% margin
  e.g. example B: 10 kW output, efficiency 85%, transmission 95%
    → 10 ÷ 0.85 ÷ 0.95 ≈ 12.4 kW; with the margin → about 15 kW

Speed regulation:
  generator voltage varies with speed (proportionally with separate excitation, more strongly with shunt)
  → the prime mover must have a governor: a centrifugal governor on a steam engine (see the Steam engine principles and construction chapter),
    a sluice on a water wheel (which a centrifugal governor can work)
  → when the load is suddenly thrown off, the prime mover overspeeds, the voltage surges, and lamps burn out in batches
✓ A storage battery on the network acts as a "buffer", keeping the voltage steady
```

### 6.3 Building up, regulating voltage and finding the neutral position

```
Building up (shunt):
1. Open the load switch; set the field rheostat to minimum resistance
2. Bring the prime mover slowly up to rated speed
3. Watch the voltmeter: it should rise to about rated voltage within half a minute
4. Adjust the voltage to the rated value with the field rheostat, then close the load switch
5. If the voltage will not build up: stop, pass current through the field coils from a storage battery in the right direction for a few seconds (restoring residual magnetism),
   or swap the two field-coil connections (see the fault table in section 11)

Finding the brush neutral position:
  at no load, turn the brush rocker: the position of highest voltage and least sparking is the neutral position
  under load, the armature current distorts the field ("armature reaction");
  on a generator the brushes are moved slightly forward in the direction of rotation until there is least sparking at full load
  → mark the brush rocker and record the no-load and full-load positions
```

### 6.4 Reverse-current protection and parallel running

```
When charging a storage battery, as soon as the generator voltage falls below the battery's (the prime mover slows or stops),
the battery discharges into the generator and turns it as a motor.

Reverse-current cut-out (opens automatically):
  an electromagnet works a pair of contacts; the electromagnet has two windings:
  - voltage coil (fine wire, many turns, across the generator): pulls in when the generator is about 1-2 V above the battery
  - current coil (thick wire, a few turns, in series with the charging circuit): forward current helps it hold in;
    reverse current cancels the pull → the contacts spring open
  Example A: the voltage coil pulls in at about 30 V; reverse current over about 1 A opens it
Without one: at the very least someone must watch the ammeter and pull the switch the moment the current reverses

Two DC generators in parallel:
✓ only shunt machines (or compound machines with an equaliser) can be paralleled
✓ bring the incoming machine to the same voltage and polarity as the busbars before closing its switch
✓ share the load with the field rheostats: the machine with more field takes more load
```

### 6.5 Operating rules

```
Before starting:
  - [ ] Guards fitted; no people or clutter round the machine
  - [ ] Bearings oiled; oil rings turn
  - [ ] Brushes slide freely in the holders, pressure right
  - [ ] Load switch open
While running (patrol once an hour):
  - [ ] Voltage and current within rated values
  - [ ] Test bearings and frame with the back of the hand: you can keep your hand there (below about 60°C): normal
  - [ ] No ring of sparks round the commutator, no smell of burning
Stopping:
  load off first → field to minimum → stop the prime mover → open the field (through the discharge resistance)
⚠️ Do not wipe the commutator or adjust brushes while running; if you must, use tools with insulated handles, one hand only,
   standing on a dry board
```

---

## 7. The DC motor

### 7.1 The same machine, used the other way round

Feed current to a DC generator and it turns: that is a DC motor. A conductor carrying current in a magnetic field feels a force; the commutator keeps that force pushing the armature round the same way.

```
Once the motor turns, the armature conductors also cut lines of force, producing an EMF opposing the applied voltage (back EMF):
  E(back) = Φ × Z × n ÷ 60 (two poles, lap winding: the same formula as for the generator)
  armature current I = (U − E(back)) ÷ armature resistance

Speed: n = 60 × (U − I × R(armature)) ÷ (Φ × Z)
  → the higher the voltage, the faster; the weaker the field, the faster (!)
Torque: T = Φ × Z × I ÷ (2π) (N·m, two poles, lap winding)
  → or calculate it as T = power ÷ ω
```

### 7.2 Starting: always put in a starting resistance

```
When the motor is first switched on it is not yet turning: the back EMF is zero and the current is limited only by the armature resistance.

Example: the example B machine used as a motor, armature resistance about 0.07 Ω, on 110 V:
  current at the instant of starting = 110 ÷ 0.07 ≈ 1570 A, about 17 times rated current
  → fuses blow, the commutator is burnt, the drive takes a shock

Starting resistance: limit starting current to about 1.5-2 times rated current
  total resistance = 110 ÷ (1.5 × 91) ≈ 0.8 Ω → put in about 0.73 Ω
  make it in several steps (resistances of iron wire or cast-iron grids), cut out step by step as the speed rises
  starting takes a few seconds to a dozen or so seconds; the resistance gets hot and cannot carry current for long

Starting (shunt motor):
1. Starting resistance at the highest step, field rheostat at minimum resistance (strongest field)
2. Close the switch: the field is energised first (the starter must make sure the field is energised before the armature)
3. As the speed rises, cut out the starting resistance step by step
4. At rated speed, all the starting resistance is cut out
```

### 7.3 Types and uses

| Type | Characteristics | Suits | ⚠️ Danger |
|------|------|------|--------|
| Shunt | Speed nearly constant as load changes | Machine tools, lineshafts, pumps, fans | Field broken while running → speed shoots up: runaway |
| Series | Very large starting torque; the lighter the load, the faster | Cranes, trams, winches | **Runs away with no load**: never start it unloaded, never drive a load by belt (the belt can come off); use gears or direct coupling |
| Compound | Between the two | Presses, rolling mills and other machines with fluctuating loads | — |
| Permanent magnet | Small power, simplest construction | Toys, instruments, small fans | — |

```
Preventing runaway:
✓ Shunt-motor starters have "no-field release": if the field current disappears, the starter's electromagnet releases
  and the armature is disconnected automatically
✓ The load of a series motor is connected directly to the shaft
✓ Every motor has a fuse (see the Power systems and applications chapter)
```

### 7.4 Speed control and reversing

```
Speed control:
  - more field resistance (weaker field) → higher speed, generally no more than about 1.5 times rated speed
  - resistance in series with the armature → lower speed, but the resistance heats up and wastes power
Reversing: swap the two armature connections, or swap the two field connections (only one of them)
  swap both → same direction
⚠️ Stop completely before changing the connections to reverse
```

### 7.5 Example: a 1 kW machine-tool motor

The 10 kW station in the overview "drives ten 1 kW machine tools". How large a motor does each machine tool need?

```
Output 1 kW (machine spindle), 1000 revolutions per minute, on 110 V, efficiency about 80%
  input power = 1000 ÷ 0.8 = 1250 W → current about 11.4 A
  torque = 1000 ÷ (2 × 3.14 × 1000 ÷ 60) ≈ 9.5 N·m
  armature size (by the empirical relation of 4.5, C about 0.3 for a small machine):
    D² × L ≈ 1 ÷ (0.3 × 1000) ≈ 0.0033 m³ → D ≈ L ≈ 0.15 m
  armature resistance about 0.5-0.8 Ω → without resistance, starting current about 140-220 A
  → every one needs a starter

Ten starting at once would drag the station down:
  → rule: start them one at a time; large motors first
```

A factory used to have a single steam engine driving every machine through lineshafts and belts; with motors, each machine can be started and stopped on its own, and the workshop is no longer full of belts: one of the ways the second industrial revolution changed the factory.

---

## 8. Alternators, transformers and induction motors

### 8.1 Why AC

```
The problem with DC: its voltage cannot conveniently be raised or lowered
  → send 110 V a few hundred metres and the drop and losses in the wires are large (for calculations see the Power systems and applications chapter)
  → electricity can only be used near the station

AC + transformers: raise the voltage to several thousand volts at the station for sending out, and lower it again at the user
  for the same power, ten times the voltage means a tenth of the current and a hundredth of the loss in the wires
Recommendation: use DC within about 1 km; go to AC only for greater distances
```

### 8.2 The alternator

```
It is more convenient to build it the other way round from a DC machine:
  the rotor carries the poles (electromagnets), fed with DC excitation through slip rings (two complete copper rings)
  the stator carries the armature coils, laid in the slots of the stator core and led out directly, with no commutator
  → the high current and high voltage are all on the stationary part, making insulation and leads much easier
Excitation: from a small DC generator on the same shaft (an exciter), or from a storage battery

Frequency: f = pairs of poles × revolutions per minute ÷ 60
  to use salvaged appliances directly, make it 50 Hz
  driven directly by a water wheel or slow steam engine: many poles
    e.g. 300 revolutions per minute for 50 Hz → 20 poles (10 pairs), a large rotor diameter
  belt stepped up to 1000 revolutions per minute → 6 poles; 1500 revolutions per minute → 4 poles

RMS EMF: E = 4.44 × f × N × Φ (N: series turns per phase)
```

⚠️ Without a governor an alternator has no steady frequency or voltage; alternators in parallel must first be "synchronised" (same frequency, voltage and phase), or huge surge currents result: the first station uses only one alternator.

### 8.3 The transformer

```
Principle: two coils wound on the same closed iron core
  U₁ ÷ U₂ = N₁ ÷ N₂; I₁ ÷ I₂ = N₂ ÷ N₁
  works only on AC; the core must be laminated or made of iron wire (see 5.2)

Turns per volt = 1 ÷ (4.44 × f × core section × B)
  B: about 1.2-1.5 T for silicon steel; about 0.8-1.0 T for home-made soft iron sheet or wire (keep it low so that iron losses stay small)
Empirical core section (cm²): about 1.1 × √(power in VA) (50 Hz)
```

```
Example: a 2 kVA, 50 Hz transformer raising 110 V to 440 V to send about 1 km
1. Core section ≈ 1.1 × √2000 ≈ 49 cm² → 7 cm × 7 cm (home-made soft iron sheet)
2. Turns per volt = 1 ÷ (4.44 × 50 × 0.0049 × 1.0) ≈ 0.92
3. Primary (110 V): about 101 turns; secondary (440 V): about 404 turns,
   plus about 5% to make up the drop → about 425 turns
4. Currents: primary 2000 ÷ 110 ≈ 18 A, secondary 2000 ÷ 440 ≈ 4.5 A
   at about 4 A/mm²: primary about 4.5 mm² (about 2.4 mm in diameter), secondary about 1.1 mm² (about 1.2 mm in diameter)
5. The insulation between primary and secondary, and between coils and core, must withstand several times the secondary voltage indefinitely,
   and pass a withstand test (see 10.1)
6. At the user, an identical transformer connected the other way round brings it back down to 110 V
```

```
⚠️ A transformer can turn a safe low voltage into a deadly high one. Nearly every accident with home-made transformers
   comes from "thinking it was the low-voltage side".
✓ Wrap and cover every lead and terminal of the high-voltage coil; earth the case and core
✓ Energise the low-voltage side first, then measure the high-voltage side, to confirm the turns ratio is right
✗ Never use a salvaged microwave-oven transformer as it is: its secondary is about 2000 V, enough to kill instantly
```

![Single-phase transformer](../../images/single-phase-transformer.svg)

*Figure: 2 kVA single-phase transformer: primary 110 V about 101 turns, secondary 440 V about 425 turns*

### 8.4 The induction motor (principle only)

```
Three-phase AC fed to three sets of coils on the stator, 120° apart, produces a rotating magnetic field;
the rotor is a ring of copper or aluminium bars shorted together at both ends (like a squirrel cage); the rotating field induces currents in the bars
and the rotor is dragged round, a little slower than the field (about 3-6% slower at full load)
  synchronous speed = 60 × f ÷ pairs of poles (1500 revolutions per minute at 50 Hz with 4 poles)

Advantages: no commutator, no brushes, almost no maintenance: the workhorse of modern industry
Prerequisites: a three-phase AC network, accurate laminations and a small air gap (about 0.3-0.5 mm)
→ very hard to make yourself; salvage existing induction motors first, and use them once your own network is three-phase AC
```

---

## 9. Salvaging and adapting existing machines

While materials from the ruins are still plentiful, this section matters more than everything before it.

| Source | What it can do | Key points |
|------|---------|------|
| Car alternator | Charge 12 V (or 24 V) storage batteries | Rectifier and regulator inside; charging starts only above about 1500-2000 revolutions per minute, maximum about 6000; the field needs the battery first; wire it as in the car |
| Permanent-magnet DC motors (treadmills, power tools, electric vehicles, wipers) | Driven backwards as generators | Voltage proportional to speed; add a diode to stop the battery feeding back |
| Motors from washing machines, fans, pumps | Use as motors | 220 V single-phase; needs an AC supply |
| Three-phase induction motors | Use as motors; with capacitors, as generators | As generators their voltage and frequency are unsteady: suitable only for electric heating and lamps |
| Old transformers | Strip the cores (silicon steel) and enamelled wire | Silicon steel and enamelled wire are the most precious materials; rewinding beats making your own by far |
| Scrap motor windings | Enamelled wire | Remove carefully; do not burn it off (that ruins the enamel and makes toxic fumes) |

```
✓ First test salvaged machines for insulation (see 10.1), free-turning bearings and continuity of the coils
✓ Derust rusted cores and paint them; dry damp coils before use
⚠️ Capacitors beside large motors and transformers may still be charged: first short their terminals with a wire on an insulated handle to discharge them
⚠️ The insulating oil of old transformers may be toxic (PCBs): do not touch it, do not burn it
```

For adapting salvaged generators to charge storage batteries see [Electrical engineering and electronics – Realistic small-scale generation](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md#33-small-scale-generation-that-is-realistic).

---

## 10. Testing

### 10.1 Insulation resistance and withstand

```
Insulation resistance: the resistance between a coil and the core (frame)
  required: at least about 1000 Ω per volt of working voltage, and not less than about 0.5 MΩ
  method: a battery (a few tens to one or two hundred volts, not above the machine's rated voltage)
    in series with a galvanometer, one end to the coil and one to the frame; estimate by comparing the deflection with known resistances
    (for galvanometers and resistance standards see the Batteries and electromagnetism chapter)
  too low → damp (dry before testing again) or damaged insulation

Withstand test (only for your own machines rated above 36 V):
  with a transformer, apply about twice rated voltage plus about 500 V between coil and core for 1 minute;
  no breakdown passes
  ⚠️ The withstand test is itself high-voltage work: done only by trained people, with the area fenced off,
     one person operating and one watching, discharging afterwards
```

### 10.2 Coils and commutator

```
Bar-to-bar drop test (finding breaks, shorts and reversed coils in the armature):
  pass DC of about 1/10 of rated current between the brushes (from a storage battery)
  measure with a millivoltmeter (or a galvanometer with a shunt) the voltage between each pair of adjacent segments in turn
  normal: every pair reads about the same
  one reading particularly high → that coil broken or a dry joint
  one reading near zero → shorted turns in the coil, or the two segments shorted
  reading reversed → that coil is connected the wrong way round

Field coils: measure the resistance of each coil; the poles should differ by no more than about 5%;
  with current on, check pole polarity with a small compass: adjacent poles of a two-pole machine must be one N and one S
```

### 10.3 No-load and load tests

```
No-load characteristic: at rated speed, vary the field current step by step and record the voltage
  → plot it as a curve: nearly straight at first, then bending over (the iron beginning to saturate)
  → rated voltage should be near where the curve starts to bend; if it is far along the flat part, the iron section is too small

Load test:
  load: banks of lamps, or a "water resistance" (two iron plates in a tub of salt water; vary the depth to vary the resistance)
  ⚠️ A water resistance heats up, steams and gives off a little gas: put it outdoors, and do not touch the water or tub while live
  record voltage and current and work out the output power;
  measure the prime-mover input with a brake test (see the method in the Steam engine principles and construction chapter)
  efficiency = output ÷ input
```

### 10.4 Temperature rise

```
Run at full load continuously for several hours, measuring every half hour:
  - the temperature of the armature, field coils, commutator and bearings
  - coil temperature can also be estimated from resistance: copper's resistance rises about 0.4% per 1°C
    e.g. 15 Ω cold, 18 Ω after full load → 20% higher, i.e. about 50°C hotter
  home-made class A insulation: coil temperature not above about 90°C, i.e. not more than about 50-60°C above room temperature
```

---

## 11. Troubleshooting

| Symptom | Possible causes | Remedy |
|------|---------|------|
| Shunt generator will not build up | No residual magnetism; field coils reversed; speed too low; field rheostat resistance too high; brushes not making contact | Restore residual magnetism by passing current through the field from a storage battery; swap the field connections; raise the speed; turn down the rheostat; check the brushes |
| Normal at no load, voltage falls badly under load | Load too large; brushes off neutral; some armature coils shorted; speed falling with load | Reduce the load; adjust the brushes; do the bar-to-bar drop test; check the prime mover's governor |
| Ring of sparks round the commutator | Brushes wrongly set; commutator out of round or mica proud; too little brush pressure; overload | Find neutral; true up the commutator, undercut the mica; adjust brush pressure; reduce the load |
| A few segments blackened and arcing | Broken coil or open joint there | Find it with the bar-to-bar drop test and resolder |
| Armature hot in one place | Shorted turns; shorted laminations (burrs) | Find the shorted coil and rewind it; repair the core |
| Whole machine heats up running light | Core not laminated or not annealed; uneven air gap | Remake the core; adjust the poles |
| Vibration, loud noise | Rotor out of balance; worn bearings; loose holding-down bolts; belt joint | Rebalance; replace bearing shells; tighten |
| Frame live (test pen lights, or a tingle) | Coil earthed (damaged insulation) | Stop at once, test the insulation to find the earth fault; the frame must be earthed |
| Motor will not turn | No supply; starting resistance open-circuit; brushes not making contact; load jammed | Check each in turn |
| Motor runs faster and faster | Field broken (shunt); series motor unloaded | **Cut the power at once** |
| Storage battery will not take charge | Generator voltage low; reverse-current cut-out not pulling in; polarity reversed | Raise speed or field; adjust the cut-out; check polarity |

---

## 12. Difficulty and risk

| Item | Difficulty | Risk | Main risks |
|------|------|------|---------|
| Salvaged car alternator charging batteries | ⭐ | ☠️ | Being caught in the belt, battery short circuits and hydrogen |
| Faraday disc, hand-turned magneto (teaching) | ⭐⭐ | ☠️ | Almost none |
| Steel permanent magnets | ⭐⭐ | ☠️ | Burns from hardening, large magnetising current |
| Example A: 32 V separately excited generator | ⭐⭐⭐ | ☠️☠️ | Being caught in rotating parts; voltage above 36 V when overspeeding |
| Example B: 110 V, 10 kW shunt generator | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Deadly voltage, high voltage when the field is opened, flying apart at overspeed |
| DC motors and starters | ⭐⭐⭐ | ☠️☠️☠️ | Starting surges, runaway |
| Alternators, transformers | ⭐⭐⭐⭐ | ☠️☠️☠️☠️☠️ | High voltage after stepping up |
| Induction motors (home-made) | ⭐⭐⭐⭐⭐ | ☠️☠️☠️ | High precision needed; generally salvage them |

---

## 13. Checklists

### Before starting work

- [ ] Confirmed there are no generators, motors, enamelled wire or silicon steel laminations to salvage
- [ ] Read the Batteries and electromagnetism chapter; have a galvanometer, voltmeter and ammeter
- [ ] A lathe able to machine the commutator and shaft
- [ ] Enough copper wire and insulating material (about 5 kg of copper for example A, about 40 kg for example B)
- [ ] Prime-mover power at least about 1.3-1.5 times the generator output, with a governor

### During construction

- [ ] All core parts annealed; armature laminations insulated from each other, clamped tight, free of burrs
- [ ] Each coil tested for continuity and insulation to earth as soon as it is laid
- [ ] Leads marked before connecting to the commutator; bar-to-bar drop test done after soldering
- [ ] Varnished and baked; insulation resistance acceptable
- [ ] Rotor balanced, banding secure, overspeed test at about 1.2 times speed done

### Before first energising

- [ ] Guards fitted; people outside the plane of rotation during trial runs
- [ ] Fuses, switches, voltmeter and ammeter all connected
- [ ] Discharge resistance across the field coils; starting resistance and no-field release on motors
- [ ] Reverse-current cut-out in the charging circuit
- [ ] Machines above 36 V: electrical safety part of the Power systems and applications chapter read, frame earthed,
      someone watching, electric shock first aid and CPR known

---

## Related chapters

- ⏮️ [Batteries and electromagnetism](09-batteries-and-electromagnetism.md) - cells, electromagnetic experiments, home-made instruments, wire and insulation
- ⏭️ [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md) - distribution, voltage drop, fuses and earthing, electric light, electrolysis, electrical safety
- 🔗 [Overview and roadmap](00-overview-and-roadmap.md) - the 10 kW station example and the graduation standard of stage six
- 🔗 [Water wheels, windmills and early mechanisation](01-water-wheels-windmills-and-early-mechanisation.md) - water power to drive generators
- 🔗 [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md) - turning commutators, journals and end covers
- 🔗 [Steam engine principles and construction](05-steam-engine-principles-and-construction.md) - governors and brake tests
- 🔗 [Applications of steam power](07-applications-of-steam-power.md) - lineshafts, belts and pulley calculations
- 🔗 [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) - the principles of generators, motors and transformers
- 🔗 [Sheet and wire](../05-metallurgy/11-sheet-and-wire.md) - drawing copper wire and electric wire
- 🔗 [Rebuilding measurement standards – Electrical](../08-basic-science/09-rebuilding-measurement-standards.md#72-electricity) - where the volt, ampere and ohm come from
- 🔗 [Acute symptoms – Electric shock injuries](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries) - first aid for electric shock

---

**Remember: the generator and the motor are the same machine; the stronger the magnets, the faster it turns and the more wire it has, the higher the voltage. Salvage first, then practise on a small machine below 36 V; once the commutator, insulation and safety rules are all up to standard, build the 110 V generator that can light a village.**
