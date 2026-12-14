# Boilers and High-Pressure Steam

> **A steam engine's strength comes from its boiler, and so does its danger. When a boiler full of hot water bursts, it releases as much energy as several kilograms of explosive. Safety valves, water gauges, adequate wall thickness, hydrostatic tests and strict operating rules: every one of them is required**

## ⚠️ Safety first

**Boiler explosions are among the deadliest accidents in industrial history.** In the decades when steam power spread in the 19th century, boiler explosions happened almost daily. One explosion often killed several to several dozen people; one ship's boiler explosion killed more than a thousand.

- 💥 **Explosion**: when a boiler ruptures, the water inside, above 100°C, boils instantly. The whole boiler can fly off like a shell, fragments travel hundreds of metres, and a brick boiler house can be blown away entirely
- ♨️ **Steam scalds**: high-pressure steam is almost invisible as it leaves a leak (it only turns into white mist some distance from the opening) and can cause deep scalds in an instant; a bursting gauge glass also sprays steam and boiling water
- ☠️ **Carbon monoxide**: coal-fired furnaces, leaking flues and poorly ventilated boiler houses can poison people
- 🔥 **Fire and ash**: hot ash and clinker raked out during cleaning can burn people and set fire to things nearby
- 🚪 **Entering a boiler**: the inside of a boiler is a confined space. Lack of oxygen, leftover steam, and blowdown water from another boiler flowing back have all scalded or suffocated people doing repairs
- ⚙️ Feed pumps and the moving parts of the engine can catch clothing and hands

**This chapter is only for a civilisation-collapse scenario with no suitable existing equipment.** Look for existing boilers first: factories, hospitals, schools, laundries, food plants and old locomotives all have boilers with nameplates. A nameplate means a known design pressure, which is far safer than building your own. In modern society, boilers must be made, repaired and operated only by qualified organisations and certified people, and inspected regularly by an inspection body. **If anyone is scalded or injured by an explosion, call 120 immediately.**

For first aid see [Wound care – Scalds and burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#scalds-and-burns) and [Home and traffic accidents – Carbon monoxide poisoning](../01-first-aid-and-family-health/07-home-and-traffic-accidents.md#carbon-monoxide-poisoning). For the principles see [Thermodynamics and power machinery – Why boilers are so dangerous](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#22-why-boilers-are-so-dangerous). This chapter goes as far as being able to build a boiler and use it safely.

---

## 1. Why boiler explosions kill

### 1.1 The energy is stored in the hot water

Many people think a boiler is dangerous because of the pressure of the "steam" inside. In fact steam is only a small part. **What is really frightening is the large mass of water above 100°C.**

```
In a closed boiler, the boiling point of water rises with pressure (see the table below).
At 0.7 MPa gauge, the water is at about 170°C, 70°C above its boiling point at atmospheric pressure.

If the boiler tears open, the pressure drops to atmospheric within milliseconds:
  → the 170°C water is now "superheated" by 70°C, and about 12% of it flashes to steam at once
  → steam occupies about 1700 times the volume of water and expands instantly
  → the expansion tears the boiler open and throws the fragments, or the whole boiler

Example: a medium boiler holding 1 m³ of water at 0.7 MPa gauge (about 170°C)
  each kilogram of water can do about 26 kJ of work as it flashes and expands
  1 m³ of water is about 900 kg → total energy about 900 × 26 kJ ≈ 23 MJ
  → about the same as 5 kg of explosive,
     or a 1 t car hitting you at about 210 m/s (about 770 km/h)
```

| Gauge pressure (MPa) | Water temperature (°C, approx.) | Energy released per cubic metre of hot water (approx.) | Notes |
|-----------|-------------|--------------------------|------|
| 0 (open) | 100 | 0 | An open pot cannot explode |
| 0.05 | 111 | 0.8 MJ | Low-pressure boilers of Watt's time |
| 0.1 | 120 | 2.3 MJ | |
| 0.3 | 144 | 9.6 MJ | Early high-pressure engines |
| 0.5 | 159 | 17 MJ | Usual pressure of Cornish boilers |
| 0.7 | 170 | 24 MJ | Usual pressure of Lancashire boilers |
| 1.0 | 184 | 33 MJ | Late-19th-century locomotive boilers |
| 1.5 | 201 | 45 MJ | |

```
Key facts from the table:

✓ Raising the pressure from 0.05 MPa to 0.5 MPa (10 times) increases the explosion energy about 20 times
  → a low-pressure boiler failure is a "scald"; a high-pressure boiler failure is a "bomb"
✓ The energy is proportional to the amount of water: at the same pressure, a boiler holding more water is more dangerous
  → a water-tube boiler holds little water; one burst tube is far less serious than the shell of a fire-tube boiler bursting
✓ For comparison:
  1 m³ of saturated steam at 0.7 MPa (about 4 kg)     → about 1.5 MJ
  1 m³ of compressed air at 0.7 MPa                   → about 0.9 MJ
  1 m³ of cold water at 1.05 MPa (as in a hydrostatic test) → about 0.00025 MJ (250 J)
  → cold water is almost incompressible; it stores only about one hundred-thousandth of the energy of hot water
  → this is why pressure tests must use cold water, never compressed air or steam (see section 9)
```

![Energy stored in a boiler: per cubic metre of hot water about 0.8 MJ at 0.05 MPa, about 9.6 MJ at 0.3 MPa and about 24 MJ at 0.7 MPa; for the same 1 m³, cold test water about 0.00025 MJ, compressed air about 0.9 MJ, saturated steam about 1.5 MJ and hot water about 24 MJ](../../images/boiler-stored-energy.svg)

*Figure: The danger comes from the hot water in the boiler; pressure tests must use cold water*

### 1.2 How boilers explode

Of the thousands of boiler explosions investigated in history, almost all fall into these categories:

| Cause | How it happens | Historical share | Prevention |
|------|---------|-------------|-----------|
| Low water | The water level falls below the heated surface; the plate is heated to dull red, its strength drops to well under half of its cold strength, and the pressure bulges and tears it. If cold water is then fed in, it hits the red-hot plate and flashes violently, and the pressure jumps | The largest category | Two water-level indicators, two feed devices, a fusible plug, someone in attendance |
| Overpressure | Safety valve jammed, weighted down or tied shut, or too small to discharge the steam | Many, and often deliberate | At least two safety valves, locked against tampering, tested regularly |
| Corrosion and thinning | Grooves and pits corroded into the shell and next to riveted seams thin the wall until it can no longer hold the original pressure | Many, and hidden | Feed-water treatment, regular internal inspection, thickness measurement, reduced pressure |
| Scale overheating | Scale insulates the plate, which overheats locally, bulges and cracks | Common | Softened feed water, blowdown, regular descaling |
| Design and manufacturing faults | Plate too thin, seams too weak, unstayed flat plates, cast iron used for pressure parts, laminations in the material | Many in the early days | Calculate as in section 6, test the material, hydrostatic test |
| Collapsed furnace tube | The internal furnace tube is under external pressure; if too long and thin it collapses suddenly, and steam and boiling water rush into the furnace | Common in Cornish and Lancashire boilers | Strengthen the furnace tube in sections (see 6.6) |

```
⚠️ Most explosions are not "accidents"; the warning signs were there beforehand:
   a safety valve that had been tampered with, a blocked water gauge nobody dealt with,
   a boiler that had leaked for a long time without repair,
   an old boiler still run at its original pressure long after it should have been derated,
   the operator leaving their post to do something else.
```

### 1.3 Lessons from history

| Date | Event | Lesson |
|------|------|------|
| 1803 | Greenwich, England: the boiler of a high-pressure pumping engine designed by Trevithick exploded, killing 4. The operator had gone off to catch eels and left a boy in charge; the boy, annoyed by the leaking safety valve, weighted it shut | Trevithick afterwards fitted two safety valves, one locked out of the operator's reach, and added a fusible plug |
| 1830s–1850s | Frequent boiler explosions on American river steamboats; captains held down safety valves to race | Led to the first American steamboat boiler inspection laws |
| 1854 | Manchester mill owners founded a steam users' association whose engineers inspected members' boilers regularly | Regular inspection greatly reduced explosions among inspected boilers and grew into the boiler insurance and inspection system |
| 1865 | The boiler of the *Sultana* exploded on the Mississippi, killing more than 1100 people, one of the worst shipwrecks in US history. A recent boiler leak had been hastily patched with a plate thinner than the original; the ship was badly overloaded | A repair must restore the original strength and be pressure-tested afterwards; never run a defective boiler to keep to a schedule |
| 1905 | A boiler explosion at a shoe factory in Brockton, USA, brought down the building and started a fire, killing 58 | Led to unified boiler design and construction codes (the later American boiler code) |
| Late 19th–early 20th century | The USA averaged several hundred boiler explosions a year until unified codes and compulsory inspection became widespread | Technology alone is not enough; you need a system: codes, inspection, certified operators |

```
The verdict of history is clear:
boiler safety rests on four things; miss one and people die
  1. Design by formula, with an adequate safety factor
  2. Fit every safety fitting, and let no one tamper with them
  3. Hydrostatic test after building and after repair; open and inspect every year
  4. Trained people operating by the rules, with someone always in attendance
```

---

## 2. From low pressure to high pressure: the historical route and short cuts

### 2.1 Pressure and prerequisites at each stage

| Stage | Typical boiler | Working pressure (gauge) | Engine it serves | Prerequisites |
|------|---------|----------------|-------------|-----------|
| 0 | Open pan, still | 0 | None | Pottery, copper pans |
| 1 | Haystack (dome) boiler | A few kPa | Newcomen atmospheric engine | Copper or wrought-iron plate, riveting; pressure so low that even a lead-sheet top works |
| 2 | Wagon boiler | About 0.03–0.05 MPa | Watt engine (with condenser) | Wrought-iron plate, riveting, a simple safety valve |
| 3 | Vertical boiler, Cornish boiler | About 0.2–0.4 MPa | Trevithick high-pressure engine, Cornish pumping engine | Rolled wrought-iron plate, drilling, hot riveting, caulking, pressure gauge, hydrostatic test |
| 4 | Lancashire and locomotive fire-tube boilers | About 0.5–1.0 MPa | Compound engines, locomotives | Large quantities of uniform plate, stays, tube plates, tube expanding, injectors, feed-water treatment |
| 5 | Water-tube boiler | Above 1.0 MPa | Triple-expansion marine engines, steam turbines | Seamless or welded steel tube, precision valves, reliable feed-water treatment |

```
✓ Each stage up multiplies the explosion energy several times, and the demands on materials, workmanship and management double with it
✓ Historically it took about 130 years to go from stage 1 to stage 4 (1712 to the 1840s);
  with earlier knowledge, a small community dedicated to it can do it much faster, but every stage must be done properly
```

### 2.2 What to build first

```
Recommended route:

Step 1: practise on things that hold no pressure
  Build an open steam pan and do the condensing experiment (see the steam engine chapter, 05-steam-engine-principles-and-construction.md)
  Practise riveting and caulking until a vessel filled with water does not leak overnight

Step 2: low-pressure boiler + atmospheric or condensing engine, at no more than 0.05 MPa
  → little explosion energy; mistakes mostly mean steam leaks and scalds, not explosions
  → learn to read the water level, fire, feed, blow down and maintain, and train the first firemen

Step 3: vertical cross-tube boiler, 0.2–0.3 MPa
  → simple, small and holding little water: suitable as the first "high-pressure" boiler
  → learn hydrostatic testing, setting safety valves and making pressure gauges

Step 4: Cornish or Lancashire boiler, 0.4–0.7 MPa
  → requires the ability to roll large wrought-iron or steel plates (see 04-scaling-up-iron-and-steel.md)
  → this is the mainstay of factory power

Do not attempt yet: water-tube boilers and anything above 1 MPa
  → they need seamless tube, proper steel and reliable water treatment; mistakes are extremely costly
```

Short cuts you can take:

- **Use salvaged boilers directly**: as long as there is a nameplate giving the design pressure, use the boiler after it passes inspection, at the nameplate pressure or lower. This is the best short cut. For one without a nameplate, measure the thickness, calculate the pressure and do a hydrostatic test as in section 9, and err on the side of low pressure
- **Use salvaged steel plate and tube directly**: salvaged structural steel plate and seamless steel tube (heating pipe, oil and gas pipe) are stronger and more uniform than home-made wrought iron, but test them first (see 5.2)
- **Do not use**: salvaged LPG cylinders, compressor air receivers or water-heater tanks as boilers. They are not designed to be fired, internal corrosion cannot be seen, and they have no water gauge or manhole

### 2.3 People, equipment and time

| Item | Vertical boiler (0.3 MPa, diameter about 0.8 m) | Cornish boiler (0.5 MPa, diameter about 1.5 m, length about 6 m) |
|------|-------------------------------|------------------------------------------|
| Plate | 6–8 mm plate, about 0.5–0.8 t | 10–13 mm plate, about 6–8 t |
| Key equipment | Drilling machine, plate bending (hot bending on a former is possible), forge | Rolling mill for plate, plate-bending rolls, large drilling machine, lifting frame |
| Riveting gang | 4–5 people (heating, passing, holding up, two strikers) | 2–3 riveting gangs plus helpers |
| Number of rivets | Several hundred | Several thousand |
| Time | About 1–2 months once skilled | About 3–6 months |
| Ancillaries | Safety valves, water gauge, pressure gauge, feed pump | As left, plus manhole, blowdown valve, brick setting and flues, chimney |

---

## 3. Types of boiler

### 3.1 Wagon boiler

```
Shape: like a covered wagon, the bottom arched upwards and the top a half-round arch
Era: Watt's time (1770s–1800s)
Pressure: about 0.03–0.05 MPa; any higher and it bulges out of shape
Firing: the fire burns under the boiler, and the flue gas then goes once round the outside of the shell through a brick flue

Advantages: simple; can be made from riveted wrought-iron plate
Disadvantages: many flat and concave surfaces, so it withstands pressure badly; small heating surface, low efficiency
→ only suitable for low-pressure condensing engines
```

### 3.2 Vertical boiler

```
Shape: an upright cylinder; the lower part is a cylindrical furnace (firebox), and a flue tube runs up from it through the top as the chimney
     2–3 cross water tubes pass across the firebox (more heating surface, better water circulation)
Size: diameter about 0.6–1.2 m, height about 1.5–3 m
Pressure: about 0.3–0.7 MPa
Evaporation: about 50–500 kg/h

Advantages: small footprint, holds little water, relatively easy to make, raises steam quickly
Disadvantages: low efficiency (flue gas escapes up the chimney quickly), small water space so the level falls fast and needs watching often
→ recommended as the first "high-pressure" boiler
```

![Section of a vertical cross-tube boiler: shell, firebox, cross tubes, flue tube, grate; normal water level and the red-painted lowest water line (about 75–100 mm above the firebox crown); safety valve, water gauge, feed inlet, blowdown valve, and the fusible plug in the firebox crown](../../images/vertical-cross-tube-boiler.svg)

*Figure: Recommended as the first "high-pressure" boiler*

### 3.3 Cornish and Lancashire boilers

```
Cornish (about 1812, Trevithick):
  a large horizontal cylinder with one large furnace tube running through it (the fire is at the front of the furnace tube)
  Flue gas: furnace tube → out at the back, forward along the brick bottom flue under the shell → back along the side flues → chimney
  Size: shell diameter about 1.5–2 m, length about 6–9 m, furnace tube diameter about 0.9–1.1 m
  Pressure: about 0.3 MPa early on, later about 0.5–0.7 MPa

Lancashire (1844, Fairbairn):
  the same as the Cornish but with two furnace tubes; the two fires are stoked alternately for more even flue gas
  Size: shell diameter about 2–2.8 m, length about 7–9 m
  Pressure: about 0.5–1.0 MPa
  Evaporation: about 2–4 t/h

Advantages: holds a lot of water, so pressure is steady when the load changes; not fussy about water quality; easy to descale; long life (decades)
Disadvantages: large and heavy, needs a brick setting; holds a lot of water, so an explosion is extremely violent;
      the furnace tubes are under external pressure and must be kept from collapsing
→ the mainstay of 19th-century factory power, the goal of step 4
```

![Lancashire boiler: in long section two furnace tubes run through the shell with the grates at the front, stiffening rings on the furnace tubes and stays holding the flat ends; in cross section the shell sits on a brick setting with a bottom flue below and side flues on each side; flue gas goes back through the furnace tubes, forward along the bottom flue and back along the side flues to the chimney](../../images/lancashire-boiler.svg)

*Figure: The mainstay boiler of 19th-century factory power*

### 3.4 Fire-tube boilers: locomotive and marine

```
Principle: send the flue gas through many small tubes (fire tubes) immersed in water
  → for the same volume, several times the heating surface of a Cornish boiler; raises steam fast and makes a lot of it

Locomotive type (after the Rocket of 1829):
  a square firebox (surrounded by a water jacket) + a cylindrical barrel with dozens to over a hundred fire tubes
  the flat plates of the firebox must be held by many stays (stay bolts)
  fire-tube diameter about 40–60 mm

Marine "Scotch" (return-flame) type:
  a short shell of large diameter with 1–4 furnace tubes at the front; the flue gas turns back in a combustion chamber at the rear and returns to the front through fire tubes

Advantages: compact, high output; suits locomotives and ships
Disadvantages: many flat plates and stays, demanding to make; fire tubes and tube plates are sensitive to scale;
      both ends of each fire tube must be expanded or welded tight, and leaks need frequent repair
```

### 3.5 Water-tube boilers

```
Principle: the reverse: water runs inside the tubes and the fire burns outside them
  → small tube diameter (about 50–100 mm), so the same wall thickness withstands much higher pressure
  → holds little water; if one tube bursts, only the water near that tube comes out, far safer than a shell bursting

Disadvantages: needs large numbers of sound tubes; the tubes are narrow, so a little scale makes them overheat and burn out, and feed-water demands are high;
      the water must circulate in the tubes (inclined layout, upper and lower headers), so design is more complex
→ gradually adopted for high pressure after 1867. When rebuilding, wait until reliable steel tube can be produced
```

### 3.6 Comparison of types

| Type | Difficulty | Risk | Pressure | Suitable stage |
|------|------|------|------|---------|
| Wagon | ⭐⭐ | ☠️ | Below about 0.05 MPa | With Watt-type condensing engines |
| Vertical cross-tube | ⭐⭐⭐ | ☠️☠️ | About 0.3–0.7 MPa | First high-pressure boiler, small workshops, small vehicles |
| Cornish | ⭐⭐⭐⭐ | ☠️☠️☠️ | About 0.3–0.7 MPa | Pumping, factories |
| Lancashire | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | About 0.5–1.0 MPa | Main factory power |
| Locomotive/marine fire-tube | ⭐⭐⭐⭐⭐ | ☠️☠️☠️☠️ | About 0.7–1.5 MPa | Locomotives, ships, steam tractors |
| Water-tube | ⭐⭐⭐⭐⭐ | ☠️☠️☠️ | Above 1.0 MPa | Large power stations, ships (needs sound steel tube) |

---

## 4. Sizing: how big a boiler

### 4.1 Steam consumption, heating surface and grate

```
Step 1: how much steam does the engine need?
  Simple single-cylinder non-condensing engine:   about 15–25 kg/(kW·h)
  Single-cylinder engine with condenser:          about 10–15 kg/(kW·h)
  Compound condensing engine:                     about 7–9 kg/(kW·h)
  (see 05-steam-engine-principles-and-construction.md for details)

Step 2: heating surface (the area touched by flame and flue gas with water on the other side)
  Water evaporated per square metre of heating surface per hour (rule of thumb):
    Cornish, Lancashire:           about 15–25 kg/(m²·h)
    Vertical boiler:               about 15–20 kg/(m²·h)
    Locomotive (forced draught):   about 40–60 kg/(m²·h)

Step 3: fuel and grate
  1 kg of good coal (about 25–30 MJ) evaporates about 6–8 kg of water in an ordinary boiler
  With natural draught, each square metre of grate burns about 50–100 kg of coal per hour
  Firewood has only a little over half the calorific value of coal and is bulky, so the grate and furnace must be much larger

Example: a boiler for a 10 kW non-condensing engine
  Steam:           10 kW × 20 kg/(kW·h) = 200 kg/h
  Heating surface: 200 ÷ 20 = 10 m²
  Coal:            200 ÷ 6 ≈ 33 kg/h (about 330 kg for a 10-hour day)
  Grate:           33 ÷ 70 ≈ 0.5 m²
  → a vertical boiler with cross tubes, about 0.9 m in diameter and about 2.5 m high, is roughly enough
  → feed-pump capacity at least twice the evaporation: 400 kg/h (about 7 L/min)
  → the safety valves must be able to discharge the full evaporation (see 7.1)
```

### 4.2 Chimney and draught

```
Chimney draught comes from the hot flue gas inside being lighter than the cold air outside:
  Draught (Pa) ≈ 9.8 × H × (ρair − ρgas)
  H: chimney height (m); ρ: density, cold air about 1.2 kg/m³, flue gas at 250°C about 0.67 kg/m³

Example: a 15 m chimney
  Draught ≈ 9.8 × 15 × (1.2 − 0.67) ≈ 78 Pa
  → enough for natural draught on a medium boiler

✓ Chimney cross-section about 1/5–1/8 of the grate area
✓ The flue needs a damper to control combustion and to damp the fire down in an emergency
✓ Locomotives have no tall chimney; the exhaust steam is blasted into the smokebox for forced draught (see 11.1)
⚠️ Smoke leaking from flues or brickwork raises carbon monoxide in the boiler house: the boiler house must be well ventilated
```

### 4.3 Steam piping

```
Take a velocity of about 20–30 m/s in the main steam pipe

Example: 200 kg/h of steam at 0.5 MPa gauge (specific volume about 0.32 m³/kg)
  Volume flow = 200 × 0.32 ÷ 3600 ≈ 0.018 m³/s
  Cross-section = 0.018 ÷ 25 ≈ 0.0007 m² → bore about 30 mm

✓ Lay pipes with a fall, with a steam trap or drain valve at the lowest points to let condensate out
✓ Lag the pipes (materials other than asbestos: slag wool, straw rope and clay, diatomaceous earth) to save coal and prevent burns
⚠️ If condensate collects in a pipe, opening the valve drives slugs of water at high speed into bends (water hammer), which can crack pipes and valves
   → drain the condensate before opening a steam valve, and open it slowly
```

---

## 5. Materials and joints

### 5.1 Which materials can be used

| Material | Tensile strength (MPa, approx.) | Usable for pressure parts? | Notes |
|------|-----------------|---------------|------|
| Wrought-iron plate (along the rolling direction) | 320–380 | ✓ The mainstay of the 19th century | Only about 250–300 MPa across the grain; slag inclusions and laminations, uneven quality |
| Mild steel plate (salvaged or home-made) | 370–450 | ✓ The best | Uniform and strong; high-carbon hard steel must not be used (brittle) |
| Copper plate | 210–240 | ✓ Fireboxes only | Conducts heat well, tough, not easily burned by the fire; but strength falls noticeably above about 200°C, so not for large shells |
| Brass, bronze | 250–350 | ✓ Valves and fittings only | Inspect castings for blowholes |
| Grey cast iron | 150–250 | ✗ Not for pressure parts in tension | Brittle; it shatters suddenly without warning; early cast-iron boilers exploded repeatedly. Can be used for grates, furnace doors, low-pressure pipe fittings |

```
✓ The "grain" of wrought-iron plate runs along the rolling direction: when rolling a shell, put the rolling direction round the circumference
  (the hoop stress is twice the longitudinal stress, see 6.1)
✓ Plate thickness must be even: measure in several places on each plate and calculate from the thinnest
✓ Strength falls as temperature rises: a heated surface in contact with water, if clean and covered, is only a few tens of degrees hotter than the water;
  once water is short or scale forms, the plate can exceed 400–500°C and lose about half its strength
✗ Never use cast iron for boiler shells, furnace tubes or pressure-bearing end plates
```

### 5.2 Testing materials

Test every batch of plate, rivets and stay material first; reject the whole batch if it fails.

```
1. Visual inspection
   - No scaling, laminations, cracks or large slag inclusions on the surface
   - Tap with a small hammer: the sound should be clear; a dull sound may mean a lamination

2. Cold bend test (the most important and the simplest)
   - Cut a test strip about 40 mm wide from the edge of the plate
   - Bend it cold in a vice or on an anvil
   - Wrought iron: passes if it bends about 90° along the grain and about 45° across the grain without cracking
   - Mild steel: passes if it bends to about 180° (folded flat, inside diameter equal to the plate thickness) without cracking
   - Cracks, or a granular break: reject

3. Hot bend and punching test
   - Heat to cherry red, then bend and punch; no cracks at the edges

4. Tensile test (when possible)
   - Make a test bar of standard cross-section and pull it to breaking with a weighted lever or a screw testing machine
   - Tensile strength = breaking force ÷ original cross-sectional area
   - Elongation before breaking: wrought iron about 15% or more, mild steel about 20% or more
   - Test at least 3 bars and use the lowest value

5. Rivet iron
   - Use the best and softest wrought iron or mild steel for rivets
   - Cold, a rivet head should flatten to about 2.5 times its diameter without cracking; the shank should fold double without breaking
```

For making testing machines and gauges see [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md); for general material properties see [Engineering mechanics and materials – Properties of common materials](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#33-properties-of-common-materials-typical-values).

### 5.3 Riveted boilers

For the basic method of riveting see [Welding and joining – Riveting](../05-metallurgy/06-welding-and-joining.md#2-riveting); only the special requirements for boilers are covered here.

```
1. Marking out and rolling the plate
   - Mark out to the developed size (developed length of a cylinder = π × mean diameter)
   - Thin and bevel the lap edges at both ends in the forge first so they lie close
   - Rolling: plate-bending rolls are best; otherwise heat the plate and press it to shape section by section on a curved former
   - After rolling, check roundness with a template; there must be no gap where the two plates meet

2. Drilling
   - Drill rivet holes; do not punch them (punching cracks and embrittles the iron at the hole edge, and cracks later start there)
   - If you can only punch, punch one size undersize, then drill or ream to size to remove the damaged edge
   - Drill the two plates together so the holes line up; remove burrs from the hole edges
   - Never force misaligned holes into line with a drift; it tears the holes

3. Hot riveting
   - Heat rivets in the forge to light cherry red to orange-yellow (about 900–1000°C), never until they spark (burnt)
   - The passer gets the rivet into place quickly, the holder-up holds the head with a dolly, and two riveters strike in turn, first upsetting, then forming the head
   - As the rivet cools it shrinks and pulls the two plates tightly together
   - Afterwards check: the head is complete and central, with no cracks; it does not move when tapped (cut out loose rivets and re-rivet)

4. Caulking
   - Plane the plate edges beforehand to a bevel of about 75°–80°
   - Strike along the plate edge with a blunt caulking tool, pressing the edge against the other plate to form a seal
   - Caulk round the rivet heads too
   - Strike only the plate edge; never score the plate underneath with a sharp tool (that becomes the start of a corrosion groove)

5. Layout rules
   - Stagger the longitudinal seams of adjacent shell rings; they must not form one continuous line
   - Place longitudinal seams where flames do not strike them directly
   - With the outer edge of a lap seam facing down, sediment collects in the seam; facing up, moisture collects there: allow for drainage and cleaning when laying out
```

![Riveted lap seams: single-riveted lap, pitch 55 mm, seam efficiency about 55%; double-riveted staggered lap, pitch 80 mm, about 72% (10 mm plate, 22 mm holes); caulking with the plate edge bevelled to about 75°–80° using a blunt tool; on the developed shell, the longitudinal seams of adjacent rings are staggered](../../images/riveted-lap-seams.svg)

*Figure: The longitudinal seam carries twice the load of the circumferential seam and needs the strongest joint*

### 5.4 Welding

```
Forge welding:
  - Historically used for wrought-iron tube (lap forge-welded), stays and flanges
  - Forge welding of large plates is of uneven quality; do not use it for longitudinal shell seams

Arc welding:
  - Modern boilers are entirely welded, but that needs qualified electrodes, welder qualification tests and weld inspection (X-ray etc.)
  - Without inspection: rivet the main pressure joints of shells, furnace tubes and end plates
  - Arc welding can be used for: parts not under pressure (furnace doors, smokebox), seal welds on pipe stubs
  - Every welder first welds a test plate and does a cold bend test (weld does not crack when bent to about 180°) before working on the boiler

✗ Never weld or flame-cut a boiler that is under pressure or contains water
✗ On an old boiler of unknown material, do not repair main pressure parts by welding
```

For welding methods see [Welding and joining](../05-metallurgy/06-welding-and-joining.md).

### 5.5 Tubes and tube ends

```
Sources:
  1. Salvaged seamless or welded steel tube (best): for fire tubes, water tubes, feed pipes and steam pipes
  2. Home-made wrought-iron tube: roll wrought-iron strip into a tube, forge-weld the lap seam in the forge, and draw it repeatedly over a mandrel
     (see Plate and wire – Tube); hydrostatically test every tube individually
  3. Copper tube: can be used for fire tubes, feed pipes and gauge pipes on small boilers

Joining fire tubes to tube plates:
  - Expanding: insert the tube end into the tube-plate hole and expand the tube wall from inside with a tube expander (a tapered mandrel with rollers)
    until it grips the hole tightly; then bead (roll over) the tube end against the tube plate
  - Drill the tube-plate holes smooth, about 0.5–1 mm larger than the tube outside diameter
  - Over-expanding thins and splits the tube; under-expanding leaks
  - A leaking tube can be re-expanded cold with no pressure on; replace a tube that still leaks after several attempts
```

For making tube see [Plate and wire – Tube](../05-metallurgy/11-sheet-and-wire.md#5-tube).

---

## 6. Strength calculations

### 6.1 Thin-walled cylinder formulas

```
When a cylinder is under internal pressure p, the wall carries tensile stress in two directions:

  Hoop stress (tearing the cylinder open along its length):  σhoop = p × D ÷ (2 × t)
  Longitudinal stress (pulling it apart round its middle):   σlong = p × D ÷ (4 × t)

  p: internal pressure (gauge, MPa)
  D: shell inside diameter (mm)
  t: wall thickness (mm)
  σ: stress (MPa)

→ The hoop stress is twice the longitudinal stress: the longitudinal seam (running along the length) is the most dangerous
   and needs the strongest type of joint; circumferential seams (running round) can be weaker
→ The larger the diameter, the more dangerous: double the diameter and you must double the wall thickness at the same pressure
→ The stress in a spherical end equals the longitudinal stress = p × D ÷ (4 × t), so dished or hemispherical ends are best
→ Flat plates (flat ends) cannot use this formula; an unstayed flat plate is extremely weak (see 6.5)
```

For the principles see [Thermodynamics and power machinery – Strength of pressure vessels](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#32-strength-of-pressure-vessels-principle).

### 6.2 Joint efficiency

A plate drilled with rivet holes is weaker than a whole plate. The ratio of the joint's strength to the strength of the whole plate is called the **joint efficiency** η.

```
A joint can fail in two ways; take the smaller:

  1. The plate tears along the row of rivet holes:
     ηplate = (s − d) ÷ s
     s: rivet pitch (centre to centre); d: rivet hole diameter

  2. The rivets shear:
     ηrivet = n × (π × d² ÷ 4) × τ ÷ (s × t × σb)
     n: number of rivet cross-sections in shear per pitch length (single-riveted lap n = 1, double-riveted lap n = 2)
     τ: shear strength of the rivet material, about 0.8 times its tensile strength
     σb: tensile strength of the plate

Example: 10 mm wrought-iron plate, 22 mm rivet holes, plate and rivets both taken at 320 MPa tensile strength
  Single-riveted lap, pitch 55 mm:
    ηplate = (55 − 22) ÷ 55 = 60%
    ηrivet = 1 × 380 mm² × 256 MPa ÷ (55 × 10 × 320) = 97 kN ÷ 176 kN ≈ 55%
    → η ≈ 55%
  Double-riveted lap, pitch 80 mm:
    ηplate = (80 − 22) ÷ 80 ≈ 72%
    ηrivet = 2 × 380 × 256 ÷ (80 × 10 × 320) ≈ 76%
    → η ≈ 72%
```

| Joint type | Joint efficiency (approx.) | Where used |
|---------|-------------|---------|
| Single-riveted lap | 50–58% | Circumferential seams; longitudinal seams of small boilers |
| Double-riveted lap | 65–75% | Longitudinal seams of medium boilers |
| Double-strap triple-riveted butt | 80–88% | Longitudinal seams of large and high-pressure boilers |
| Seamless (rolled in one piece, seamless tube) | 100% | Tubes |
| Arc welded (inspected) | 85–100% | Modern boilers; do not use this value without inspection |

```
✓ In a loaded lap joint the two plates are not in line, so the joint is bent;
  after long repetition a "grooving" corrosion appears beside the rivet row, the commonest way the longitudinal seams of old boilers fail
  → for higher-pressure boilers, use strapped butt joints for longitudinal seams, not lap joints
```

### 6.3 Safety factor and corrosion allowance

```
Allowable stress = tensile strength of the material ÷ safety factor

Choosing the safety factor:
  - Tested mild steel plate with assured workmanship:                not less than 4.5–5 (standard practice in the late 19th century)
  - Home-made wrought iron, uneven quality, methods newly learned:  6–8
  - Salvaged plate of unknown origin:                               8 or more, calculated on the thinnest point measured

Corrosion allowance: add about 1.5–3 mm to the calculated thickness to cover many years of corrosion and wear

So the design wall thickness is:
  t = p × D ÷ (2 × [σ] × η) + corrosion allowance
  [σ]: allowable stress
```

For the general principles of safety factors see [Engineering mechanics and materials – Safety factor](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#34-safety-factors).

### 6.4 Worked examples

```
Example 1: the first vertical boiler
  Inside diameter D = 800 mm, maximum working pressure p = 0.4 MPa (gauge)
  Home-made wrought-iron plate, tensile strength taken as 320 MPa, safety factor 6 → [σ] ≈ 53 MPa
  Single-riveted lap longitudinal seam, η = 0.55

  t = 0.4 × 800 ÷ (2 × 53 × 0.55) = 320 ÷ 58.3 ≈ 5.5 mm
  Add 2 mm corrosion allowance → 7.5 mm → use 8 mm plate

Example 2: a Cornish boiler
  Inside diameter D = 1500 mm, p = 0.5 MPa
  Tested wrought-iron plate, tensile strength taken as 340 MPa, safety factor 5 → [σ] = 68 MPa
  Double-riveted lap longitudinal seam, η = 0.72

  t = 0.5 × 1500 ÷ (2 × 68 × 0.72) = 750 ÷ 97.9 ≈ 7.7 mm
  Add 3 mm corrosion allowance → 10.7 mm → use 12 mm plate

Conversely, the allowable pressure of an existing boiler (for inspecting old boilers):
  p = 2 × [σ] × η × (t measured − allowance kept in reserve) ÷ D
  see the example in 9.4
```

### 6.5 Flat plates and stays

```
A flat plate under pressure is pushed out into a dish and is far weaker than a cylinder.
Flat plates in a boiler (the walls of a locomotive firebox, flat ends, tube plates) must all be held by stays.

Calculating stays: each stay carries the pressure on the "square" around it
  Stay load F = p × s²
  s: stay pitch

Example: p = 0.7 MPa, stay pitch s = 150 mm
  F = 0.7 × 150 × 150 = 15750 N ≈ 15.8 kN
  Allowable stress of a wrought-iron stay about 50 MPa → cross-section needed 15750 ÷ 50 = 315 mm²
  → thread root diameter about 20 mm; with a corrosion allowance → use a stay of about 25 mm

Stress in the plate between stays (rough estimate):
  σ ≈ 0.3 × p × (s ÷ t)²
  Above example with t = 12 mm: σ ≈ 0.3 × 0.7 × (150 ÷ 12)² ≈ 33 MPa → acceptable
  → double the stay pitch and the plate stress becomes 4 times: do not enlarge the pitch casually

✓ Making stays: thread both ends, screw them into tapped holes in both plates, and rivet the heads over at both ends
✓ Drill a "tell-tale hole" about 5 mm in diameter and about 30 mm deep in each end of the stay:
  if a stay breaks, steam and water blow out of the tell-tale hole and it is noticed at once
✓ Long stays (running through the whole boiler) have nuts and washer plates at both ends and must not sag onto other parts
```

![Firebox stays: stays arranged on a square grid of pitch s, each carrying the pressure on an s × s square, F = p × s²; a single stay is threaded at both ends, screwed into the inner and outer plates and riveted over, with a tell-tale hole about 5 mm in diameter and about 30 mm deep in each end](../../images/firebox-stays.svg)

*Figure: If a stay breaks, steam and water blow out of the tell-tale hole*

### 6.6 Furnace tubes: tubes under external pressure

```
The furnace tubes of Cornish and Lancashire boilers and the firebox of a vertical boiler are under pressure "from outside"
  → a tube under external pressure does not tear; it suddenly collapses (buckles)
  → the thin-walled cylinder formula does not apply, and the collapse pressure falls as the length increases

In the 19th century Fairbairn found by experiment that the longer the furnace tube, the more easily it collapses
Prevention:
  ✓ Divide the furnace tube into sections of about 0.6–1 m, joined by flanged butt joints (Adamson joints)
    or strengthened with iron rings, effectively turning one long tube into many short ones
  ✓ Later, corrugated furnace tubes (like bellows) both resist collapse and accommodate thermal expansion
  ✓ The furnace tube must be made very round: it collapses first where it is out of round
  ✓ Furnace tube plate is generally about 10–15 mm thick, thicker than the shell

⚠️ When water is low, the top of the furnace tube is uncovered first, heated red first and collapses first
   → the lowest water level must be above the top of the furnace tube (see 7.2)
```

---

## 7. Safety fittings

**Every boiler must have at least: two safety valves, two water-level indicators, one pressure gauge, two feed devices, a feed check valve, a main stop valve and a blowdown valve; a fired furnace has a fusible plug in its crown.** Do not light the fire if any one is missing.

![Positions of all the safety fittings on a boiler: two safety valves, main stop valve and manhole on top; water gauge with three test cocks, and pressure gauge with siphon, at the front; fusible plug in the furnace crown; feed stop valve and check valve below the lowest water level; blowdown valve at the lowest point](../../images/boiler-safety-fittings.svg)

*Figure: Do not light the fire if any one is missing*

### 7.1 Safety valves

```
Purpose: opens automatically to discharge steam when the pressure exceeds the set value, and closes again when the pressure falls

Lever and weight type (the easiest to make):
  a valve disc (conical or flat) sits on the seat, held down by a lever with a weight hanging on the other end
  Moment balance: p × A × a = W × L
    A: area of the seat opening; a: distance from the valve to the fulcrum;
    W: weight; L: distance from the weight to the fulcrum (add the weight of the lever and valve separately)

Example: seat bore 25 mm (A ≈ 491 mm²), set pressure 0.5 MPa
  Force on the valve = 0.5 × 491 ≈ 245 N
  a = 50 mm, L = 500 mm → W = 245 × 50 ÷ 500 ≈ 24.5 N (a weight of about 2.5 kg)
  → the lever multiplies by 10: if someone hangs another 2.5 kg on the weight, or moves the weight out twice as far,
     the opening pressure doubles. This is exactly the commonest historical "weighting down of the safety valve"
  → once set, pin the weight to the lever and fit a locked cover

Spring type: a spring instead of a weight; suits locomotives and ships, which shake and roll
  The later Ramsbottom type uses one spring to load two valves; the two valves check each other and outsiders find it hard to screw down

Discharge capacity: the safety valves must discharge the boiler's full maximum evaporation with the pressure rising no more than about 10% above the set value
  Rough estimate (with the valve fully lifted):
    Discharge (kg/h) ≈ 0.0052 × p absolute (kPa) × A (mm²) × K
    K: reduction factor for limited lift and the shape of the valve opening; take about 0.5 for a simple valve
  Example: evaporation 300 kg/h, set at 0.5 MPa gauge (about 600 kPa absolute)
    A = 300 ÷ (0.0052 × 600 × 0.5) ≈ 190 mm² → bore about 16 mm
    → fit two safety valves of 25 mm bore, each able on its own to discharge all the steam
```

```
Making and fitting:
  ✓ Seat and disc in bronze or brass, ground together until tight (lapped with fine sand and oil)
  ✓ Keep the seat contact narrow (about 1.5–3 mm); a wide seat sticks easily
  ✓ Mount directly on the highest point of the steam space, never with a stop valve in between
  ✓ Lead the discharge pipe outside to a high point; its bore no smaller than the valve opening, with a drain hole at the lowest point
  ✓ Set one of the two safety valves about 3–5% higher than the other and lock it; only the inspector may adjust it
  ✓ The set pressure must not exceed the boiler's maximum working pressure (nameplate or calculated value)

Testing:
  Every shift: lift the lever by hand so the valve jumps, to make sure it is not stuck
  Every month: close the main stop valve and fire hard; check that the safety valves open at the set pressure;
        keep firing with them fully open: the pressure must not rise more than 10% above the set value, otherwise discharge capacity is too small
```

### 7.2 Water gauge and test cocks

```
Gauge-glass water gauge:
  - a heat-resistant glass tube (outside diameter about 15–20 mm), top connected to the steam space, bottom to the water space,
    a cock at each end and a drain cock at the bottom
  - the water level in the glass is the water level in the boiler
  - fit a metal guard or thick glass plate outside (a bursting glass sprays boiling water)
  - "blow through" at least once a shift: close the steam cock, open the drain → blows the water side;
    close the water side and open the steam side → blows the steam side; when everything is restored the level should return quickly.
    Slow to return or not returning → the passage is blocked and the reading is false
  - If the glass bursts: stand to one side and, with a long-handled tool, close the water cock first, then the steam cock

Test cocks (three; the oldest and most reliable):
  - fit three small cocks in the side of the boiler: at the lowest water level, at the normal water level, and above the normal level
  - open the lowest: it must blow water
  - open the highest: it must blow steam
  - the middle one: water or steam tells you whether the level is above or below it
  - if the glass is broken, rely on the test cocks; if neither is reliable, shut down the boiler at once

Lowest water level:
  - the lowest permitted water level must be about 75–100 mm above the highest heated surface (furnace crown, firebox crown plate, top row of fire tubes)
  - mark the lowest water line in red paint on the boiler casing and beside the water gauge
  - the bottom of the glass must be below the lowest water line so that "too low" can be seen
```

For making and annealing glass tube see [Pottery, glass and papermaking](../07-everyday-living-skills/11-pottery-glass-and-papermaking.md). Without heat-resistant glass tube, use test cocks only, and try them every 15–30 minutes.

### 7.3 Pressure gauge

```
Low pressure (below 0.05 MPa): a U-tube of water or mercury will do
  0.05 MPa ≈ 5 m of water ≈ 0.38 m of mercury
  Mercury is toxic and its vapour damages the nerves: avoid it if you can; if you must use it, keep it in a ventilated place with the tube end sealed

Bourdon tube gauge (1849): the standard for 0.1 MPa and above
  - a brass or bronze tube with its cross-section flattened into an oval, bent into a C, one end sealed
  - under pressure the cross-section tends to become round and the C "straightens" slightly
  - the sealed end turns the pointer through a link and a toothed sector
  - make the range about twice the working pressure, so the working pressure is mid-scale
  - draw a red line at the maximum working pressure

Fitting:
  ✓ fit a U-shaped or coiled siphon between gauge and boiler: it holds condensate,
    so hot steam does not reach the Bourdon tube (heat makes readings wrong and damages it)
  ✓ fit a three-way cock in between to shut off the gauge for replacement and to connect a test gauge

Calibration: with a dead-weight tester
  a precisely turned piston in an oil cylinder, loaded with weights of known mass
  pressure = weight ÷ piston area
  Example: piston diameter 10 mm (area 78.5 mm²), to produce 0.5 MPa
        force needed = 0.5 × 78.5 ≈ 39 N → about 4 kg (including piston and tray)
  ✓ Calibrate every six months; repair or replace if the error exceeds about 2% of full scale
```

For weights and length standards see [Rebuilding measurement standards](../08-basic-science/09-rebuilding-measurement-standards.md).

### 7.4 Fusible plug

```
Principle: a brass screw plug with its centre filled with tin, screwed into the furnace crown (the first place to be uncovered when water is low),
      one face of the tin core towards the water, the other towards the fire
  - With water: the tin is cooled by the water, only a little above water temperature, and does not melt
  - When uncovered: the tin core is heated by the fire and melts (pure tin about 232°C)
    → steam and water blow through the small hole into the furnace, making a noise, damping part of the fire, and giving the alarm
  - It does not replace watching the water level; it is only the last alarm

Key points:
  ✓ Use pure tin. Its melting point is only about 60°C above the water temperature at 0.7 MPa; for much higher pressure (above about 2 MPa) use an alloy with a higher melting point
  ✓ Make the tin core a taper, wide inside and narrow outside (poured from the water side), so pressure pushes the core tighter into the hole and cannot blow it out
  ✓ Replace at least once a year: once the core surface oxidises and scales, its melting point rises and its heat transfer worsens, and it fails
  ✓ A melted fusible plug means there has been serious low water: shut down and cool, check the crown thoroughly for distortion, and find the cause of the low water
```

### 7.5 Feed pump, injector and check valve

```
The boiler is under pressure, so feed water must be "pumped" in. Every boiler needs two independent feed devices:
if one fails, the other takes over.

Plunger pump (driven by the engine or by hand):
  Capacity: at least twice the maximum evaporation
  Example: evaporation 300 kg/h → pump 600 kg/h = 10 L/min
        60 strokes a minute → about 167 mL a stroke
        plunger diameter 40 mm (area about 1257 mm²) → stroke about 133 mm
  Force on a hand pump: 0.6 MPa × 1257 mm² ≈ 754 N
             with a 5:1 lever → about 150 N at the hand; one person can work it
  ⚠️ A pump driven only by the engine has a fatal flaw: when the engine stops, so does the pump,
     while the boiler is still being fired → there must also be a hand pump or an injector

Injector (1858, Giffard):
  - no moving parts; uses the boiler's own steam to force water back into the boiler
  - principle: steam leaves a converging nozzle at high speed, meets cold water and condenses,
    giving its momentum to the water, forming a high-speed jet that forces open the check valve into the boiler
  - the three cones (steam cone, combining cone, delivery cone) need accurate sizes and concentricity: a lathe is required
  - the feed water must be cool (below about 40°C); if too hot the steam cannot condense and the injector will not "pick up"
  - suits locomotives and portable boilers; for stationary boilers a pump is simpler

Check valve and stop valve:
  - fit a check valve where the feed pipe enters the boiler (water may go in but not out), and a stop valve right next to the boiler
  - without a check valve, when the pump stops, hot water from the boiler rushes back into the feed pipe and tank
  - the feed inlet must be below the lowest water level, with its outlet away from heated surfaces, so cold water mixes with hot water first
    (cold water striking a hot plate makes it contract locally; repeated often, this cracks it)
```

### 7.6 Blowdown valve, main stop valve and manhole

```
Blowdown valve: at the lowest point of the boiler, to discharge the sludge settled at the bottom regularly (see section 8)
  - a cock or quick-opening valve that can withstand full pressure
  - lead the blowdown pipe to a safe place (blowdown water is boiling and flashes into a large cloud of steam)
  - where several boilers share a blowdown main, each needs its own stop valve plus check valve

Main stop valve: the stop valve between boiler and steam pipe; open and close it slowly

Manholes and handholes: for getting in, or reaching in, to descale and inspect
  - reinforce the edge of the opening (the area cut out must be made up around the edge)
  - oval covers are pulled outwards against the inside, so the higher the pressure, the tighter they seal
```

### 7.7 Minimum equipment list

- [ ] 2 safety valves, each able to discharge the full evaporation on its own, at least 1 locked
- [ ] 1 gauge-glass water gauge + 3 test cocks, lowest water line marked in red
- [ ] 1 pressure gauge (with siphon and three-way cock), red line at the maximum working pressure, calibrated within six months
- [ ] Fusible plug (fired boilers), replaced within a year
- [ ] 2 feed devices (one not dependent on the engine running), feed check valve + stop valve
- [ ] Main stop valve, blowdown valve, manhole or handhole
- [ ] Nameplate: maximum working pressure, date of manufacture, date and pressure of the last hydrostatic test

---

## 8. Feed-water treatment and scale

### 8.1 Why scale is dangerous

```
Hard water contains dissolved bicarbonates and sulphates of calcium and magnesium. As the water in the boiler keeps evaporating, these salts concentrate and come out of solution,
forming stone-like scale stuck to the heating surfaces.

Scale conducts heat at only about 1–2 W/(m·K), iron about 50 W/(m·K): 1 mm of scale insulates like several tens of millimetres of iron plate

Example: about 100 kW of heat passes through each square metre of furnace crown
  temperature difference across 1 mm of scale ≈ 100000 × 0.001 ÷ 1 = 100°C
  → at 0.5 MPa the water is about 159°C, so the plate reaches about 260°C or more
  3 mm of scale → plate about 460°C or more → wrought iron and steel lose about half their room-temperature strength
  → the pressure slowly pushes out a "bulge" in the plate, and further firing splits it

Also: scale means less steam from the same coal; 1–2 mm of scale wastes about 5–10% more coal
```

### 8.2 Choosing a water source

| Source | Suitability | Notes |
|------|---------|------|
| Returned condensate | Best | Practically distilled water; but condensate from the engine carries cylinder oil and must be de-oiled first (settle and skim, then filter through coke or straw) |
| Rainwater | Very good | Soft; for collection and storage see [Water engineering and supply – Collecting rainwater](../07-everyday-living-skills/10-water-supply.md#collecting-rainwater) |
| River and lake water | Fair | Settle and clarify first; silt collects as sludge at the bottom of the boiler |
| Well and spring water (limestone areas) | Poor | Very hard; must be softened |
| Mine water | Unusable | Often acidic; corrodes the boiler quickly |
| Seawater | Not for long-term use | Early marine boilers had to use it, kept going by heavy blowdown; severe salt deposits |

```
Testing hardness: take a bottle of water, add a few drops of soap solution and shake
  plenty of lasting foam → soft water; little foam and a white scum → hard water
  (see the test for "water hardness" in advanced chemistry)
  Comparison: the more drops of soap solution needed for the same bottle of water to give a lasting foam, the harder the water
```

### 8.3 Softening

```
1. Preheating and settling (the simplest)
   - first heat the feed water almost to boiling in an open preheating tank (using exhaust steam or flue heat)
   - calcium bicarbonate breaks down to a calcium carbonate precipitate that settles in the tank instead of scaling the boiler
   - it also drives out dissolved oxygen, reducing corrosion

2. Lime softening (1841, Clark's process)
   - add the right amount of limewater (calcium hydroxide) to the hard water; calcium bicarbonate becomes a calcium carbonate precipitate
   - first test a small sample: add clear limewater drop by drop to a bottle of water until no new precipitate forms,
     then scale up that ratio for the large tank
   - adding too much makes the water too alkaline, which is also bad: err on the side of too little
   - let it settle for about half a day to a day and use the clear water on top
   - for making lime see the link below

3. Soda ash (sodium carbonate)
   - deals with hard scale formed by calcium sulphate (gypsum): soda turns it into a loose calcium carbonate sludge that can be blown down
   - small amounts can be added directly to the feed water; for producing soda ash see the basic chemical industry chapter

4. Tannin (a traditional rough method)
   - add a decoction of oak or chestnut bark to the boiler
   - makes scale looser so it does not stick firmly to the plate; less reliable than lime and soda

✓ Keep the boiler water slightly alkaline (test with litmus or red-cabbage juice); slightly alkaline water corrodes iron most slowly
```

For making lime see [Lime and building materials](../07-everyday-living-skills/16-lime-and-building-materials.md).

### 8.4 Blowdown, descaling and corrosion

```
Blowdown:
  - at the start of each shift (after the water has stood overnight and the sludge has settled), open the blowdown valve for a few seconds, opening and closing quickly
  - someone watches the water gauge during blowdown, and the water is made up afterwards
  - the harder the water, the more often you blow down

Descaling:
  - every 1–3 months (depending on water quality) shut down, cool, drain, and open the manholes and handholes
  - remove scale with scrapers, wire brushes and blunt chisels; do not damage the plate with sharp chisels
  - sweep the soot out of fire tubes regularly with tube brushes too (soot insulates as well)

What corrosion looks like:
  - pitting: small pits over the plate, mostly caused by oxygen in the water → preheat to remove oxygen, keep slightly alkaline
  - grooving: a groove along the edge of a lap seam → repeated bending plus corrosion; can only be repaired or the pressure reduced
  - general thinning: a whole area gets thinner → measure the thickness and recalculate the allowable pressure
  - external corrosion: leaks running down the outside, or a damp setting → repair the leaks, keep dry
  - corrosion while laid up is often worse than in service (see 10.5)
```

---

## 9. Hydrostatic testing and periodic inspection

### 9.1 Why use water pressure

```
Cold water is almost incompressible: 1 m³ of cold water pressurised to 1 MPa stores only about 250 J
  → even if the boiler fails under test, the water just leaks out with a "pop" and the gauge drops to zero; there is no explosion
  → if compressed air or steam were used, the same vessel failing would be an explosion

Therefore:
  ✗ Never "test" a new boiler with compressed air, never with steam
  ✓ Fill with cold water, vent all the air (any air left inside is stored energy), then pressurise with a hand pump
```

### 9.2 Hydrostatic test procedure

```
Test pressure: 1.5 times the maximum working pressure
  (for a newly built boiler of home-made material, the inspector may decide to use up to 2 times for the first test,
   but check by calculation first: the stress at test pressure must not exceed about 90% of the material's yield strength)

Preparation:
1. Remove the safety valves and blank off their seats (or gag the safety valves, restoring them immediately after the test and noting it in the record)
2. Seal all other openings; leave a vent cock at the highest point of the boiler
3. Prepare a small hand pump with a calibrated pressure gauge on it; preferably fit a second gauge on the boiler
4. Fit the pump with a small safety valve set slightly above the test pressure to prevent over-pressurising
5. Choose 3 places on the shell (both ends and the middle), measure the circumference with a steel tape, and record it
6. Water temperature not below about 15°C (iron and steel become brittle when cold); in winter wait for a mild day or use warm water
7. Wipe the outside dry so that seepage shows

Test:
8. Open the vent cock at the highest point and fill with water until only water, no bubbles, comes out of the vent; close it
9. Pump slowly: first to working pressure, stop and check over; then slowly to test pressure
10. Hold at test pressure for 10–30 minutes; the gauge reading should not fall
    → during this time everyone keeps away from the front and ends of the boiler, watching only from the side at a distance
11. Reduce to working pressure; only now does the inspector come close and check carefully:
    - every seam, every rivet head, every tube end and stay
    - any seepage, "sweating" or water drops
    - any bulging or distortion
12. Release the pressure, drain, and measure the circumference at the 3 places again

Pass criteria:
  ✓ The pressure does not fall while held at test pressure
  ✓ No leaks (a slight dampness at rivet heads and seam edges must be caulked cold and the test repeated)
  ✓ No visible distortion
  ✓ After release the circumferences are the same as before (a measurable permanent stretch, e.g. more than about 0.1%, means the material has yielded: fail)

If it fails: find the cause, repair (re-rivet, re-caulk, re-expand, replace plate), and test again after repair
```

![Hydrostatic test connections: boiler filled with cold water, vent cock at the highest point, safety valves removed and seats blanked off; hand pump with a calibrated pressure gauge and small safety valve, a second gauge on the boiler; circumference measured at three places; during the test people stay only at the side at a distance](../../images/hydrostatic-test-setup.svg)

*Figure: Test pressure is 1.5 times the maximum working pressure, held for 10–30 minutes*

```
⚠️ Passing the hydrostatic test does not mean the boiler is sound:
   it only proves that "today, at this pressure, it will not fail"; it cannot show cracks inside the plate or corrosion that is developing
   → the hydrostatic test must always go with an internal inspection
```

### 9.3 Periodic inspection

| Inspection | How often | What |
|------|---------|------|
| In-service checks | Every shift | Blow through the water gauge, try the test cocks, lift the safety valves, read the pressure gauge, look for steam and water leaks |
| External inspection | Monthly | Actual lifting test of the safety valves, try both feed devices, check setting and flues for smoke leaks, check outer surfaces for rust and water marks |
| Internal inspection | At least once a year (every six months with poor water) | Shut down, cool, drain, open the manholes; after descaling check for corrosion, grooving, cracks, bulges, stays and tube ends, fusible plug; measure wall thickness |
| Hydrostatic test | When new, after major repair or plate replacement, when returning to service after long lay-up; otherwise every 2–4 years or when the inspector thinks it necessary | As in 9.2 |
| Pressure gauge calibration | Every six months | As in 7.3 |

```
Places to look at especially in an internal inspection:
  - fine cracks between rivet holes (often radiating outwards from the hole edge)
  - grooving along the edges of lap seams
  - near the lowest water level and near the feed inlet (worst corrosion)
  - sagging or bulging of furnace tubes and firebox crowns (signs of overheating)
  - rivets that have leaked: white salt deposits or rust-coloured water marks outside

Measuring thickness:
  - without a thickness gauge, drill a small hole (about 6 mm) at the suspect place, measure the thickness, then plug it tight with a screwed plug
  - calculate the allowable pressure from the thinnest point measured

Records: keep a file for every boiler with the design calculations, materials, manufacture, the results of every inspection and test, and the history of repairs and pressure reductions
```

### 9.4 Derating and scrapping

```
Example: the Cornish boiler of example 2, originally 12 mm plate, measured after many years at 9 mm at the thinnest point
  [σ] = 68 MPa, η = 0.72, D = 1500 mm
  keep another 1 mm in reserve for the next inspection period, so calculate with 8 mm:
  p = 2 × 68 × 0.72 × 8 ÷ 1500 ≈ 0.52 MPa → can still be used at 0.5 MPa, but there is no margin left
  → shorten the inspection interval; measure every six months

Some years later the thinnest point measures 7 mm; calculate with 6 mm:
  p = 2 × 68 × 0.72 × 6 ÷ 1500 ≈ 0.39 MPa → derate to 0.35 MPa
  → reset the safety valves (lower them first, then move the red line on the pressure gauge), and record it on the nameplate and in the file

When to scrap or rebuild:
  ✗ Cracks between rivet holes
  ✗ Furnace tube or firebox crown already sagged or distorted by overheating
  ✗ Grooving deeper than about 1/4 of the plate thickness
  ✗ After derating it is no longer enough (pressure too low to drive the machinery)
```

---

## 10. Operating rules

Firemen must be trained: work alongside an experienced person for at least several weeks, be able to say what each fitting is for, and be able to deal alone with low water, high water, priming and a burst gauge glass, before taking a shift alone. **While the boiler is in operation, the fireman must never leave it for a moment.**

### 10.1 Before lighting up

```
1. Check the water level: the gauge glass shows the normal level, and the test cocks agree with it
2. Check the safety valves: lift them to make sure they move
3. Check the pressure gauge: pointer at zero, cock open
4. Check valve positions: main stop valve closed; feed stop valve open; blowdown valve closed; vent valve open (to let the air out)
5. Check that both feed devices work
6. Check that nobody is in the furnace or flues and there is no flammable gas (open the damper and ventilate for a few minutes before lighting)
```

### 10.2 Lighting up and raising pressure

```
1. Light a small fire and warm up slowly
   - from cold to working pressure: about 1–2 hours for a small boiler, about 4–6 hours or longer for a large one such as a Lancashire
   - warming too fast creates a large temperature difference between furnace tube and shell, pulling riveted seams and tube ends loose so they leak
2. Close the vent valve once it gives a continuous stream of steam
3. When pressure reaches about 0.05–0.1 MPa, blow through the water gauge once and tighten any flange bolts that may have loosened (only at this low pressure; never tighten under pressure afterwards)
4. Warming the pipes: first open the drain valve at the lowest point of the steam pipe, open the main stop valve just a crack, and let the pipe warm slowly and drain its condensate
5. Only when the pipe is thoroughly hot and no more water comes out, open the main stop valve fully, slowly
```

### 10.3 In operation

```
✓ Keep the water near the normal water line; feed little and often, do not wait until it is low and then pour it in
✓ Record every hour: pressure, water level, feed, coal fired, anything unusual
✓ Every shift blow through the water gauge, try the test cocks, lift the safety valves, blow down
✓ Keep the pressure below the red line; as it approaches the red line, close the damper and fire less, rather than relying on the safety valves to blow off
✓ Fire thin, often and evenly; keep the fire door open as briefly as possible (cold air rushing in chills the furnace tube suddenly)

Abnormal situations:
  High water (level above the top of the glass):
    steam carries water into the cylinder and can knock the cylinder cover off (water cannot be compressed)
    → stop feeding, blow down some water, close the main stop valve partly, open the cylinder drain cocks
  Priming (water level jumping violently up and down, steam carrying a lot of water):
    usually because the boiler water is dirty, oily or too salty
    → close the main stop valve partly, reduce the fire, blow down and feed fresh water, find the cause
  Safety valve keeps leaking (hissing below the set pressure):
    dirt on or wear of the seat → grind it after shutting down; never add weight to "hold it down"
```

### 10.4 What to do when water is low

**This is the most important rule of all; every fireman must learn it by heart.**

```
No water can be seen in the water gauge:

Step 1: decide whether the water really is low or the gauge is misleading
  → blow through the water gauge at once, and open the lowest test cock at the same time
  → if the lowest test cock blows water: the level is above the lowest water level; not seriously low,
     feed at once and find out why the gauge showed nothing
  → if the lowest test cock blows steam: seriously low; heated surfaces may already be uncovered

Step 2 (seriously low): never feed water!
  ✗ Do not start the feed pump, do not start the injector
     (cold water hitting the red-hot crown flashes violently, the pressure jumps, just when the plate is weakest → explosion)
  ✗ Do not open the safety valves to blow off, do not suddenly open the main stop valve wide
     (a sudden drop in pressure makes the water boil up violently onto the red-hot plate)
  ✗ Do not suddenly stop the engine or close the main stop valve and change the pressure abruptly; leave things as they are

Step 3: damp down and kill the fire
  → close the damper (flue damper) and the air inlet under the fire door
  → smother the fire with wet ashes, wet coal dust or sand (do not throw water into the furnace)
     if the fire can be raked out safely, rake it out of the furnace and put it out with water there
  → everyone leaves the front and ends of the boiler

Step 4: let the boiler cool slowly with no fire, usually for several hours
  → when fully cold, drain, open the manhole, and check the furnace crown and firebox crown for distortion
  → a melted fusible plug must be replaced; distorted areas must be repaired and hydrostatically tested before the boiler is used again

Afterwards: find out why the water was low (feed pump broken, check valve stuck, water gauge blocked, fireman away from post) and put it right
```

### 10.5 Shutting down and laying up

```
Normal shutdown:
1. Stop firing, let the fire burn out slowly, close the damper partly
2. Feed to slightly above the normal water level
3. Close the main stop valve; the pressure falls naturally
4. Do not flush with cold water or open the damper wide to "cool quickly" (cold air makes the furnace tube contract sharply)
5. Wait until the water is below about 50°C before draining (draining hot bakes the sludge hard onto the plate)

Long lay-up (more than a month):
  - Dry method: drain, descale, dry thoroughly, put a few trays of quicklime inside to absorb moisture, seal all openings
  - Wet method: fill completely with softened water with a little soda ash added, leaving no air, and check regularly
  - Do neither, and moisture and air will rust it quickly inside
```

### 10.6 Absolutely forbidden

- ✗ Adding weight to a safety-valve lever, moving the weight, tying or plugging a safety valve
- ✗ Continuing to fire with a broken water gauge or blocked test cocks
- ✗ Tightening bolts, caulking, hammering or repairing any pressure part while under pressure
- ✗ Welding or flame-cutting a boiler that is under pressure or contains water
- ✗ Hastily covering a leak with a patch ("soft patch") and returning to the original pressure without calculation and pressure testing
- ✗ Running above the pressure on the nameplate or set by inspection, even "just for a moment"
- ✗ A fireman leaving their post, sleeping, or drinking on duty
- ✗ Letting untrained people (including children) mind the boiler

### 10.7 Entering a boiler

```
1. The boiler is completely cold, drained, and at zero pressure
2. Close and lock every valve connected to it: main stop valve, feed valve, blowdown valve;
   where pipes are shared with other boilers, a blank flange in between is the most reliable (people have repeatedly been scalded to death inside a boiler by another boiler's blowdown water)
3. Open the upper and lower manholes and ventilate for at least half an hour
4. Someone must keep watch outside, and the person inside wears a lifeline
5. For light use a safety-voltage lamp or a torch, never a naked flame
6. Ventilate the furnace and flues first as well (there may be carbon monoxide), with someone keeping watch likewise
```

---

## 11. High-pressure engines and compound expansion

For the design and construction of the engine itself see [05-蒸汽机原理与制造.md](05-steam-engine-principles-and-construction.md); this section only covers why high pressure, and what it brings.

### 11.1 Trevithick's high-pressure engine

```
Watt insisted on low pressure (about 0.03–0.05 MPa) with a condenser, working by vacuum.
Around 1800, Trevithick turned to high-pressure steam of about 0.3 MPa and above:

✓ No condenser and no cooling water: exhaust goes straight to atmosphere → the engine is small and light enough to put on a vehicle
✓ For the same power, a much smaller cylinder (higher pressure, more force per unit area)
✓ Exhaust led into the chimney accelerates the flue gas → forced draught, so even a small boiler burns fiercely (the key to the locomotive)
✗ The boiler must withstand high pressure: this is exactly where boiler explosions became a major problem

Power and pressure: power ≈ mean effective pressure × piston area × stroke × working strokes per second
  → raise the pressure 6 times, and the cylinder area for the same power is only about 1/6 of the original
```

### 11.2 Working expansively: early cut-off

```
High-pressure steam need not be admitted for the whole stroke: shut it off part way (cut-off),
and let the steam expand by itself to push the piston for the rest of the stroke; the same steam does more work.

Mean pressure (approximate, taking isothermal expansion):
  p mean = p1 × (1 + ln r) ÷ r − p back
  p1: absolute admission pressure; r: expansion ratio (stroke ÷ cut-off point); p back: exhaust back pressure (about 0.1 MPa non-condensing)

Example: admission 0.5 MPa (absolute), non-condensing
  Admission for the full stroke (r = 1): p mean = 0.5 − 0.1 = 0.40 MPa, steam used = 1 cylinder volume
  Cut-off at 1/4 (r = 4): p mean = 0.5 × (1 + 1.39) ÷ 4 − 0.1 ≈ 0.20 MPa, steam used = 1/4 cylinder volume
  → work done per unit of steam: 0.40 ÷ 1 = 0.40 against 0.20 ÷ 0.25 = 0.80
  → with early cut-off, the same steam does about twice the work (but the cylinder must be twice as large for the same power)

✓ The higher the pressure, the larger the usable expansion ratio and the more steam saved → this is why "higher pressure saves coal"
✓ The Cornish pumping engine used high pressure and a large expansion ratio to cut coal consumption to about 1/3 of the Watt engine's
```

### 11.3 Compound expansion

```
With a large expansion ratio, the temperature range in one cylinder is too great: hot at admission, cold at exhaust;
the cylinder wall is cooled by the cold exhaust, and part of the next charge of hot steam condenses on the cold wall first (initial condensation loss)

Compound expansion (Woolf, 1804; widespread in the mid to late 19th century):
  the steam first expands part way in a small high-pressure cylinder, then continues in a large low-pressure cylinder
  → smaller temperature range in each cylinder, less condensation loss
  → the forces of the two cylinders are more even, the cranks can be staggered, and the engine runs more smoothly
  Compound: high to low-pressure cylinder area ratio about 1:3–1:4, admission about 0.5–0.7 MPa
  Triple expansion: high, intermediate and low-pressure cylinders, admission about 1–1.4 MPa (marine engines from the 1880s on)

Prerequisites: a condenser, reliable high-pressure boilers, precision cylinder boring
  → in rebuilding this comes "after step 4"; first get the single-cylinder high-pressure engine and the Cornish boiler running reliably
```

| Engine | Boiler pressure (gauge, approx.) | Coal consumption (kg/(kW·h), approx.) |
|------|-----------------|-------------------|
| Newcomen atmospheric engine | A few kPa | 12–18 |
| Watt condensing engine | 0.03–0.05 MPa | 5–6 |
| Non-condensing high-pressure single-cylinder engine | 0.3–0.7 MPa | 3–5 |
| Cornish pumping engine (high pressure, large expansion ratio, condensing) | 0.3–0.4 MPa | About 1.5 |
| Triple-expansion condensing marine engine | 1–1.4 MPa | About 0.8–1 |

### 11.4 Superheated steam (for reference)

```
Pass the saturated steam from the boiler through a set of tubes in the flue to heat it further, several tens to over a hundred degrees above the boiling point
  ✓ It does not condense easily in the cylinder, saving about 10–20% of the steam
  ✗ Needs heat-resistant lubricating oil (ordinary animal and vegetable oils char and carbonise), and heat-resistant valve packing
  ✗ Superheater tubes contain only steam, with no water to cool them, so they burn out easily and need good steel tube
→ consider it in the later stages of rebuilding
```

---

## 12. Common faults and troubleshooting

| Symptom | Possible causes | Action |
|------|-----------|------|
| Seepage at rivet heads or seam edges | Loose rivets, poor caulking, plates not close | Re-caulk or re-rivet after shutting down and cooling; never hammer under pressure |
| Leaking fire-tube ends | Under-expanded, heating or cooling too fast, distorted tube-plate holes | Re-expand cold; replace a tube that still leaks after several attempts |
| Pressure will not rise | Poor combustion (too little draught, poor coal, blocked grate), soot and scale on heating surfaces, steam leaks, too much steam used | Clean the grate, sweep the fire tubes, find leaks, check the engine's consumption |
| Safety valve leaks below set pressure | Dirt on or wear of the seat, inaccurate pressure gauge | Grind the seat after shutting down; calibrate the gauge |
| Safety valve does not open at set pressure | Valve stuck, rusted solid, tampered with | Damp down and shut down at once; do not run until repaired |
| Water gauge level does not move or returns slowly | Passage blocked by scale or sludge | Blow through; if that fails, shut down and clear it; use the test cocks meanwhile |
| Priming, wet steam | Dirty, oily or salty boiler water, water level too high, sudden increase in steam demand | Blow down and change the water, reduce the load, improve the feed water |
| Feed pump will not deliver | Check valve stuck, pump valves leaking, air leak in the suction, feed water too hot | Change to the second feed device; repair the pump, lower the feed temperature |
| Outer wall glowing red or bulging somewhere | Scale too thick inside, or low water | Damp down and shut down at once; inspect when cold; treat as low water |
| Fusible plug melted | There has been low water | Act as in 10.4; find the cause of the low water |
| Steam from a stay tell-tale hole | Broken stay | Shut down and replace the stay; check the surrounding stays |
| Headache or dizziness in the boiler house | Smoke leaking from flues, carbon monoxide | Everyone out into the open air at once, ventilate, repair the flues |

---

## 13. Difficulty and risk

| Item | Difficulty | Risk | Prerequisites | Notes |
|------|------|------|------|------|
| Low-pressure boiler (below 0.05 MPa) | ⭐⭐ | ☠️ | Riveting, plate | Step 1, for practice and training firemen |
| Vertical boiler (about 0.3 MPa) | ⭐⭐⭐ | ☠️☠️☠️ | Drilling, hot riveting, pressure gauge, hydrostatic test | The first high-pressure boiler |
| Cornish/Lancashire | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Rolling large plates, plate bending, lifting | Holds a lot of water; the most violent explosions |
| Locomotive fire-tube boiler | ⭐⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Many stays and fire tubes, tube expanding | Many flat plates; the highest manufacturing demands |
| Safety valve, water gauge, fusible plug | ⭐⭐⭐ | ☠️ (badly made ☠️☠️☠️☠️) | Copper-alloy casting, lathe, grinding | A badly made one is more dangerous than none, because people trust it |
| Bourdon tube pressure gauge | ⭐⭐⭐⭐ | ☠️ | Thin-walled copper tube, small gears, tester | Can use salvaged ones first |
| Injector | ⭐⭐⭐⭐ | ☠️ | Precision turning | Use a plunger pump first |
| Hydrostatic test | ⭐⭐ | ☠️ (with water) / ☠️☠️☠️☠️☠️ (with air) | Hand pump, pressure gauge | Always use cold water |
| Feed-water softening | ⭐⭐ | ☠️ | Lime, soda ash | Without it: scale and overheating |

---

## 14. Checklists

### Design and manufacture

- [ ] Shell, ends, flat-plate stays and furnace tubes calculated as in 6.1–6.6, calculations filed
- [ ] Materials cold-bend tested, tensile tested where possible, calculated on the lowest value
- [ ] Rivet holes drilled, not forced into line with a drift
- [ ] Longitudinal seams staggered and not where flames strike directly
- [ ] Lowest water line about 75–100 mm above the highest heated surface, marked in red
- [ ] All the safety fittings in 7.7 fitted

### Before first use

- [ ] Hydrostatic test at 1.5 times the maximum working pressure passed, circumference measurements recorded
- [ ] Safety valves actually lifted at the set pressure, discharge capacity test passed, locked
- [ ] Pressure gauge calibrated, red line drawn
- [ ] Both feed devices tried
- [ ] Firemen trained and able to recite the low-water procedure
- [ ] Boiler house well ventilated, combustibles cleared away, no workbenches or rest places at the front or ends of the boiler

### Every shift

- [ ] Water level checked at handover (water gauge + test cocks)
- [ ] Water gauge blown through, safety valves lifted, blowdown done
- [ ] Pressure, water level, feed and coal recorded every hour
- [ ] The fireman never left

### Every year

- [ ] Shut down for internal inspection, descaled, thickness measured, pressure recalculated and reduced if necessary
- [ ] Fusible plug replaced
- [ ] Safety valves dismantled, inspected and ground
- [ ] Hydrostatic test as required, file updated

---

## Related chapters

- ⏮️ [Steam engine principles and construction](05-steam-engine-principles-and-construction.md) - what the boiler supplies: cylinders, valve gear and the engine's steam consumption
- ⏭️ [Applications of steam power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md) - boilers and engines in factories, mines, ships and railways
- 🔗 [Scaling up iron and steel](04-scaling-up-iron-and-steel.md) - where boiler plate, rivets and tubes come from
- 🔗 [Coal and coke](03-coal-and-coke.md) - boiler fuel
- 🔗 [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md) - drilling machines, lathes, gauges and tensile testing
- 🔗 [Basic chemical industry](../../../docs/11-工业革命重建/08-基础化学工业.md) - soda ash and feed-water treatment chemicals
- 🔗 [From technology to industry](../../../docs/11-工业革命重建/12-从技术到工业.md) - inspection systems, certified operators and occupational safety
- 🔗 [Thermodynamics and power machinery](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md) - properties of steam, principles of heat transfer
- 🔗 [Engineering mechanics and materials](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md) - stress, safety factors, material properties
- 🔗 [Welding and joining](../05-metallurgy/06-welding-and-joining.md) - basic methods of riveting and welding
- 🔗 [Wound care](../01-first-aid-and-family-health/02-wounds-and-injuries.md) - first aid for scalds and burns

---

**Remember: boilers do not explode for no reason. Let no one touch the safety valves, keep someone watching the water level at all times, pressure-test new and repaired boilers with cold water first, and open them for inspection every year. Do these four things and the boiler is the heart of industry; fail to, and it is a bomb.**
