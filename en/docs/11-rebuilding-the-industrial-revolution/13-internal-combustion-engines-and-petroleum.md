# Internal Combustion Engines and Petroleum

> **A steam engine burns its fire in the boiler; an internal combustion engine moves the fire into the cylinder. It is small, light and ready at once, but it demands better iron and steel, more accurate machine tools and cleaner fuel. First repair the engines in the ruins, learn to feed them on wood, and only then talk of building your own**

## ⚠️ Safety first

**This chapter is only for the collapse of civilisation, when neither fuel nor engines can be bought.** In normal times, have vehicles repaired, fuel handled and engines converted by a qualified workshop under local regulations.

- ☠️ **Carbon monoxide**: engine exhaust and wood gas both contain a great deal of carbon monoxide, colourless and odourless. Engines and gas producers may stand **only in the open air or under a roof without walls**, well away from doors and windows, never in a house, cellar or well. With headache, nausea or weakness, move upwind at once; see [Carbon monoxide poisoning](../01-first-aid-and-family-health/07-home-and-traffic-accidents.md#carbon-monoxide-poisoning)
- 🔥 **Petrol vapour**: petrol gives off flammable vapour even tens of degrees below zero. The vapour is heavier than air, runs a long way along the ground, and flashes back when it meets a flame. Air with only about 1.4%-7.6% petrol vapour can explode. Stop the engine and let it cool before refuelling, with no naked flame near
- 🔥 **Do not distil crude oil in a pot**: crude backyard refining burns people to death every year. Fractional distillation is described here **in principle only**, to help you understand fuels and recognise adulterated kerosene
- ⚙️ **Moving machinery**: flywheels, belts and crankshafts catch sleeves and hair. Fit guards; reach in only after the machine has stopped
- 💥 **Bursting flywheels and runaway**: when speed is out of control a cast-iron flywheel flies apart. Every machine must have a governor and a way to cut off fuel or air at once
- 🖐️ **Hand cranks kick back**: the crank can spring back violently and break a wrist. Keep the thumb on the same side as the fingers; only pull up, never push down
- 🧪 **Old oil is poisonous**: keep old leaded petrol and used engine oil off the skin and out of the ditches

If anyone can be reached in an accident, call 120 at once. For burns, cool first under running cold water; see [Scalds and burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#scalds-and-burns). Never put water on an oil fire; see [Fire](../02-disaster-response/04-fire.md).

The basic motions of the four-stroke cycle are in [Thermodynamics and engines – Internal combustion engines](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#5-internal-combustion-engines) and are not repeated here.

---

## 1. Where the internal combustion engine fits

### 1.1 Compared with the steam engine

| | Steam engine | Internal combustion engine |
|---|---|---|
| Where the fire is | In the boiler, separate from the cylinder | In the cylinder |
| Fuel | Burns anything: wood, coal, rice husks | Fussy: gas or light liquids |
| Efficiency | About 5%-15% | About 15%-40% |
| Starting | Tens of minutes to hours to raise steam | Seconds to ten or fifteen minutes |
| Water | Much | Little |
| Weight for the same power | Heavy, heavier still with the boiler | Much lighter |
| Cylinder accuracy | Runs even if about 1 mm out | About 0.05 mm needed |
| Greatest danger | Boiler explosion | Carbon monoxide, fuel fires |

```
Conclusions:
- A fixed site with plenty of wood and water → a steam engine or water wheel is still a good choice
- Vehicles, tractors, pumping, a few kW needed at a moment's notice → internal combustion engine
- The machine tools and castings of the steam stage come first; only then can you build your own
```

### 1.2 The road history took

```
Dates are approximate, to show the order of events

1835    At Zigong in Sichuan the Shenhai well is drilled over 1000 m deep with bamboo cable
        and iron bits, for brine and natural gas
1859    Drake drills a well about 21 m deep in the United States; kerosene for lamps
1860    Lenoir's gas engine: no compression, very wasteful of gas
1876    Otto's four-stroke gas engine: compress first, then fire; compression ratio about 2.5,
        efficiency about 14%
Around 1885  Daimler and Benz put small petrol engines on vehicles
Around 1890  Hot-bulb engines: burn heavier oil, no electric spark
1897    Diesel's compression-ignition engine succeeds
1913    Thermal cracking comes into use: heavy oil turned into petrol
Second World War  Petrol short; over a million vehicles converted to wood, charcoal and coal
```

The early engines burned **coal gas**, not petrol. That is still the easiest road today: you can make gas yourself; liquid fuel is hard.

### 1.3 Recommended order

```
Step 1  Repair existing engines and run them on the petrol and diesel left (vital work only)
Step 2  Learn to make wood gas and run existing petrol engines on it
Step 3  Add some biogas and alcohol
Step 4  With a boring mill, iron castings and piston rings, build your own low-compression
        hot-bulb engine
Step 5  Only with an oilfield, chemical works and steelworks think of refining and diesel engines
```

---

## 2. Principles and calculations

### 2.1 Why compress

```
Compression ratio r = volume with the piston at the bottom ÷ volume with the piston at the top
The harder you compress, the larger the share of heat that becomes work:

ideal efficiency = 1 − 1 ÷ r^0.4 (treating the working gas as air)
```

| Compression ratio | Ideal efficiency | In practice about | Example |
|--------|---------|---------|------|
| 2.5 | 31% | 14% | Otto's gas engine of 1876 |
| 4 | 43% | 12%-20% | Hot-bulb engines, old farm engines |
| 8 | 56% | 25%-30% | Petrol engines |
| 16 | 67% | 35%-40% | Diesel engines |

Practice reaches only three to six tenths of the ideal: heat goes away in cooling water and exhaust, and there is friction and leakage.

```
Compression also heats the air (approximate; intake at 20°C, some heat lost on the way):
  to 1/4:   about 0.65 MPa, about 200°C → will not light diesel; needs a hot bulb or spark
  to 1/16:  about 4.2 MPa, about 500°C → diesel sprayed in lights by itself

So:
- compression too high in a petrol engine: petrol fires early ("knocking") and breaks pistons
- compression too low or leaking in a diesel: it will never start
- wood gas does not knock easily; the compression ratio can go up to about 11
```

### 2.2 Working out power

```
power P = p × V × N
  p: mean effective pressure (Pa), the average net push on the piston in the working stroke
  V: swept volume (m³) = 0.785 × bore² × stroke
  N: working strokes per second
     four-stroke = r/min ÷ 60 ÷ 2
     two-stroke  = r/min ÷ 60

Rough values of p: hot-bulb engine 0.2 MPa; old low-compression petrol engine 0.3 MPa;
  modern petrol engine 0.8-1 MPa

Example: four-stroke, bore 100 mm, stroke 140 mm, 600 r/min, p = 0.3 MPa
  V = 0.785 × 0.10² × 0.14 ≈ 0.0011 m³ (1.1 L)
  N = 600 ÷ 60 ÷ 2 = 5
  P = 300000 × 0.0011 × 5 ≈ 1650 W ≈ 1.65 kW
→ enough for a small pump or one pair of millstones
```

### 2.3 How much fuel per hour

```
fuel (kg) per kWh of work = 3.6 ÷ efficiency ÷ calorific value (MJ/kg)

Calorific values (approx.): petrol, kerosene, diesel 43; ethanol 27; air-dry wood 14; charcoal 29

The 1.65 kW engine above, efficiency 15%, on kerosene:
  3.6 ÷ 0.15 ÷ 43 ≈ 0.56 kg/kWh
  × 1.65 ≈ 0.92 kg/h ≈ 1.2 L/h
```

---

## 3. Use existing engines first

### 3.1 Which one to choose

| What you find | What is good about it | Watch out |
|-----------|-----------|------|
| Single-cylinder diesel (walking tractor, pump set) | Simple, hand-started, no electricity, common spares | First choice; hates dirty fuel |
| Small general-purpose petrol engine (generator, mower) | Light, easy to start | Best to practise on; petrol keeps badly |
| Old cars and motorcycles with carburettors | Can be converted to wood gas or alcohol | Little wiring, easier to repair |
| Newer fuel-injected or common-rail vehicles | Plentiful | Depend on computers, sensors and high-pressure pumps; hard to repair, mostly for parts |

```
Parts worth salvaging: piston rings, bearings, valves, spark plugs, magnetos,
injectors, fuel pumps, oil seals, belts, filters, generators, starter motors, radiators
→ box them by engine type and label which machine they came from
```

### 3.2 Getting a long-idle engine to turn again

```
1. Look first: is the block cracked by frost? is there water in the oil (milky white)?
   → if so, change the oil and find the leak before going on
2. Take out the spark plug or injector, pour a small spoonful of oil into the cylinder,
   leave overnight
3. Turn the flywheel slowly by hand
   will not turn → soak for a few more days, rock it gently; do not force it with a long bar
4. Change the oil; clean tank, pipes and filters: gum from old fuel blocks the passages
5. Clean the air filter and look for mouse nests
6. Check compression: thumb over the plug hole while turning the flywheel; it should be pushed off
7. Petrol engine: look for a spark (plug held against the block, no petrol about)
   Diesel: slacken the fuel pipe union, turn until the fuel runs without bubbles, tighten
8. Start in the open air, idle for 10 minutes, watch oil pressure, water temperature and leaks
```

```
⚠️ Diesel "runaway": speed climbs by itself and does not drop when the throttle is closed
   → block the air intake at once with a board or thick wad of cloth (never the hand),
     and shut off the fuel
   → stand clear of the plane of the flywheel
```

### 3.3 Can old fuel still be used?

```
Petrol: sealed and cool, about 3-12 months; petrol with ethanol keeps the shortest
Diesel: about 6-12 months, then it thickens, grows microbes and blocks filters

Look and smell: dark yellow, a sour or varnish smell, sediment → gone off
Slightly stale: mix with about 4 times as much fresh fuel, try it in an unimportant engine first
Diesel: let it stand several days, take only the clear upper part, filter through fine cloth,
        drain off the water at the bottom
❌ Never use stale petrol for lamps, lighting fires or washing hands
```

For storing fuel see [Lighting and energy – Storing fuel safely](../07-everyday-living-skills/06-lighting-and-energy.md#storing-fuel-safely).

---

## 4. Petroleum and its products

### 4.1 Where fuel comes from

| Source | What you get | Difficulty | Notes |
|------|-----------|------|------|
| Wood, charcoal | Wood gas | ⭐⭐⭐ | Most realistic; see section 5 |
| Dung, straw | Biogas | ⭐⭐⭐ | Remove sulphur (pass over iron filings or rust); suits fixed engines |
| Grain, sugar cane, tubers | Alcohol | ⭐⭐⭐ | Competes with food; needs about 90%vol or more |
| Rapeseed, soya beans etc. | Vegetable oil | ⭐⭐ | Blend into diesel, warm it first; long use leaves carbon deposits |
| Coal | Coal gas, light tar | ⭐⭐⭐⭐ | By-products of coking works |
| Petroleum | Petrol, kerosene, diesel, lubricants, bitumen | ⭐⭐⭐⭐⭐ | Needs an oilfield and a refinery |

Vegetable oil is better kept for eating and lamps. 1 ha of rape gives only a few hundred kg of oil a year; a tractor burns that in ten days or so of work.

### 4.2 Where petroleum is found

```
Petroleum formed when ancient water life was buried underground and heated. It lies in porous
sandstone or limestone and needs an impermeable layer of rock above it.

Signs at the surface:
- Oil seeps: a coloured film on water; draw a stick across it
  → breaks into angular flakes: usually an iron oxide film, not oil
  → pulls apart and closes again like ribbon: may be oil
- black sticky bitumen in rock cracks, smelling of kerosene when the sun warms it
- bubbling springs whose gas burns (☠️ do not go close to light it)

Seeps in northern Shaanxi, Yumen, Sichuan and elsewhere in China were recorded in antiquity;
Shen Kuo of the Northern Song used the name shiyou ("rock oil") in the Dream Pool Essays,
and made ink from its soot
```

Deep wells can be sunk by the old **percussion drilling**: a heavy iron bit on a cable is lifted and dropped to smash the rock stroke by stroke, and the debris is lifted out in a bamboo tube. The salt-well workers of Zigong reached 1000 m this way, taking years for each well.

```
☠️ Oil and gas wells blow out, catch fire and may release hydrogen sulphide: a smell of bad eggs,
   which you can no longer smell at high concentration; a few breaths can kill
→ without experienced people and blowout-control gear at the wellhead, do not drill deep wells
  in oil and gas country
```

### 4.3 Fractional distillation: separating by boiling point

```
Crude oil is a mixture of hundreds of oils. Heated slowly, those with low boiling points turn to
vapour first; caught and cooled in stages, they give different products
```

| Product | Distils at (approx.) | Flash point (approx.) | Used for |
|------|-------------|----------|----------|
| Petrol | 40-200°C | 40°C below zero | Petrol engines; removing grease |
| Kerosene | 150-275°C | Over 38°C | Lamps, stoves, hot-bulb engines |
| Diesel | 200-350°C | Over 60°C (low-temperature winter grades over 45°C) | Diesel engines |
| Lubricating oil | Over 350°C, distilled under reduced pressure | Over 150°C | Machinery |
| Bitumen | Left in the still | — | Roads, waterproofing |

**Flash point**: the lowest temperature at which the vapour of an oil flashes when it meets a small flame. The lower the flash point, the more dangerous.

![Principle of batch distillation of crude oil: the lowest-boiling part comes off first; petrol, kerosene and diesel follow in turn, leaving heavy oil and bitumen in the still](../../images/crude-oil-fractions.svg)

*Figure: principle of crude oil distillation. Petrol flashes at about 40°C below zero and lights at ordinary temperatures; kerosene must flash above 38°C before it is fit for lamps*

```
Nineteenth-century refineries worked mainly for kerosene lamps; petrol was unwanted waste,
often poured away. Some dealers mixed cheap petrol into kerosene, lamps exploded and many
people burned to death; only then did countries lay down a flash point for kerosene.

→ Recognising kerosene with petrol in it: a strong petrol smell; a drop on paper dries quickly
  and leaves no mark
→ If in doubt do not burn it in a lamp; use it only in engines
```

### 4.4 Why you must not distil crude oil in a pot

```
✗ Petrol vapour is heavier than air: it leaks from joints, runs along the ground to the fire
  and flashes
✗ Crude oil contains water, which boils suddenly; the whole pot froths over and catches fire
✗ At the end the bottom cokes up, the iron burns through and hot oil falls into the fire
✗ The vapour may contain hydrogen sulphide

How factories do it: furnace and tanks far apart; vapour sealed in and condensed all the way;
no naked flame around; earth bunds round the tanks so leaks cannot run off; someone watching
the temperature
→ If you cannot meet these conditions, do not distil
```

### 4.5 What else a refinery does

```
Refining: acid and alkali washes remove smell and gum (only then was kerosene safe for lamps)
Cracking: heavy oil heated to about 450-500°C under pressure; long molecules break into short ones,
          more than doubling the petrol
Reforming: makes petrol less liable to knock
→ all need pressure-resisting steel, reliable instruments and explosion protection:
  late stages of rebuilding
```

For the chemistry of petroleum see [Advanced chemistry](../09-advanced-science-and-engineering/05-advanced-chemistry.md).

---

## 5. Running engines on wood

### 5.1 Principle

```
Wood burned in a furnace short of oxygen turns not into carbon dioxide and water but into
gas that will burn:

1. Drying layer: water leaves the wood
2. Pyrolysis layer: the wood turns to charcoal, giving off tar and gas
3. Burning layer: the little air let in burns part of the charcoal and tar, over about 1000°C
4. Reduction layer: carbon dioxide and steam pass through glowing charcoal and turn into
   carbon monoxide and hydrogen
```

| Component | Wood gas | Charcoal gas |
|------|--------|---------|
| Carbon monoxide (deadly, burns) | 17%-22% | 28%-32% |
| Hydrogen (burns) | 12%-20% | 4%-10% |
| Methane (burns) | 2%-3% | 0-2% |
| Carbon dioxide | 9%-15% | 1%-3% |
| Nitrogen (does not burn) | 50%-54% | 55%-65% |
| Calorific value | 5.0-5.9 MJ/m³ | 4.5-5.6 MJ/m³ |

Half of it is useless nitrogen, so the same engine loses power on wood gas.

### 5.2 The whole plant

![Wood gas system: downdraught gasifier, cyclone, cooler, filter, air mixing valve and engine, with a fan and flue for starting](../../images/wood-gas-system.svg)

*Figure: the gas is cleaned of dust, cooled and filtered, then mixed with air and drawn into the engine. The whole plant stands outdoors; at starting the gas goes up a high flue or is burned off*

| Part | What it does | Key points |
|------|--------|------|
| Gasifier (downdraught) | Air enters in the middle, gas leaves at the bottom | Tar has to pass the hottest layer to get out, so there is little tar; best for engines |
| Cyclone | Whirls the gas and throws out ash | Empty daily |
| Cooler | A row of pipes cooled by air or water | Cooler gas is denser and gives more power; drain the condensate |
| Filter | Dry sawdust, crushed maize cobs, cloth | Check daily; change when sticky |
| Mixing valve | Air and wood gas about 1:1 | Adjust slowly by hand for most power |
| Starting fan and flue | Draws the gas out when lighting up | Outlet high and downwind |

```
Suitable wood: matchbox-sized hardwood blocks with under 20% moisture
(half a year to a year under the eaves)
✗ Wet wood: the furnace stays too cool, tar pours out and gums up the valves
✗ Sawdust or shavings loaded loose: they block the draught
✗ Painted or preserved wood: poisonous
✓ Maize cobs and coconut shells also work
```

### 5.3 How much power is lost, how much wood is needed

```
Heat in the mixture: petrol about 3.8 MJ/m³, wood gas about 2.5 MJ/m³ → about 35% less
Resistance in the pipes takes another 10% or so:  0.65 × 0.9 ≈ 0.6
→ a petrol engine with its compression unchanged keeps only about six tenths of its power
  the 1.65 kW engine above gives about 1 kW

Wood used (gasifier about 70% efficient, engine about 20%):
  3.6 ÷ 0.20 ÷ 0.70 ÷ 14 ≈ 1.8 kg/kWh
  about 3 kg of dry wood replaces 1 L of petrol

Keep below about 2500 r/min: wood gas burns slowly and cannot keep up
```

A petrol engine can run entirely on wood gas. A diesel fires by compression, which will not light wood gas, so **keep about 10%-20% diesel for ignition** and replace the rest with wood gas; with no diesel at all, it must be converted to spark plugs.

### 5.4 Operating sequence

```
Starting:
1. Check all lids and gaskets, empty ash and condensate
2. Open the furnace lid for a few minutes to clear the gas left from last time
   ⚠️ a cold furnace holds leftover gas and air; lighting it straight away explodes
3. Put a layer of charcoal below and wood blocks above; start the fan drawing outwards
4. Light through the air inlet
5. After 10-20 minutes test at the outlet with a torch on a long pole: only a steady,
   smokeless flame is good enough
   ⚠️ stand to the side; put a water seal before the outlet so the flame cannot run back
   into the filter
6. Start the engine first, then slowly open the gas valve and adjust the air

Refuelling: stop or reduce load; keep your face away when opening the lid; let the gas inside
burn off before tipping in wood

Stopping:
1. Close the gas valve; let the remaining gas go up the high flue or burn off
2. The hot furnace goes on making gas for hours → never push it into a garage or shed
3. Close every air inlet to smother it
```

### 5.5 Carbon monoxide

| Carbon monoxide in air | What happens |
|---------------|--------|
| 0.02% | Possibly headache after 2-3 hours |
| 0.08% | Headache, dizziness, nausea in 45 minutes; possible collapse in 2 hours |
| 0.16% | Headache and nausea in 20 minutes; possible death in 2 hours |
| 0.32% | Headache and dizziness in 5-10 minutes; danger of death in 30 minutes |
| 1.28% | Unconscious in 1-3 minutes, danger of death |

```
Wood gas is about 20% carbon monoxide, over 15 times the last line of the table:
a small leak into a closed room kills within minutes

✓ The whole plant in the open, at most under a roof
✓ In normal running the engine sucks, so leaks draw air in;
  gas leaks out only when starting, refuelling and stopping → these are the most dangerous steps
✓ Two people present: one operates, one watches from upwind
✓ If you have a carbon monoxide alarm, wear it
❌ If someone falls down in a shed, do not rush in: open up, ventilate and cut off the gas first,
   then rescue
```

---

## 6. Building your own: the hot-bulb engine

### 6.1 Why this one

![Construction of a hot-bulb engine: an iron bulb on the cylinder head is heated by a blowlamp; fuel sprayed into it vaporises and fires, pushing the piston, and the flywheel stores energy](../../images/hot-bulb-engine.svg)

*Figure: hot-bulb engine. Before starting, a blowlamp heats the bulb to dull red; once running, each firing keeps the bulb hot and the lamp can be taken away*

| Type | Ignition | Hardest part | Building it yourself |
|------|------|-----------|--------|
| Gas engine | Spark or hot tube | Valves, ignition | ⭐⭐⭐⭐ Possible, but tied to a gas supply |
| Hot-bulb engine | Red-hot iron bulb | Cylinder, piston rings | ⭐⭐⭐⭐ Most suitable: no electricity, not fussy about oil, low compression |
| Petrol engine | High-voltage spark | Magneto, spark plug, carburettor | ⭐⭐⭐⭐⭐ |
| Diesel engine | Heat of compression | Injection pump: plunger clearance about 0.002-0.004 mm | ⭐⭐⭐⭐⭐ Needs precision grinders |

```
A hot-bulb engine compresses only about 3-5 times; pressure is low, and thicker iron castings
will stand it; fuel is sprayed into the bulb at low pressure, so the pump needs nothing like
the accuracy of a diesel's.
It burns kerosene, diesel, filtered vegetable oil and light tar.
The price: only about 12% efficient, very heavy, and over ten minutes of blowlamp to start.
A two-stroke hot-bulb engine has not even valves: the piston itself uncovers and covers holes
in the cylinder wall
```

### 6.2 Worked example: a two-stroke hot-bulb engine of about 4 kW

```
Bore 150 mm, stroke 180 mm, 400 r/min, p = 0.2 MPa

swept volume V = 0.785 × 0.15² × 0.18 ≈ 0.0032 m³ (3.2 L)
working strokes per second N = 400 ÷ 60 ≈ 6.7 (two-stroke: one every turn)
power P = 200000 × 0.0032 × 6.7 ≈ 4.2 kW
Compare a real engine: the German Lanz HL hot-bulb tractor of 1921, bore 190 mm, stroke 220 mm,
  420 r/min, about 9 kW → working backwards, p ≈ 0.2 MPa, the same as taken here

mean piston speed = 2 × 0.18 × 400 ÷ 60 = 2.4 m/s ✓ (keep below about 4 m/s)

greatest push (taking 2.5 MPa at firing):
  piston area 0.0177 m² × 2500000 Pa ≈ 44 kN (the weight of about 4.5 t)
  → size crankshaft, rod and head bolts for this force, with a safety factor of at least 5

cylinder wall (allowable stress of cast iron about 20 MPa):
  2.5 × 150 ÷ (2 × 20) ≈ 9.4 mm
  → cast it over 15 mm: allowance for boring and for casting flaws

fuel (12% efficient): 3.6 ÷ 0.12 ÷ 43 ≈ 0.70 kg/kWh → about 3 kg/h

cooling: about 30% of the fuel's heat goes into the cooling water = 4.2 ÷ 0.12 × 0.3 ≈ 10.6 kW
  → an open hopper cools by evaporation; top up about 15 kg of water an hour

flywheel: 0.9 m across → rim speed = 3.14 × 0.9 × 400 ÷ 60 ≈ 19 m/s ✓
  keep cast-iron rims below about 25-30 m/s
```

### 6.3 Points in construction

```
1. Cylinder: sound grey cast iron, bored round within 0.05 mm, then honed with stones
   → accuracy level 2-3, about the same as a small steam engine
2. Piston: cast iron, about 0.15-0.2 mm smaller than the bore (it expands with heat)
3. Piston rings: 3-4, gaps staggered
   → stricter than in a steam engine: if it leaks there is no compression and it never fires
4. Hot bulb: cast iron or cast steel, even wall, bolted to the head; a consumable, cast several
5. Crankshaft: forged steel, turned then ground; bronze bearings at both ends
6. Fuel pump: small plunger pump worked by an eccentric; adjustable stroke controls the speed
7. Flywheel: cast in one piece, balanced; hub fixed with a key
8. Hydraulic test: cylinder and bulb filled with water at 1.5 times the highest pressure;
   no leaks before any firing
```

For casting and boring cylinders see [Steam engine principles and construction](05-steam-engine-principles-and-construction.md); for machine accuracy see [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md).

### 6.4 Ways to ignite

```
Hot bulb: an iron bulb heated to dull red
Hot tube: a small closed tube set in the head and kept red by a lamp outside;
          on compression the mixture is squeezed in and lights
Low-voltage break spark: two contacts in the cylinder snap apart; battery and coil draw a spark
   → only ten or twenty V, but the contacts need frequent cleaning
High-voltage spark plug: an induction coil or magneto gives over 10000 V
   → porcelain insulation and enamelled wire are the difficulty; salvaged plugs last a long time
```

### 6.5 Lubrication

```
Without good oil an engine seizes within hours
- Salvaged engine oil: let it settle for days, take the top, filter through cloth
  → only for slow, unimportant machines
- Castor oil: stands heat well, used in early engines; gums up, so strip and clean often
- Tallow, lard: turn acid and corrode; only for slow bearings
- Rapeseed oil: all right for slow bearings; cokes in a hot cylinder
```

### 6.6 First trial run

```
1. Stand clear of the plane of the flywheel; sand and a dry-powder extinguisher to hand
2. Turn over by hand several times: nothing binding, nothing touching
3. Fill with cooling water and oil; heat the bulb 10-15 minutes to dull red
4. Pump fuel once or twice and swing the flywheel
5. Once running, take the lamp away; run light and slow for half an hour, feeling the bearings
   every 5 minutes (after stopping)
6. Add load gradually, no more than half on the first day
7. To stop: shut off the fuel and let the bulb cool
```

---

## 7. Common faults

| Symptom | Usual cause | What to do |
|------|---------|--------|
| Does not fire at all | No compression, no fuel, no ignition | Check in the order "compression, fuel, ignition" |
| Black smoke | Too much fuel, too little air, overload | Clean the air filter, reduce fuel |
| Blue smoke | Burning engine oil: worn piston rings | Replace rings |
| White smoke, water level falling | Cooling water leaking into the cylinder | Stop; check gasket and cracks |
| Loud knocking | Firing too early, compression too high, loose bearings | Reduce load; stop and check bearings |
| Overheating | Short of water, scale, slack belt | Stop and let it cool before opening the cap: hot water sprays out |
| Losing power on wood gas | Blocked filter, wet wood | Change filter material, use dry wood |
| Valves stuck | Tar | Take out and wash in hot alkaline water; raise furnace temperature |
| Speed hunting up and down | Governor sticking, water in the fuel | Clean, drain the water |

---

## 8. Difficulty, risk and labour

| Item | Difficulty | Risk | Prerequisites |
|------|------|------|------|
| Repairing small existing engines | ⭐⭐ | ☠️☠️ | Tools, spares |
| Wood gas producer | ⭐⭐⭐ | ☠️☠️☠️☠️ | Sheet iron, welding or riveting, open ground |
| Building a hot-bulb engine | ⭐⭐⭐⭐ | ☠️☠️☠️ | Boring mill, iron castings, piston rings |
| Building a diesel engine | ⭐⭐⭐⭐⭐ | ☠️☠️☠️ | Precision grinders, alloy steel |
| Drilling and refining oil | ⭐⭐⭐⭐⭐ | ☠️☠️☠️☠️☠️ | Oilfield, steel tube, chemicals, fire-fighting |

```
Labour (approx.): 2-3 people to repair old engines; a wood gas vehicle needs one person just for
the furnace; to build a hot-bulb engine, another 5-10 people for 1-2 years on top of an existing
machine shop
```

---

## 9. Checklists

### Before starting

- [ ] In the open air, no dwellings downwind
- [ ] Enough engine oil and cooling water, clean filters
- [ ] Guards on belts and flywheel, cuffs and hair tucked away
- [ ] You know how to stop it at once and have tried it
- [ ] Extinguisher or sandbox to hand

### On wood gas

- [ ] Cold furnace ventilated before lighting
- [ ] Wood dry and even in size
- [ ] Outlet high, downwind, with a water seal
- [ ] Two people present
- [ ] After stopping, the furnace stays outdoors until quite cold

### Every week

- [ ] Change or wash filter material, empty ash and tar (not into ditches)
- [ ] Check for leaks: brush joints with soapy water
- [ ] Record running hours, fuel used and repairs

---

## Related chapters

- ⏮️ [Power systems and applications](11-power-systems-and-applications.md) - Small grids, whose generators an engine can drive
- ⏭️ [Radio and vacuum tubes](14-radio-and-vacuum-tubes.md) - From the crystal set to amplification and communication
- 🔗 [Thermodynamics and engines – Internal combustion engines](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#5-internal-combustion-engines) - Four-stroke cycle, substitute fuels
- 🔗 [Steam engine principles and construction](05-steam-engine-principles-and-construction.md) - Cylinders, piston rings, crankshafts, governors
- 🔗 [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md) - Boring mills and accuracy levels
- 🔗 [Coal and coke](03-coal-and-coke.md) - Coal gas, coal tar, producer gas
- 🔗 [Generators and motors](10-generators-and-motors.md) - Matching prime mover and generator
- 🔗 [Lighting and energy – Biogas](../07-everyday-living-skills/06-lighting-and-energy.md#biogas) - Safety of biogas digesters
- 🔗 [Making disinfectants](../06-pharmaceuticals/01-disinfectants.md) - Fermenting and distilling alcohol
- 🔗 [Vehicles, boats and roads](../07-everyday-living-skills/18-vehicles-boats-and-roads.md) - Transport without fuel

---

**Remember: the engine stays outdoors, the furnace stays outdoors, hands stay off the flywheel. Repair old ones first, burn wood next, and only last of all build your own.**
