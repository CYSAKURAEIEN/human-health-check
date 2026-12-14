# Water Wheels, Windmills and Early Mechanisation

> **The earliest factories of the first industrial revolution ran not on steam but on rivers. A stream with a fall and a wooden water wheel can do the work of dozens of people, without eating or sleeping**

## ⚠️ Safety and what this chapter is for

Water wheels and windmills look slow, but they are far stronger than people: a water wheel turning only a few times a minute can have a torque of several thousand N·m on its shaft, enough to drag a person into the gears and crush them.

- ☠️ **Drowning**: the water in channels, forebays and wheel pits runs fast, with undercurrents and gratings below; a person who falls in is sucked against the sluice gate or under the wheel → put railings along channels and covers over sluice openings, and keep children away. For drowning first aid, see [Acute Symptoms - Drowning](../01-first-aid-and-family-health/05-acute-symptoms.md#drowning)
- ☠️ **Being caught in machinery**: gears, shafts, belts and cams catch sleeves, hair and scarves → put wooden guards over gears; before any repair **first shut the sluice to cut off the water, brake the windmill and hang a tag** — not "let it turn a bit slower". For crush injuries, see [Bone and Joint Injuries - Crush injuries](../01-first-aid-and-family-health/03-bone-and-joint-injuries.md#crush-injury)
- ☠️ **Dam failure**: once a weir across a river is washed out, the houses and people downstream are swept away in an instant → a dam built by amateurs is **no more than about 2 m high**, must have a spillway, and nobody lives downstream of it
- ☠️ **Windmills**: the tips of turning sails can move at more than ten metres a second and can knock a person off the tower; in a gale an uncontrolled windmill can overturn the whole mill house; climbing the tower for repairs risks falls
- 🔥 **Mill fires and dust explosions**: dry bearings and the wooden brake of a windmill can catch fire from friction and ignite flour dust; see [Grain and Oil Processing - Dust explosions](../07-everyday-living-skills/14-grain-and-oil-processing.md#dust-explosions)
- ⚙️ **Tilt hammers and saws**: each blow of a water-powered tilt hammer carries several hundred joules, and a saw blade never stops moving → mark out the working area; one person operates, one person watches the sluice

```
What this chapter is for:
- The basic formulas for water and wind power are given elsewhere (see the
  links below); this chapter goes as far as designing and building with your
  own hands: how to measure flow and fall, how big to make the wheel, how to
  choose gears, how to build the channel, what machines it can drive
- Use what already exists first: rolling bearings, gears, chains, car rear
  axles (the differential is a ready-made right-angle gearbox), steel pipe and
  sections from the ruins are much better than anything made of wood. This
  chapter describes how to start from wood and iron once those have run out
- Building weirs and diverting rivers affects the water supply and safety of
  everyone downstream; talk to the people downstream before starting work
- If someone is injured: first shut the sluice and stop the machine, then
  rescue the person and call 120
```

For the basic formulas of water and wind power, see [Physics - Water power: water wheels and water mills](../08-basic-science/02-physics.md#33-water-power-waterwheels-and-watermills) and [Thermodynamics and Engines - Water, wind and animal power](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#8-water-wind-and-animal-power); for gears, bearings, cranks and other machine elements, see [Engineering Mechanics and Materials - Machine elements](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#11-machine-elements).

---

## 1. Why water and wind come first

### 1.1 The main power sources before steam

```
Orders of magnitude of continuous power (long periods of work):
- One adult:                              about 75-100 W
- One ox or horse:                        about 300-750 W
- A small water mill (horizontal wheel):  about 0.5-2 kW
- A village-sized overshot water wheel:   about 2-10 kW
- A traditional European windmill:        about 5-20 kW (when there is wind)
- A large water wheel (over 10 m across): about 20-50 kW, a few larger

People and animals have to eat: a person eats about 1 kg of grain a day,
a horse needs even more feed and fodder.
The "fuel" of water wheels and windmills is free; they only need maintenance.
```

Historically, water wheels and windmills were in use for more than a thousand years before the steam engine:

- China already had the water-powered trip hammer (*shuidui*, for husking rice) in the Western Han; in the Eastern Han, Du Shi (around AD 31) blew iron furnaces with the water-powered bellows (*shuipai*); Wang Zhen's *Treatise on Agriculture* (*Nongshu*, 1313) of the Yuan dynasty records dozens of water-powered machines, including the large water-driven spinning frame, the water mill and the noria
- England's land survey of 1086 recorded about 5600 water mills, on average one for every few hundred people
- Windmills appeared in Europe in the 12th century; the Dutch used windmills to drain large areas of lowland, and also to saw timber, press oil and make paper
- In 1759 the British engineer Smeaton experimented with models and showed that an overshot wheel was about twice as efficient as an undershot wheel — the first time a power machine was improved by experiment
- In 1771 Arkwright built a water-powered spinning mill at Cromford in England, usually taken as the start of the factory system. Until the 1830s most textile mills in Britain and America still ran on water power

**Conclusion**: the steam engine was developed to solve "places without rivers, the low-water season, and the need for more power". When rebuilding, if there is a river, use the river first.

### 1.2 The rebuilding route

```
Step 1: A small horizontal water mill or an undershot wheel driving a
        millstone directly
        Prerequisites: carpentry, a stone mill (see Grain and Oil Processing),
                       a few people, a month or two
        Output: flour no longer milled by human pushing

Step 2: Overshot or breastshot wheel + wooden gears + low weir and channel
        Prerequisites: levelling, good carpentry, a little ironwork
                       (journals, hoops, pins)
        People and time: about ten people, one dry season (a few months)
        Output: 2-10 kW; one shaft can drive a mill, saw, hammer and bellows

Step 3: One water wheel driving several machines: cams, cranks, line shafts
        Output: water-powered tilt hammers, sawmills, blowing, pumping;
                the "workshop" becomes a "works"

Step 4: Going over to iron: cast-iron shafts, cast-iron gears, iron-plate buckets
        Prerequisites: able to cast iron pieces of tens to hundreds of kg
                       (see part 05 and Scaling Up Iron and Steel in this part)
        Output: more durable and larger wheels; higher speed and precision;
                can drive lathes and spinning machines

Step 5: Water-powered factories and water turbines
        Prerequisites: precision machine tools, standard parts, more workers
        Output: spinning mills; with copper wire and magnets, electricity can
                be generated directly from water power
```

**Bottlenecks**: the bottleneck of step 2 is **hydraulic works** (the weir and channel take most of the work); the bottleneck of step 4 is **cast iron**; the bottleneck of step 5 is **machine tools and organisation**. For the overall route, see [Overview and Roadmap](00-overview-and-roadmap.md) and the [Technology Rebuilding Roadmap](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md).

### 1.3 Shortcuts you can copy

```
✓ Go straight to overshot or breastshot; there is no need to start with the
  inefficient undershot wheel (Smeaton has already done the experiment)
✓ Design from the start for "one wheel, one main shaft, several machines";
  leave room on the main shaft for gears and cams
✓ Use tooth numbers with no common factor (see 7. Transmission): wear is even
  and life is much longer
✓ Fit a windmill from the start with a tail vane or fantail so it turns into
  the wind by itself, and with sails that can be reefed
✓ Know about the centrifugal governor: 18th-century windmills already used it
  to adjust the gap between millstones automatically, before the steam engine
✓ With steel plate and welding, a cross-flow turbine can be made directly
  (see 3.6), much smaller than a wooden water wheel
```

---

## 2. Calculating water power

### 2.1 The power formula

```
Water power P (W) = 1000 × 9.8 × Q × H × η
                  ≈ 9800 × Q × H × η

  Q: flow, m³/s (1 m³/s = 1000 L/s)
  H: effective fall (head), m (height difference from the inflow water surface
     to the outflow water surface)
  η: efficiency (undershot about 0.2-0.3, breastshot about 0.45-0.65,
     overshot about 0.6-0.8)
  1000 kg/m³ is the density of water, 9.8 m/s² is the acceleration of gravity

Why this formula:
  Mass of water falling each second = 1000 × Q (kg)
  This water falls H metres, releasing potential energy = mass × 9.8 × H (J)
  The energy released each second is the power
```

**Worked example**: a stream with a low-water flow of 30 L/s (0.03 m³/s), where a fall of 4 m can be obtained, with an overshot wheel (efficiency taken as 0.65):

```
P = 9800 × 0.03 × 4 × 0.65 ≈ 760 W
→ about the same as 8-10 people pushing a mill continuously. Enough for a
  small millstone, not enough for a tilt hammer
→ For more power: increasing the fall (making the channel longer) is easier
  than finding more water
```

### 2.2 Measuring flow

**Method 1: the volume method** (small streams, flow below about 20 L/s)

```
1. Find a narrow place; with boards, stones and mud, lead all the water into
   one pipe or wooden trough
2. Catch the water in a bucket of known volume and time it
3. Flow = volume of the bucket ÷ time to fill
Example: a 20 L bucket fills in 4 s → 5 L/s
Measure three times and take the average
```

**Method 2: the float method** (larger streams and rivers)

```
1. Choose a stretch about 10-20 m long that is fairly straight with an even
   cross-section
2. Stretch a rope across at each end as a mark
3. Measure the width and depth at several cross-sections (depth every 0.5 m)
   and work out the average cross-sectional area A (m²)
4. Put a half-submerged float (a block of wood, a bottle half full of water) in
   mid-stream and time it between the two ropes
   → surface velocity v = distance ÷ time; measure five times and average
5. Average velocity ≈ surface velocity × 0.8 (water near the bed and the banks
   moves more slowly)
6. Flow Q = 0.8 × v × A

Example: river 2 m wide, average depth 0.3 m → A = 0.6 m²; the float takes
  37 s over 15 m → v ≈ 0.4 m/s
  Q ≈ 0.8 × 0.4 × 0.6 ≈ 0.19 m³/s
```

**Method 3: the sharp-crested weir** (most accurate for long-term monitoring)

```
1. Lay a board across the stream with a rectangular notch (width b) in the
   middle; bevel the edges of the notch to a thin edge
2. All the water flows through the notch; downstream of the notch the water
   must fall freely (not be drowned by the water below)
3. At a distance upstream of about 4 times the head, measure the depth of water
   above the bottom of the notch, h (m)
4. Flow Q ≈ 1.8 × b × h^1.5 (m³/s, b and h both in m)

Example: notch 0.5 m wide, head 0.15 m
  h^1.5 = 0.15 × √0.15 ≈ 0.058
  Q ≈ 1.8 × 0.5 × 0.058 ≈ 0.052 m³/s, i.e. about 52 L/s

✓ Fix a graduated staff upstream; afterwards one glance a day tells you the
  flow, and writing it down gives a record of the whole year
```

![Measuring flow: left, the float method (time the float between two ropes, Q = 0.8 × v × A); right, the sharp-crested weir (measure the head h about 4 times the head upstream, Q ≈ 1.8 × b × h^1.5)](../../images/flow-measurement.svg)

*Figure: the float method is simple; for long-term monitoring use a sharp-crested weir with a graduated staff upstream, read every day*

### 2.3 Measuring the fall

The fall is found by levelling; for the method, see [Surveying and Mapping - Levelling](../08-basic-science/08-surveying-and-mapping.md#4-levelling).

```
What you need to measure: the height differences between three points —
the water surface at the intake → at the wheel → where the tailrace water
rejoins the river
- The slope of a river itself is generally about 1/100-1/1000 (mountain
  streams are steeper)
- A channel needs a slope of only about 1/1000-1/2000
→ Go some way upstream, build a low weir there to divert the water, and let
  the channel follow the contour slowly; the river drops further and further
  while the channel hardly drops, so by the time it reaches the wheel it has
  "saved up" a fall

Example: river slope 1/200, channel slope 1/1500, channel 400 m long
  River drops 400 ÷ 200 = 2.0 m
  Channel drops 400 ÷ 1500 ≈ 0.27 m
  Fall saved up ≈ 2.0 - 0.27 ≈ 1.7 m, plus the rise in water level from the
  low weir
```

### 2.4 Design for the low-water season

```
- Flow varies greatly with the season: in a mountain stream high water and
  low water can differ more than tenfold
- Observe for at least a whole year, recording the flow once a week
  (a weir is most convenient)
- Design the wheel for "the flow reached about nine tenths of the time in a
  year"; the extra water in the high-water season goes out by the spillway
- Winter freezing in the north: either stop the wheel, or house it to keep it
  warm and keep the water running
- Without a year's records: measure once at the lowest point of the dry
  season and design for that; better too small than too big
```

---

## 3. Types of water wheel and how to choose

![Sections of four kinds of water wheel compared: undershot, water rushes past underneath (fall about 0.5-2 m); breastshot, water enters at axle height and is held by the breast wall (about 1.5-4 m); overshot, water falls into buckets at the top (about 3-10 m); horizontal wheel, a chute drives water at a horizontal runner and the vertical shaft drives the mill directly](../../images/water-wheel-types.svg)

*Figure: the greater the fall, the more the wheel can use the weight rather than the impact of the water, and the higher the efficiency*

### 3.1 Undershot (water rushes past underneath)

```
Principle: uses only the impact (kinetic energy) of the flowing water,
  which pushes the paddles along
Suited to: very small falls (about 0.5-2 m) with large flow, or placed
  directly in the river
Efficiency: flat paddles about 20-30%; curved vanes (Poncelet type, 1820s)
  about 55-65%
Construction: the simplest — a ring of flat paddles (8-24) mounted on spokes
Best speed: paddle speed about 0.4-0.5 times the velocity of the incoming water

Velocity of incoming water v ≈ √(2 × 9.8 × head)
Example: head across the sluice gate 0.8 m → v ≈ √15.7 ≈ 4 m/s
  Take a paddle speed of about 1.8 m/s; a wheel 3 m across
  → 1.8 × 60 ÷ (3.14 × 3) ≈ 11 turns a minute

Variants:
- Ship mill (floating mill): an undershot wheel between two boats, anchored
  where the river runs fast; works whether the water rises or falls
- Noria: an undershot wheel with bamboo tubes tied to its rim, lifting water
  onto the bank as it turns (see 8.5)
```

### 3.2 Breastshot (water enters near axle height)

```
Principle: water enters between the vanes at about axle height (or slightly
  lower), held in by a curved wall close to the rim (the breast wall);
  the water presses down by its weight
Suited to: falls of about 1.5-4 m, medium to large flow
Efficiency: about 45-65%
Key point: the gap between breast wall and vanes must be small, about 1-2 cm,
  or the water leaks away through it
  → build the breast wall of stone faced with mortar, or of boards;
    repair it as it wears
Diameter: about twice the fall
```

### 3.3 Overshot (water falls into buckets from the top)

```
Principle: water falls into the buckets just past the top of the wheel, and
  its weight turns the wheel
Suited to: falls of about 3-10 m, smaller flows (tens to hundreds of L/s)
Efficiency: about 60-80%, the highest of wooden water wheels
Diameter: about the fall minus 0.2-0.5 m (leaving height for the trough
  and the tailwater)
Rim speed: about 1-1.5 m/s (any faster and the water is thrown out of
  the buckets)
Speed: very slow, generally 4-12 turns a minute

Drawbacks: needs a larger fall, a longer channel and a raised trough;
  once the tailwater rises to the bottom of the wheel (in floods), drag is
  high and efficiency drops sharply
```

### 3.4 Horizontal wheel

```
Principle: a horizontal runner at the bottom of a vertical shaft; water rushes
  from a sloping chute at the vanes, and the vertical shaft drives the
  millstone above directly
Suited to: mountain streams, falls of about 1.5-4 m, flows of tens of L/s
Efficiency: about 15-30%
Advantages: no gears, the simplest construction; one or two people can make
  one in a month; this is the first water-powered machine for mountain areas
  and small villages
Speed: runner about 1 m across, about 60-120 turns a minute, directly driving
  a small millstone about 0.6-0.8 m across
```

### 3.5 How to choose

| Conditions | First choice | Efficiency | Difficulty |
|------|------|------|------|
| Fall under 1.5 m, plenty of water | Undershot, ship mill | About 20-30% (curved vanes up to about 60%) | ⭐⭐ |
| Fall 1.5-4 m, moderate water | Breastshot | About 45-65% | ⭐⭐⭐ |
| Fall 3-10 m, little water | Overshot | About 60-80% | ⭐⭐⭐ |
| Mountain stream, milling only | Horizontal wheel | About 15-30% | ⭐⭐ |
| Fall over 10 m, little water | Impulse turbine (later) | About 70-85% | ⭐⭐⭐⭐⭐ |
| Fall 2-30 m, steel plate and welding available | Cross-flow turbine | About 60-75% | ⭐⭐⭐⭐ |

### 3.6 The road ahead: water turbines

```
Wooden water wheels are big and slow: a 2.5 kW overshot wheel is nearly 4 m
across and turns only 6 times a minute.
Water turbines are much smaller and faster and suit generators, but demand
much more of materials and machining:

- Reaction turbines (Fourneyron, 1827; later the Francis turbine): need guide
  vanes and runners that are cast and accurately machined
- Impulse turbines (Pelton, about 1880): water under high pressure jets from a
  nozzle at spoon-shaped buckets on the runner; most efficient at falls of
  tens of metres or more; need pressure pipes and castings
- Cross-flow turbines (Banki type): the runner is a ring of curved steel strips
  welded between two round plates; the water passes through the runner twice
  across its rim; can be made from steel plate, steel pipe and welding with
  little demand on machining precision — the most realistic small hydro plan
  once steel is available

These belong to the "precision machine tool" and "generator" stages; see the
later chapters of this part
```

---

## 4. Designing and building an overshot water wheel

### 4.1 Design calculation (complete worked example)

Conditions: reliable low-water flow 0.1 m³/s (100 L/s), fall available at the wheel 4 m.

```
1. Diameter
   D ≈ H - 0.4 = 3.6 m (about 0.2 m left above for the trough, about 0.2 m
   below for the tailwater)

2. Rim speed and rotational speed
   Take rim speed v = 1.2 m/s
   Speed n = 60 × v ÷ (π × D) = 72 ÷ 11.3 ≈ 6.4 r/min

3. Velocity of water leaving the trough
   The water must move a little faster than the buckets to fall in cleanly;
   take about 2 m/s
   Head needed h = v² ÷ (2 × 9.8) = 4 ÷ 19.6 ≈ 0.2 m
   → the water surface at the end of the trough is about 0.2 m above the
     point where water enters the buckets

4. Number of buckets
   Bucket spacing (along the rim) about 0.3 m
   Number ≈ π × 3.6 ÷ 0.3 ≈ 38 → take 36 (choose a number divisible by 6 or
   8 spokes; 36 goes with 6 sets of spokes)

5. Bucket depth and wheel width
   Radial depth of bucket d ≈ 0.3 m (about 1/12 of the diameter)
   Buckets are filled only to about 1/3 (too full and they spill before
   reaching the lower half)
   Water the buckets can take per second ≈ v × b × d × 0.3
   b = Q ÷ (v × d × 0.3) = 0.1 ÷ (1.2 × 0.3 × 0.3) ≈ 0.93 m
   → take a wheel width (between the shrouds on each side) of about 1 m

6. Power
   P = 9800 × 0.1 × 4 × 0.65 ≈ 2.5 kW
   → about the same as 25-30 people working continuously

7. Torque on the shaft
   Angular velocity ω = 2π × n ÷ 60 = 2 × 3.14 × 6.4 ÷ 60 ≈ 0.67 rad/s
   Torque T = P ÷ ω = 2500 ÷ 0.67 ≈ 3700 N·m
   → this is why gears are used to raise the speed: a millstone needs over
     a hundred turns a minute

8. Weight and shaft
   A wooden wheel weighs about 1.5-3 t; the water in the buckets about 0.4 t
   Wooden shaft (oak or another hardwood) about 0.35 m across, bearings about
   2 m apart
   Load in the middle about 25 kN; maximum bending moment ≈ 25 × 2 ÷ 4
   ≈ 12.5 kN·m
   Section modulus ≈ π × 0.35³ ÷ 32 ≈ 0.0042 m³
   Bending stress ≈ 12.5 kN·m ÷ 0.0042 m³ ≈ 3 MPa
   The bending strength of hardwood along the grain is tens of MPa; wet and
   under repeated load, use about 10 MPa; factor of safety about 3 — acceptable
```

For factors of safety and the strength of timber, see [Engineering Mechanics and Materials - Factor of safety](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#34-safety-factors) and [Timber](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#107-timber).

![Dimensions of the overshot wheel worked example: fall 4 m, diameter 3.6 m, about 0.2 m left above and below for the trough and the tailwater, about 6.4 turns a minute; side view: wheel about 1 m wide, shaft about 0.35 m across, bearings about 2 m apart; 36 buckets](../../images/overshot-wheel-design.svg)

*Figure: designed for a low-water flow of 0.1 m³/s; power about 2.5 kW*

### 4.2 Structure and materials

```
Main shaft: a single hardwood log (oak, elm, pagoda tree, Mongolian oak),
  hewn to an octagon, with iron hoops at both ends against splitting
  Iron journals inserted at both ends (see 4.4)
Spokes (arms): two ways of doing it
  - Through-shaft: spokes pass through square holes cut in the shaft; simple,
    but weakens the shaft and rots easily
  - Clasp-arm: four timbers cross in pairs, clasping a square frame round the
    square shaft, tightened with wooden wedges
    → does not weaken the shaft and lets you true the wheel; recommended
Shrouds (the ring boards on each side): built of curved board segments in two
  layers with staggered joints, fixed with wooden pins and iron nails
Buckets: between the two shrouds, fit sloping bottom boards and divider boards
  to form a series of buckets; nail a ring of "sole boards" round the inner
  side to close them, or the water leaks out through the inside of the wheel
Materials (for the example above): hardwood about 3-5 m³, ironwork (hoops,
  nails, bolts, journals) about 100-200 kg

Timber: choose straight-grained hardwood; buckets and shrouds are wetted and
  dried all year round and rot most easily; use water-resistant woods (oak,
  elm, Chinese fir); once built, keeping them wet all year lasts longer than
  letting them dry out from time to time
```

### 4.3 Construction steps

```
Preparation (a year ahead): choose, fell and air-dry the timber; at the same
time observe the flow and measure the fall

1. Main shaft: hew it to an octagon, round off both ends, and shrink on hot
   iron hoops (heat, put on, douse with water so they shrink tight)
2. Cut holes in the centre of each end and fit the iron journals, fixed with
   iron wedges and hoops;
   ⚠️ The two journals must be concentric: find the centres with a stretched
      line and cross lines on each end
3. Set the shaft on temporary trestles with the journals in wooden troughs so
   it can turn
4. Fit the arms and shrouds: one side first; fix a "trammel rod" to the shaft
   (one end fixed to the shaft), turn it round and check the distance of each
   part of the shroud from the shaft centre; keep the error within about 1 cm
5. Fit the shroud on the other side; check with the same trammel that both
   sides are parallel
6. Fit the buckets at equal spacing: measure the rim circumference with a cord,
   divide by the number of buckets, and mark each position
   → fit a few symmetrical ones first, then the rest, so errors do not build up
7. Fit the sole boards and check for leaks
8. Static balance: with the wheel empty, it should stay put in any position and
   should not always come to rest with the same place at the bottom; whichever
   part always ends up at the bottom is heavy — add a counterweight opposite,
   or pare that part down
9. Lift into place (see 4.6)
```

For basic woodworking, see [Woodworking and Tool Maintenance](../07-everyday-living-skills/09-woodworking-and-tool-maintenance.md); for joints, see [Woodworking and Tool Maintenance - Simple joints: the mortise and tenon](../07-everyday-living-skills/09-woodworking-and-tool-maintenance.md#a-simple-mortise-and-tenon-the-right-angle-joint).

### 4.4 Journals and bearings

```
Journal: an iron pin inserted in each end of the wooden shaft; the part that
  sticks out is the cylindrical running surface
  - Wrought or cast iron, about 8-12 cm across (10 cm in the example above),
    exposed part about 15 cm long
  - The inserted part is made with cross-shaped fins; once driven into the
    wooden shaft, tighten with iron wedges and hoop the outside
  - The exposed part must be as round and smooth as possible; finish it with
    file and sandstone

Bearing blocks (bearing shells):
  - Hardwood blocks (soaked in oil): cheap; the pressure must be low, about
    10 N per cm² or less (about 1 MPa)
  - Stone blocks (fine sandstone, granite) with a semicircular groove cut in:
    durable, not harmed by water, very common in history
  - Bronze shells: best, can take several MPa, but use up copper

Checking the pressure (example above):
  Load on each bearing about 15 kN
  Bearing pressure = load ÷ (journal diameter × bearing length)
  = 15000 N ÷ (10 cm × 15 cm) = 10 N/cm²
  ≈ 1 MPa → hardwood just about, stone and bronze better
```

For lubrication, see [7.6 Lubrication](#76-lubrication).

### 4.5 Trough and sluices

```
Trough (carrying water to the top of the wheel): a board trough or a
  hollowed-out log, the inside coated with pitch, rosin or mortar against leaks
  - The outlet at the end is about as wide as the wheel; below the outlet fit
    a sluice board that can be set to different openings
  - The bottom of the trough can be a little steeper than the channel
  - The end must reach about 1/6 of a turn past the top of the wheel, so the
    water falls into buckets on the descending side
Control sluice: a gate upstream on the trough that can shut completely and
  send the water away by a side bypass
  → this is the only means of starting, stopping, regulating speed, repairing
    and protecting against floods; it must be reliable
Trash rack: a row of wooden or iron bars in front of the intake, about 2-3 cm
  apart, to keep out branches and leaves; clean it every day (stand on a
  platform behind the rack, not in the water)
```

### 4.6 Installation, trials and acceptance

```
1. Foundations: set the bearing blocks on each side on masonry or piled
   foundations at the same height (check by levelling), within about 2 mm, or
   the wheel will creep sideways
2. Lift into place with rollers, crowbars, shear legs and pulleys; at least
   6-8 people, with one person giving all the orders;
   ⚠️ Nobody stands under the wheel or on the side it could fall towards
3. Once fitted, turn it a few times by hand before letting water in;
   check for rubbing
4. Open the sluice a little, gradually wider, and watch:
   - Does the water fall into the buckets, or splash out a lot?
   - Do the buckets empty early, before reaching the lowest point (too full
     or turning too fast)?
   - Are the bearings getting hot (test with the back of the hand; if you
     cannot keep your hand on, stop)?
5. Measure the power: wind a rope round the shaft to lift a weight, or use a
   friction brake (Prony brake)
   Power = torque × angular velocity; compare with the design value — reaching
   seven or eight tenths of the design counts as success
6. Run without load for a whole day, then connect the load
```

### 4.7 Common problems and troubleshooting

| Symptom | Possible cause | Remedy |
|------|---------|------|
| Will not turn, or very slow | Fall too small, tailwater drowning the wheel, bearings too tight or dry | Lower the tailrace, dredge; refit bearings; oil |
| Turns fast but has no power | Water not entering the buckets, running off outside the rim | Adjust the position and angle of the trough outlet |
| Turns in jerks | Wheel out of balance, or some buckets leaking | Balance it statically; repair buckets |
| Wheel creeps from side to side | Bearings at different heights, shaft not level | Re-level the bearing blocks |
| Bearings hot, smoking | Dry, too much pressure, journal out of round | Stop at once; oil, enlarge the bearing area, true the journal |
| Shrouds cracking, buckets falling off | Alternate wetting and drying, nails rusting | Keep the wheel wet even when stopped; use copper nails, wooden pins |
| Frozen solid in winter | Ice | Empty the trough before stopping; or house it and keep the water running |

---

## 5. Weirs, channels and diverting water

The wheel itself is only a small part of the work: **building the channel and the weir often takes well over half of the total effort**.

### 5.1 Layout

![Overall layout of a water-powered works (plan): a low weir across the river and an intake sluice lead water into a headrace that follows the contour; at its end are the forebay and the essential spillway; through the control sluice, trash rack and trough the water falls on the wheel, and the tailrace returns it to the river](../../images/watermill-layout.svg)

*Figure: the channel is much flatter than the river, so by the time it reaches the wheel it has saved up a fall*

```
River
 │
 ├─ Low weir across the river: raises the water level, diverts water into
 │  the channel
 │   └─ Intake sluice: controls the flow into the channel; shut in floods
 │
 └─ Headrace (follows the contour, slope about 1/1000-1/2000)
       │
       ├─ Forebay (mill pond): stores water, settles sand
       │   └─ Spillway: surplus water returns to the river here (essential!)
       │
       ├─ Control sluice + trash rack
       ├─ Trough → water wheel
       └─ Tailrace → back to the river (must be lower than the bottom of the
          wheel so the water runs away quickly)
```

### 5.2 The channel

```
Velocity in the channel: about 0.3-0.8 m/s
  - Too slow: silt settles, weeds grow, the channel chokes
  - Too fast: scours the bed and banks; an earth channel will be washed out
Cross-sectional area A = Q ÷ v
  Example: Q = 0.1 m³/s, v = 0.5 m/s → A = 0.2 m²
  → bed 0.5 m wide, water 0.4 m deep; plus about 0.2 m freeboard (against
    overflowing), total depth about 0.6 m
  → side slopes of an earth channel about 1:1 (flatter in loose soil);
    top width about 1.7 m

Slope: about 1/1000-1/2000; the flatter the slope, the more fall is saved,
  but the channel cross-section must be larger
For setting out the line and the slope, see the links below
Seepage: sandy channels leak badly → ram a layer of clay (about 10-20 cm) into
  the bed and sides, or use lime-clay-sand concrete, or masonry faced with
  mortar
Maintenance: dredge at least once a year; walk the channel in the rainy season
  and repair leaks and slumping banks at once
```

For the steps of setting out the slope of a channel, see [Surveying and Mapping - Setting out the slope of a water channel](../08-basic-science/08-surveying-and-mapping.md#44-setting-the-gradient-of-a-channel); for diverting water in general, see [Water Supply Engineering - Diverting water](../07-everyday-living-skills/10-water-supply.md#bringing-water-by-gravity); for waterproof mortar, see [Lime and Building Materials - Hydraulic mortar](../07-everyday-living-skills/16-lime-and-building-materials.md#hydraulic-mortar-making-lime-harden-in-damp-places-too).

### 5.3 Low weirs across the river

```
⚠️ Build only low weirs (about 0.5-2 m high). Higher dams need professional
   design and construction; the consequence of failure is a devastating flood
   downstream

Three ways (from easy to hard):
1. Cobble weir: pile a line of cobbles and stones diagonally across the river,
   squeezing part of the water into the channel mouth
   → has to be rebuilt after each year's floods, but cannot cause a dam-burst
     disaster; the safest
2. Timber crib weir: nail logs into square cribs (about 1-2 m square), sink
   them in the river and fill them with stones; face the upstream side with
   boards or clay against seepage
   → widely used historically in North America and Europe; lasts from over
     ten to several tens of years
3. Masonry weir: stones laid in hydraulic mortar, the downstream face built as
   steps or a gentle slope to reduce the scour of the falling water

Common requirements:
- The crest of the weir is itself the overflow; floods pour over the crest, so
  the weir must be able to withstand overtopping
- Lay large stones below the toe of the weir (an apron) so the falling water
  does not undermine the toe
- Key both ends into firm soil or rock in the banks, or the water will go
  round the sides and wash away the banks
- Do not cut the river off completely: leave a fish pass and water for those
  downstream
```

### 5.4 The forebay (mill pond) and storage

```
What the forebay does: water used by day, stored at night; settles sand;
  steadies the water level
Estimating storage:
  A forebay of 2000 m² with an average drawable depth of 1 m holds 2000 m³
  At 0.1 m³/s → lasts 2000 ÷ 0.1 = 20000 s, about 5.5 hours
  → a stream bringing only 0.05 m³/s can "save water at night and run at
    double flow by day"
Energy stored:
  2000 m³ × 1000 kg/m³ × 9.8 × 4 m ≈ 78 MJ ≈ 22 kWh
  (about 14 kWh usable at 65% efficiency)

⚠️ The embankment of a forebay is also a dam: the requirements for height,
   spillway and seepage are the same as for a weir across the river
⚠️ Put railings round the forebay and its outlet; anywhere the water is above
   knee depth can drown a person
```

### 5.5 Floods, silt and winter

```
Floods:
  - The intake sluice must be shut before a flood arrives; the wheel and
    workshops must be able to withstand a big flood
  - The spillway's capacity must be far greater than the normal flow
    (prepare for ten to over a hundred times the normal flow)
  - Build the works above the highest flood level on record; look for flood
    debris marks on the banks and ask the old people
  - After a flood check: is the toe of the weir undermined, are there cracks in
    the channel banks, have the bearing blocks of the wheel settled?
Silt: dredge the forebay regularly; put the intake on the outer (concave) bank
  of a bend in the river (that side carries less silt)
Winter: when the channel freezes, stop and drain it, so frost heave does not
  break the trough and buckets
Water rights: mills on the same river upstream and downstream will compete for
  water and for fall (the upstream weir raises the water level and drowns the
  tailrace of the mill below) → agree in advance on each weir's height and the
  times of water use, and write it down
```

### 5.6 Hydraulic works checklist

- [ ] Have watched through at least one dry season and know the lowest flow
- [ ] Have measured the levels of the intake, the wheel and the tailrace outlet with a level
- [ ] The weir is no more than about 2 m high, has a spillway, and has an apron at its toe
- [ ] The intake sluice and control sluice can shut completely, and someone is responsible, with a key or lock
- [ ] The stretches of channel and forebay near roads and houses have railings
- [ ] The works and machines are above the highest flood level on record
- [ ] Have talked to the people who use the water downstream

---

## 6. Wind power

On plains without suitable rivers, on coasts and on islands, wind is the only natural source of power. Windmills are harder to make well than water wheels: the strength and direction of the wind change all the time, and a gale can destroy the mill.

### 6.1 The power of the wind

```
Wind power P_wind = ½ × ρ × A × v³
  ρ: air density, about 1.2 kg/m³
  A: area swept by the rotor, m² (circle of diameter D: A = π × D² ÷ 4)
  v: wind speed, m/s
Windmill output P = P_wind × Cp
  Cp: power coefficient. The theoretical limit is about 0.59;
  traditional cloth-sailed windmills about 0.15-0.25, multi-blade water-pumping
  windmills about 0.15-0.3, good modern blades about 0.35-0.45

Example 1: traditional four-sail windmill, sails 20 m across, wind 7 m/s
  A = 3.14 × 20² ÷ 4 ≈ 314 m²
  P_wind = 0.5 × 1.2 × 314 × 343 ≈ 64.6 kW
  With Cp = 0.2 → about 13 kW (as much as a large overshot water wheel)

Example 2: home-made small windmill, 6 m across, wind 6 m/s
  A ≈ 28.3 m², P_wind ≈ 0.5 × 1.2 × 28.3 × 216 ≈ 3.7 kW
  With Cp = 0.25 → about 0.9 kW
```

For the basic principles, see [Thermodynamics and Engines - Wind power](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#82-wind-power).

**Three rules you must know**:

```
1. Power is proportional to the cube of the wind speed
   Wind speed rising from 5 m/s to 6 m/s (only 20% more) raises the power
   by about 73%
   → choosing the site matters more than the design

2. You cannot work out average power from average wind speed
   The wind rises and falls, and strong winds contribute a disproportionate
   share of the energy
   In typical places the average power over the year is about 1.9 times
   "the power worked out from the average wind speed"
   → but a windmill has to reef its sails in strong winds, so the energy of
     strong winds cannot be used; in practice do not expect that much

3. The higher, the windier
   Wind speed rises with height roughly as v2 = v1 × (h2 ÷ h1)^(1/7)
   4 m/s at 2 m above ground becomes about 4 × 5^(1/7) ≈ 5 m/s at 10 m;
   the power roughly doubles
   → a windmill must stand above the trees and houses around it, by at least
     about 5 m
```

### 6.2 Measuring the wind and choosing a site

```
Simple cup anemometer:
1. Three or four hemispherical cups (half a ping-pong ball, half a coconut
   shell, small iron bowls) mounted on a cross, all opening the same way round,
   with the centre on a vertical spindle that turns freely
2. Calibration: on a windless day, hold the anemometer up on a cart or boat
   moving at a known speed (worked out from distance and time) and count the
   turns per minute; do this at several speeds and draw the
   "turns - wind speed" relation
3. From then on, count the turns in one minute and read off the wind speed

Without an anemometer: estimate by wind force scale (see the link below)

Choosing a site:
✓ Open high ground, ridges, coasts, plains; mountain passes with a steady
  wind direction
✗ Valley bottoms, the edges of woods, the lee side of houses (turbulence
  wears windmills out quickly)
✓ Record wind speed and direction for at least a few months (preferably a
  year): where the annual average wind speed is below about 4 m/s, a large
  windmill is not worth making
```

For estimating wind force, see [Weather Observation and Forecasting - Wind force scale](../08-basic-science/07-weather-observation-and-forecasting.md#34-wind-force-scale).

### 6.3 Tip speed ratio and rotational speed

```
Tip speed ratio λ = speed of the blade tip ÷ wind speed
  - Traditional cloth-sailed windmill: λ about 2-3
  - Multi-blade water-pumping windmill: λ about 1-1.5 (turns slowly with high
    starting torque; suits pumps)
  - Modern three-bladed wind turbine: λ about 6-8 (turns fast; suits
    generators)

Speed n = 60 × λ × v ÷ (π × D)
In example 1: λ = 2.5, v = 7 m/s, D = 20 m
  n = 60 × 2.5 × 7 ÷ (3.14 × 20) ≈ 17 r/min
  → a millstone needs over 100 turns a minute; step up about 6-8 times with
    one or two stages of gears
```

### 6.4 Types of windmill

![The shapes of four kinds of windmill compared: in the post mill the whole mill house turns round a central post; in the tower mill only the cap turns; the Chinese vertical-sail windmill has a vertical shaft and needs no turning into the wind; the multi-blade water-pumping windmill turns into the wind by its tail vane and drives a piston pump in the well](../../images/windmill-types.svg)

*Figure: for milling choose a post mill or tower mill; for pumping a multi-blade windmill; for lifting sea water at salt works a vertical-sail mill will do*

```
Post mill (the earliest European form)
  The whole wooden mill house stands on a thick central post; people push the
  tail pole at the back to turn the whole house round the post into the wind
  Advantages: all timber; no tower to build
  Drawbacks: size is limited (the house itself is heavy); easily overturned
  in a gale

Tower mill
  The mill house is a fixed brick, stone or timber tower; only the "cap" on
  top turns with the sails to face the wind
  Advantages: can be built tall and large, with machinery on several floors;
  withstands stronger winds
  Drawbacks: the track the cap turns on (rollers or a slide) must be accurate

Chinese vertical-sail windmill (vertical shaft)
  About 8 sails (like a sailing boat's) set round a vertical shaft; on the
  downwind side each sail opens by itself to catch the wind, on the upwind
  side it swings by itself to lie parallel to the wind; no need to turn into
  the wind — it turns whatever the wind direction
  Historically used at coastal salt works to drive square-pallet chain pumps
  lifting sea water
  Advantages: no turning into the wind, simple construction, can be built with
  sailing-boat skills
  Drawbacks: low efficiency (about 10-15%), takes up a lot of space

Multi-blade water-pumping windmill
  A dozen to two dozen thin iron-sheet or board blades, about 2-5 m across,
  on an iron or timber tower; a tail vane turns it into the wind; a crank drives
  a piston pump in the well
  Advantages: starts in light winds, needs no attendance; suited to pumping
  Drawbacks: slow; unsuited to milling and generating

Savonius rotor (vertical shaft)
  An oil drum cut lengthwise into two halves, welded slightly offset onto a
  vertical shaft to form an S shape
  Advantages: can be made from a scrap oil drum; no turning into the wind;
  starts easily
  Drawbacks: low efficiency (about 10-15%); suited only to low-power uses such
  as pumping, stirring and ventilation
```

For lifting sea water with vertical-sail windmills to make salt, see [Salt Making](../07-everyday-living-skills/15-salt-making.md).

### 6.5 Sails and blades

```
Traditional sails (four-sail windmill):
- Stock (main beam): a long timber through the poll end at the front of the
  windshaft, carrying a sail at each end
- Sail frame: bars and laths nailed to one side of the stock to form a
  ladder-like lattice; a sail is about 1/5 as wide as it is long
- Sailcloth: hemp cloth or canvas spread over the lattice and tied with ropes;
  part of it can be rolled up (reefing)
- Twist (weather): the sail is not flat; near the shaft it makes a large angle
  with the plane of rotation, decreasing towards the tip (the tip moves fast,
  so the wind it "sees" comes more from the side, and it must be flatter)
  Traditional practice: about 20-25° to the plane of rotation at the root,
  about 5° or less at the tip
- Windshaft: not horizontal; the front end is raised about 5-15° so the lower
  ends of the sails keep clear of the tower

Regulating power:
- Light wind: sailcloth fully spread
- Strong wind: roll up part of the sailcloth (reefing); stop the mill before
  reefing — never climb onto a sail while it is turning
- A later improvement: shuttered sails (around 1807), with rows of small
  shutters on the sail linked by springs or rods, opening by themselves in
  strong winds to spill the wind, so nobody has to climb up to reef
```

### 6.6 Turning into the wind

```
When the wind changes direction the rotor must turn to face it, or the power
drops sharply; wind from behind can even damage the sails

By hand: in a post mill several people push the tail pole to turn the whole
  mill house; in a tower mill a winch turns the cap
Tail vane: a small windmill has a large vertical board (tail vane) behind the
  rotor that turns it into the wind automatically, like a weathervane
  Tail vane area about 1/10-1/6 of the swept area; tail boom about as long as
  the rotor diameter
Fantail (appeared around 1745): a small rotor at the back of the cap, at right
  angles to the main rotor; while the wind is straight onto the main rotor, the
  small rotor gets the wind side-on and does not turn; as soon as the wind
  shifts, the small rotor turns and, through several stages of gearing, slowly
  pushes the cap back to face the wind → automatic turning for large windmills
```

### 6.7 Making a small water-pumping windmill

```
Goal: a multi-blade windmill about 3 m across driving a piston pump to supply
  a water tank or animal trough
Prerequisites: carpentry, a little ironwork, a working piston pump (salvaged
  or home-made), a few people
Time: about a month

1. Tower: four timber posts or steel pipes forming a square pyramid about
   6-10 m high, footings buried about 1 m deep with braces; at the top fit a
   turntable that turns horizontally (a salvaged bearing is best; otherwise two
   pieces of hardwood or iron plate with grease)
2. Rotor: a wooden or iron hub at the centre with 12-18 arms; on each arm one
   blade (thin board or iron sheet about 0.15-0.25 m wide, at about 30-40° to
   the plane of rotation)
   Multi-blade windmills turn slowly with high torque; their blade angle is
   larger than that of traditional sails
3. Main shaft: horizontal, in two bearings on the turntable; rotor at the
   front, a crank at the back
4. Tail vane: boom about 3 m, vane about 1 m²
5. Pump rod: the crank drives a vertical pump rod down through a hole in the
   centre of the turntable to the pump; the pump rod turns with the turntable,
   so there must be a swivel joint between pump rod and crank
6. Brake and stopping: fit a rope (led to the ground) that pulls the tail vane
   round parallel to the rotor; pull it and the rotor turns side-on to the wind
   and stops → this is "furling"
7. Raising the tower: assemble the top parts on the ground and raise the whole
   tower, or hoist the parts up one by one with pulleys

Estimate:
  Wind 5 m/s: P_wind = 0.5 × 1.2 × 7.07 × 125 ≈ 530 W; with Cp = 0.15
  → about 80 W
  At a lift of 20 m: Q = 80 ÷ (9800 × 20) ≈ 0.0004 m³/s, about 0.4 L/s
  → about 1.4 m³ an hour; a windy day pumps from over ten to several tens of m³
```

### 6.8 Strong winds and storms

```
⚠️ Most windmill damage and injuries happen on windy days
- When the wind exceeds about 12-15 m/s (force 6-7), reef, stop, brake and
  turn the rotor side-on to the wind
- Brake: in a large windmill a ring of wooden brake blocks (or an iron band)
  grips the large gear on the windshaft
  ⚠️ A wooden brake heats up by friction and can catch fire, igniting dust in
     the mill → never brake hard at high speed; reef the sails first to slow
     it, then brake; keep the brake blocks free of flour dust
- Before a forecast gale: reef, brake, lock the cap (or the tail pole of a
  post mill), take off the sailcloth
- While the sails are turning, nobody may walk within the area they sweep
- Climbing the tower or the sails for repairs: brake and lock first, wear a
  safety rope, work in pairs, with the person below watching the wind direction
- Thunderstorms: the windmill is the tallest thing around and is easily struck
  by lightning; run an iron rod or copper wire from the top of the tower into
  the ground
```

---

## 7. Transmission

A water wheel turns a few times a minute, a windmill a dozen or so, but a millstone needs over a hundred turns a minute, and a saw or hammer about a hundred strokes a minute. **Transmission turns slow, powerful rotation into the speed and kind of motion a machine needs**.

### 7.1 The basic relations of gears

```
Two meshing gears (or a gear and a lantern pinion):
- Speed ratio = inverse ratio of the tooth numbers: n2 = n1 × z1 ÷ z2
- Torque ratio = direct ratio of the tooth numbers (ignoring friction):
  T2 = T1 × z2 ÷ z1
- The pitch of the two gears (distance between centres of neighbouring teeth
  along the pitch circle) must be the same
- Pitch circle diameter = number of teeth × pitch ÷ π

Gears do not increase power: speed goes up by as many times as torque goes
down (minus friction losses)
Each stage of wooden gears is about 85-95% efficient; the more stages, the
greater the loss
```

For the basic principles, see [Physics - Gears and transmission](../08-basic-science/02-physics.md#25-gears-and-transmission).

### 7.2 Two-stage drive of a traditional water mill (worked example)

![The two-stage gear drive of a water mill: the water wheel at 6.4 r/min; the pit wheel on the main shaft, 59 teeth, drives a lantern pinion of 14 staves on the upright shaft (about 27 r/min); the great spur wheel on the upright shaft, 57 teeth, drives the stone nut of 13 staves; the millstone turns at about 118 r/min](../../images/watermill-gear-train.svg)

*Figure: the first stage turns the horizontal shaft into an upright shaft, the second steps up the speed; the pitch is about 10 cm throughout*

```
Water wheel: 6.4 r/min, power about 2.5 kW (the worked example of section 4)
Millstone: about 1 m across, needs about 110-130 r/min → overall ratio about
18-20

First stage (change of direction, horizontal shaft → upright shaft):
  A pit wheel (an upright gear with teeth projecting from its side) on the
  water wheel's main shaft, 59 teeth
  drives a lantern pinion on the upright shaft, 14 staves
  Upright shaft speed = 6.4 × 59 ÷ 14 ≈ 27 r/min

Second stage (stepping up):
  A great spur wheel at the top of the upright shaft, 57 teeth
  drives a lantern pinion on the millstone spindle (stone nut), 13 staves
  Millstone speed = 27 × 57 ÷ 13 ≈ 118 r/min ✓

Pitch about 10 cm throughout:
  Pit wheel pitch diameter ≈ 59 × 10 ÷ 3.14 ≈ 188 cm
  Lantern pinion (14 staves) pitch diameter ≈ 14 × 10 ÷ 3.14 ≈ 45 cm
  Great spur wheel pitch diameter ≈ 57 × 10 ÷ 3.14 ≈ 181 cm
  Stone nut (13 staves) pitch diameter ≈ 13 × 10 ÷ 3.14 ≈ 41 cm

Two or three stone nuts can be placed round one great spur wheel, driving two
or three pairs of millstones at once (when there is enough power)
```

### 7.3 Why tooth numbers should have no common factor

```
If the large gear has 60 teeth and the small gear 15 (60 is a whole multiple
of 15):
  for each turn of the large gear the small one turns exactly 4 times, and the
  same small tooth always meets the same 4 large teeth
  → if one tooth is faulty it keeps wearing out the same few teeth, and soon a
    whole patch is ruined

If the large gear has 59 teeth and the small gear 14 (no common factor):
  each tooth of the small gear meets every tooth of the large gear in turn
  → wear is shared out evenly, the tooth shapes wear in to fit each other,
    and life is much longer

So: in design choose two tooth numbers with no common factor (craftsmen call
it "adding a hunting tooth")
How to check: apply the Euclidean algorithm to the two numbers; if the last
remainder is 1 they have no common factor
  59 ÷ 14 = 4 remainder 3; 14 ÷ 3 = 4 remainder 2; 3 ÷ 2 = 1 remainder 1 ✓
```

### 7.4 Size and strength of wooden gears

```
Mortise wheel: square holes cut in the rim of a thick wooden wheel (made of
  curved segments), with separately made wooden teeth (cogs) inserted and
  wedged from behind
  → if one tooth breaks you replace that tooth, not the whole wheel
Lantern pinion: a ring of round wooden staves set evenly between two round
  wooden discs, like a lantern
  → the easiest to make, and works very well with a mortise wheel

Timber:
  Cogs: the hardest, toughest and least splitting woods, such as hornbeam,
    apple, pear, jujube, pagoda tree, hickory; thoroughly dried; boil or soak
    in oil before use
  Wheel body: oak, elm and the like
  Staves: as for cogs

Rules of thumb for size (pitch p about 8-12 cm):
  Tooth thickness on the pitch circle about 0.45 p; space between teeth about
  0.55 p (leaving a little clearance)
  Tooth projects about 0.3 p beyond the pitch circle, and its root goes about
  0.35 p inside it
  Stave diameter about 0.45-0.5 p

Checking strength (treat one tooth as a cantilever and assume one tooth takes
the whole load):
  Tangential force at the pitch circle F = 2 × T ÷ pitch diameter
  Bending stress at the tooth root σ ≈ 6 × F × tooth height
  ÷ (tooth width × tooth thickness²)
  Allowable stress for hardwood teeth about 5 MPa (allowing for damp and shock)

  Example: pit wheel, T ≈ 3700 N·m, pitch diameter 1.88 m
    F = 2 × 3700 ÷ 1.88 ≈ 3.9 kN
    Tooth thickness 4.5 cm, tooth height 5 cm, requiring σ ≤ 5 MPa
    Tooth width ≥ 6 × 3900 × 0.05 ÷ (5000000 × 0.045²) ≈ 0.12 m
    → take a tooth width (along the axis) of about 12-15 cm for the pit wheel
  The second stage runs faster with less torque; the tangential force is only
  about 1 kN, and a tooth width of about 6-8 cm is enough
```

### 7.5 Making gears

```
Mortise wheel:
1. Build a ring from curved thick boards in two layers with staggered joints,
   joined with wooden pins and iron nails, and mount it on the shaft
2. True it once on the shaft: fix a trammel rod to the shaft and turn it to
   scribe the pitch circle and the outer circle
3. Measure the pitch circumference with a cord or strip of paper, divide it by
   the number of teeth, and mark the centre line of each tooth hole
   → errors in dividing become knocks when meshing; check again and again
     (halve, quarter, then subdivide)
4. Cut the square holes slightly smaller than the tooth roots, so the roots
   drive in tight
5. Make the teeth: mark, saw and pare them all from one template (a tooth shape
   cut from thin board or iron sheet), as alike as possible
6. Drive in the teeth and wedge them from behind; once fitted, trim each tooth
   face again to the template
7. Run it with its mating gear; coat the tooth faces with soot and oil, turn a
   few times, and see where the black has rubbed off (the contact points);
   pare down the high spots until most tooth faces bear evenly

Lantern pinion:
1. Two round wooden discs (built of several layers with staggered joints
   against splitting); drill the holes in both at once (stack them and drill
   through both)
2. Insert the staves, with wedges or iron rings at each end
3. Fit on a square shaft and wedge tight

Assembly:
- The centre distance of two gears = sum of the two pitch radii, within about
  2-3 mm
- The two shafts must be parallel (spur gears) or at right angles (pit wheel
  and lantern pinion)
- The gears must line up across their width
- One gear must be able to disengage (slide the lantern pinion along its shaft,
  or move its bearing block), so a single machine can be stopped without
  stopping the water wheel
```

### 7.6 Lubrication

```
Places that need lubricating: journals and bearings, tooth faces, cams and
  tappets, the footstep bearing at the bottom of the millstone spindle

Lubricants (available locally):
- Beef or mutton tallow, lard: most common; slow, heavily loaded bearings and
  wooden teeth
- Rapeseed oil, castor oil and other vegetable oils: smaller, faster bearings
- Beeswax, soap: wooden tooth faces, wood-on-wood rubbing
- Graphite powder (ground from pencil leads or broken crucibles) mixed with oil:
  heavily loaded bearings that run hot
- Water: bearings of some hardwoods (especially oily hardwoods) can run in
  water with water as the lubricant

Routine:
✓ Oil the main bearings every day before starting; during continuous running
  feel their temperature every few hours
✓ Test with the back of the hand: warm is normal; if you cannot keep your hand
  on, stop and check
✓ Grease with sand in it is worse than no grease: cover it and keep it clean
✓ Put only a thin coat on wooden teeth; too much picks up dirt
✓ In winter grease stiffens; warm it a little before starting, or use a
  thinner oil
```

### 7.7 Main shafts, line shafts and couplings

```
When one water wheel drives several machines:
- The water wheel's main shaft extends into the works, carrying several gears
  or cams, each driving a different machine
- Or a pair of gears drives a "line shaft" running the length of the works
  (a long shaft on a row of bearings), and each machine takes its power from
  the line shaft by belt or rope
  → this is the way later steam factories transmitted power; for detailed
    calculations, see the chapter on Applications of Steam Power
- Long shafts are made in sections joined by couplings: for wooden shafts, an
  iron sleeve over two butting square ends; for iron shafts, two flanges
  bolted together
- Bearing spacing: about one every 2-3 m for wooden shafts, about one every
  2-3 m for iron shafts; do not let the shaft sag too much
- Belt and rope drives: speed ratio of two pulleys = inverse ratio of their
  diameters; belt slip protects the machine but also wastes power
```

For belts, cranks and other elements, see [Engineering Mechanics and Materials - Belts and chains](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#113-belts-and-chains); for line-shaft and pulley calculations, see [Applications of Steam Power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md).

### 7.8 Turning rotation into reciprocating motion

```
Cams (tappets): several projecting tappets on a shaft; each turn of the shaft,
  each tappet presses down (or lifts) a hammer helve (or pestle beam) once,
  then lets go, and the hammer falls by its own weight
  → blows per minute = shaft speed × number of tappets
  Uses: tilt hammers, trip hammers (husking rice, pounding paper pulp,
  crushing ore), fulling stocks

Crank and connecting rod: a crank on a shaft pushes and pulls a reciprocating
  part through a connecting rod
  → stroke = 2 × crank radius; one back-and-forth per turn
  Uses: sawmills, bellows, piston pumps
  The crankpin and both ends of the connecting rod need bearings and
  lubrication; iron is best

Ratchet and pawl: each back-and-forth pushes a ratchet wheel round one tooth
  Uses: automatic feed of a sawmill, counting
```

### 7.9 Regulating speed

```
Water wheel: regulate the water admitted with the control sluice; when the load
  changes, the wheel's speed settles by itself within a range
Windmill: reef or unreef the sails; later the centrifugal governor
Centrifugal governor: two heavy balls hang from a rotating vertical shaft; the
  faster it turns, the further out and higher the balls fly, working other
  mechanisms through levers
  By the second half of the 18th century windmills used it to adjust the gap
  between the upper and lower millstones automatically (pressing the stones
  together when strong wind makes them turn fast); later Watt used it on the
  steam engine to control the steam admitted — see the chapter on Steam Engine
  Principles and Construction
Flywheel: on machines with jerky loads, such as tilt hammers and saws, add a
  heavy wheel to the shaft to even out the speed
```

For the principle of the flywheel, see [Engineering Mechanics and Materials - Flywheels](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#115-flywheels); for the centrifugal governor on the steam engine, see [Steam Engine Principles and Construction](../../../docs/11-工业革命重建/05-蒸汽机原理与制造.md).

---

## 8. Applications: what one shaft can drive

### 8.1 Mills

```
Millstones: about 1-1.2 m across, about 110-130 r/min (rim speed about 7 m/s)
Power: a pair of stones about 1 m across needs about 2-4 kW and grinds about
  50-100 kg of wheat an hour
Small mill (about 0.6-0.8 m across): about 1-2 kW, driven directly by a
  horizontal wheel
Adjusting: the height of the runner stone (the gap between the stones) is set
  with a lever; a smaller gap grinds finer but more slowly
✓ The runner stone must be balanced once fitted; an unbalanced stone shakes
  violently at speed
⚠️ When the stones run empty (no grain), the runner and bed stone rub against
   each other and throw sparks → add grain before the hopper empties, or stop
⚠️ Dust explosions: no naked flames in the mill; sweep up flour dust often
```

For the construction of millstones and dressing their furrows, see [Grain and Oil Processing - Construction of a stone mill](../07-everyday-living-skills/14-grain-and-oil-processing.md#how-a-millstone-is-built) and [Grain and Oil Processing - Animal-powered mills and water mills](../07-everyday-living-skills/14-grain-and-oil-processing.md#animal-driven-mills-and-watermills).

### 8.2 Sawmills

```
Principle: a crank and connecting rod drive a wooden frame carrying the saw
  blade (the sash) up and down between two vertical guides; the log lies on a
  small carriage, and each stroke a ratchet pushes the carriage forward a few
  millimetres
Parameters (from experience): blade about 1.2-1.5 m long, stroke about
  0.5-0.6 m, about 80-120 strokes a minute, power about 2-4 kW
Output: one single-blade water-powered saw does the work of several pairs of
  pit sawyers; with several blades side by side in the sash (a gang saw) it
  cuts several boards at once and output multiplies
Key points:
✓ The sash guides must be straight and parallel, or the blade twists and breaks
✓ The blade must have the right tooth pitch and set (teeth bent alternately a
  little to each side), so the kerf does not pinch the blade
⚠️ When the carriage reaches the end, the pawl must disengage automatically, or
   it will push against and break the sash
⚠️ A broken blade springs out → nobody stands beside the sash
```

![Water-powered sawmill: a crank on the main shaft drives the sash up and down between two vertical guides through a connecting rod (stroke about 0.5-0.6 m, about 80-120 strokes a minute); a lever and pawl worked by the sash turn the ratchet wheel, pushing the log carriage forward a few millimetres each stroke](../../images/water-powered-sawmill.svg)

*Figure: the pawl must disengage automatically when the carriage reaches the end; nobody stands beside the sash*

### 8.3 Water-powered tilt hammers

```
Tilt hammer (lever hammer): a long wooden beam (the helve) pivoted in the
  middle, with the hammer head at one end; the other end is pressed down by
  tappets on the main shaft → the head rises, and when the tappet slips past,
  the head falls onto the anvil
Parameters: head about 50-250 kg, lifted about 0.3-0.5 m, about 60-150 blows
  a minute

Power estimate:
  Head 200 kg lifted 0.4 m: each blow 200 × 9.8 × 0.4 ≈ 780 J
  100 blows a minute → 780 × 100 ÷ 60 ≈ 1.3 kW
  With friction losses, the water wheel needs about 2-4 kW
  Number of tappets: with the main shaft at 27 r/min, 4 tappets
  → about 108 blows a minute

Uses: forging the spongy iron from a bloomery into wrought-iron billets
  (squeezing out the slag), beating iron plate, forging large pieces
  → one tilt hammer does the work of several sledgehammer strikers, and can
    forge pieces too big for people to work

⚠️ The falling head has enough energy to smash an arm: the operator holds the
   work with long tongs, and hands never go under the head; to change the work,
   first prop up the helve with a prop or disengage the tappets
⚠️ Check the fixing of helve and head often; a flying hammer head can kill
⚠️ The ground must be solid; bury a large wooden block or stone under the
   anvil seat
```

For forging techniques, see [Simple Tool Forging](../05-metallurgy/03-forging-simple-tools.md). The Chinese *shuidui* works on the same principle: tappets press down one end of a pestle beam, and the pestle at the other end falls to husk rice, pound paper pulp, or crush ore and lime.

### 8.4 Blowing

```
A crank and connecting rod push and pull a double-acting bellows, or several
bellows out of phase blow in turn
→ no human labour, day and night without stopping, steady furnace temperature,
  and larger furnaces than people working bellows could serve
The larger the ironmaking furnace, the more it depends on water-powered
blowing: the blast a blast furnace needs is far beyond human strength
```

For how to make bellows, see [Blowing Equipment and Forges - Water-powered blowing (shuipai)](../05-metallurgy/08-bellows-and-forges.md#34-water-powered-blowing-shuipai); for the blast volume of a blast furnace, see [Scaling Up Iron and Steel](../../../docs/11-工业革命重建/04-钢铁的规模化.md).

### 8.5 Pumping and lifting water

```
Power needed to lift water P = 9800 × Q × lift ÷ efficiency

Noria (traditional in China): a large undershot wheel set directly in the river,
  with a ring of bamboo tubes or wooden buckets tied to its rim
  The current turns the wheel; the tubes fill at the bottom and tip the water
  into a trough at the top
  Lift about 0.7-0.8 times the wheel diameter
  Example: 10 m across, 20 tubes of about 3 L each, 2 turns a minute
    Water lifted ≈ 20 × 3 × 2 = 120 L/min, i.e. about 2 L/s; lift about 8 m;
    useful power ≈ 9800 × 0.002 × 8 ≈ 160 W
  Needs no attendance; irrigates fields day and night
Square-pallet chain pump (*fanche*): a chain of wooden boards moving round in a
  wooden trough scrapes water up; lift about 1-3 m; can be driven by treading,
  by oxen or by a windmill
Archimedean screw: a helical blade inside a sloping wooden tube lifts water as
  it turns; lift about 1-3 m
Piston pump: driven by crank and connecting rod; the lift can be large (tens of
  metres); the main means of draining mines; where one stage is not enough,
  several stages relay the water

⚠️ The current and moving parts near norias and chain pumps are very dangerous
   for children
```

For other ways of lifting water, see [Water Supply Engineering - Lifting water](../07-everyday-living-skills/10-water-supply.md#lifting-water) and [Hydraulic ram](../07-everyday-living-skills/10-water-supply.md#hydraulic-ram-pump-sending-water-uphill-without-fuel); for draining coal mines, see [Coal and Coke](../../../docs/11-工业革命重建/03-煤与焦炭.md).

### 8.6 Water-powered spinning mills

```
Why spinning was the first to be put into factories:
  Hand spinning was the bottleneck of weaving: one weaver needed several
  people spinning to keep up
  The motions of spinning are simple and repetitive, and easy to hand over to
  machines

Principle of the water frame (Arkwright, 1769):
1. Drafting: the sliver (a loose rope of carded fibres) passes in turn through
   three or four pairs of rollers (upper and lower rollers pressed together);
   the back rollers run slowly, the front ones fast (about 4-8 times faster)
   → the sliver is drawn out thinner
2. Twisting: the drawn-out fibres go into a fast-spinning flyer, which twists
   them and winds them onto a bobbin
3. One main shaft drives a row of dozens of such spindles; workers only have to
   piece up broken ends and change bobbins

Layout of the mill:
  one water wheel → an upright shaft through several floors → a line shaft on
  each floor → belts driving row after row of machines
  A water wheel of about 10 kW can drive from a few hundred to over a thousand
  spindles (including carding and other preparatory processes)

Prerequisites:
- Rollers must be round and straight, with fine flutes on the surface (needs a
  lathe; see Precision Machine Tools and Measurement)
- Spindles must be straight and balanced, able to turn several thousand times a
  minute (needs accurate turning and bearings)
- Large numbers of identical parts (standardisation), and the organisation of
  dozens to hundreds of workers
→ this step is not something one craftsman can do; it brings together the
  later chapters of this part

A Chinese precedent: the large water-driven spinning frame of the Yuan dynasty
drove dozens of spindles by water power, spinning ramie and hemp yarn
```

For spinning by hand, see [Textiles, Mending and Tanning - Spinning](../07-everyday-living-skills/07-textiles-sewing-and-tanning.md#spinning); for more on mechanising textiles, see [Applications of Steam Power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md).

### 8.7 Other uses

```
- Lathes and drills: driven by the water wheel through a line shaft, far more
  powerful than a treadle lathe (see Precision Machine Tools and Measurement)
- Fulling (cleaning and thickening woollen cloth): tappets work wooden mallets
  that beat the wet cloth
- Papermaking: trip hammers pound bark, bamboo and rags into pulp
- Oil pressing: tappets drive a ram that strikes wedges, or drive an edge-runner
  that crushes the oilseed
- Grinding: grinding pigments and ore, turning grindstones to sharpen tools
- Generating electricity: the water wheel turns too slowly, so step it up with
  gears or belts to several hundred to over a thousand turns a minute; with a
  salvaged generator this is the earliest way of getting electricity — see
  Generators and Motors
```

For generating electricity with water power, see [Electrical Engineering and Electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) and [Generators and Motors](../../../docs/11-工业革命重建/10-发电机与电动机.md).

---

## 9. Maintenance and safe operation

### 9.1 Stop-and-tag procedure

```
Before anyone enters a wheel pit, a gear housing, the space under a hammer,
the side of a saw sash, or the area swept by windmill sails:
1. Shut the control sluice (windmill: reef, brake, lock the cap)
2. Wait until the machine has stopped completely
3. Lock the sluice gate or hang a tag on it: "Work in progress — do not open
   the sluice"; the person doing the work keeps the key
4. Jam the wheel and hammer helve with wooden wedges or props, so leftover
   water or wind cannot turn them
5. When the work is finished: count the people and tools; once sure everyone
   has left, the person who hung the tag removes it and opens the sluice
   in person

⚠️ "I'll only be a minute" is the commonest cause of death. Better to spend a
   few more minutes shutting the sluice
```

### 9.2 Regular maintenance

| Interval | What to do |
|------|------|
| Every day | Clear the trash rack; oil the main bearings and feel their temperature; listen for unusual noises |
| Every week | Check gears for broken or loose teeth; check the fixing of hammer heads and saw blades |
| Every month | Check buckets, blades and sailcloth; tighten bolts and wedges; clear debris from the forebay |
| Every year (low-water season) | Dredge; repair the channel and weir; replace worn wooden teeth; check the main shaft and journals for cracks and looseness |
| After every flood or gale | Inspect weir, channel, bearing blocks, tower and sails thoroughly |

---

## 10. Difficulty and resource estimates

| Project | Difficulty | Risk | Approximate people and time | Power | Main prerequisites |
|------|------|------|---------------|------|---------|
| Small horizontal water mill | ⭐⭐ | ☠️ | 2-3 people, about 1 month | 0.5-2 kW | Carpentry, a stone mill |
| Undershot wheel, noria | ⭐⭐ | ☠️ | 3-5 people, 1-2 months | 0.2-2 kW | Carpentry |
| Overshot/breastshot wheel + wooden gears | ⭐⭐⭐ | ☠️☠️ | About 10 people, a few months | 2-10 kW | Levelling, a little ironwork |
| Low weir and headrace | ⭐⭐⭐ | ☠️☠️ | A dozen to several dozen people, one dry season | — | Surveying, organising earthworks |
| Small water-pumping windmill | ⭐⭐ | ☠️☠️ | 3-5 people, about 1 month | 50-200 W | Carpentry, a piston pump |
| Traditional four-sail windmill | ⭐⭐⭐⭐ | ☠️☠️☠️ | A dozen or so people, about 1 year | 5-20 kW | Heavy carpentry, building a tower, sailcloth |
| Water-powered tilt hammer | ⭐⭐⭐ | ☠️☠️☠️ | 5-10 people, 1-2 months (with an existing wheel) | 2-4 kW | Forged iron hammer head, hardwood |
| Water-powered sawmill | ⭐⭐⭐ | ☠️☠️ | 5-10 people, 1-2 months (with an existing wheel) | 2-4 kW | Saw blades (steel), iron crank |
| Water-powered spinning mill | ⭐⭐⭐⭐⭐ | ☠️☠️ | Several dozen to several hundred people, several years | Over 10 kW | Lathes, standard parts, organisation |

---

## 11. Checklist

- [ ] Have measured the low-water flow and the available fall, worked out the power, and know what it can drive
- [ ] Have chosen the right type of wheel and calculated its diameter, speed, width and shaft strength
- [ ] The weir is no more than about 2 m high, has a spillway, and the people downstream have been consulted
- [ ] The control sluice shuts completely; there is a stop-and-tag rule, and everyone knows it
- [ ] Gear tooth numbers have no common factor, tooth widths have been checked, and one gear can be disengaged
- [ ] All gears, shafts, tappets and belts have guards or fences
- [ ] One person is responsible for oiling the bearings and feeling their temperature every day
- [ ] No naked flames in the mill; flour dust is swept up often
- [ ] The windmill has a way to reef, brake and lock it, and someone is responsible for stopping it before a gale
- [ ] Channels, forebay and wheel pit have railings that keep children out

---

## Related chapters

- ⏮️ [Overview and Roadmap](00-overview-and-roadmap.md) - where this chapter stands in the two industrial revolutions
- ⏭️ [Precision Machine Tools and Measurement](02-precision-machine-tools-and-measurement.md) - driving lathes by water power to make more accurate shafts and gears
- 🔗 [Applications of Steam Power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md) - line shafts and pulley calculations, mechanising textiles
- 🔗 [Generators and Motors](../../../docs/11-工业革命重建/10-发电机与电动机.md) - generating electricity with water wheels and windmills
- 🔗 [Thermodynamics and Engines](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md) - the basic formulas of water and wind power
- 🔗 [Engineering Mechanics and Materials](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md) - shafts, gears, timber strength, factors of safety
- 🔗 [Blowing Equipment and Forges](../05-metallurgy/08-bellows-and-forges.md) - the water-powered bellows
- 🔗 [Grain and Oil Processing](../07-everyday-living-skills/14-grain-and-oil-processing.md) - stone mills and water mills
- 🔗 [Surveying and Mapping](../08-basic-science/08-surveying-and-mapping.md) - levelling and setting out channel slopes

---

**Remember: first measure the water, then build the channel, and only then make the wheel. A well-built channel can last a hundred years; a water wheel without a sluice can kill at any moment.**
