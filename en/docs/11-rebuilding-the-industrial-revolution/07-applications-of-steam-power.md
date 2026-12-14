# Applications of Steam Power

> **A steam engine by itself produces nothing. Only when it drives dozens of machines through line shafts and belts, drains mines, hauls coal tubs and drives ships and trains does the energy in coal become cloth, iron and transport. This chapter is about how to share out an engine's power and put it to use without letting it drag people in**

## ⚠️ Safety first

**This chapter is only for a civilisation-collapse scenario with no existing electric motors or internal-combustion engines.** If you can find existing electric motors, diesel engines, pumps, winches or tractors, use them first. The line-shaft factories, steam hammers, steamboats and railways in this chapter are only worth the labour of dozens to thousands of people once those have run out.

- ⚙️ **Being caught in machinery is the commonest injury in this chapter**: line shafts, belts, pulleys, gears, and exposed set screws and keys on couplings catch sleeves, hair, scarves and gloves and drag people in. Historically, textile mills and machine shops saw huge numbers of accidents in which hands and arms were torn off or scalps ripped away. **Moving parts must be guarded; always stop the machinery and hang a tag before maintenance or changing belts**; see [section 9](#9-protection-against-entanglement-injuries) for details
- 💥 **Boiler explosion**: behind every machine in this chapter is a boiler. Boilers on ships and locomotives are cramped, high-pressure and shaken about, and historically killed the most people. For boiler design, safety fittings, hydrostatic tests and operating rules see [Boilers and high-pressure steam](06-boilers-and-high-pressure-steam.md); **do not light a boiler that has not been inspected according to that chapter**
- 🪨 **Mine winding**: broken ropes, overwinding (the cage pulled past the pit top into the headgear pulley), falling cages, people falling down the shaft. Winding gear needs ropes with an adequate safety factor, brakes, a depth indicator and a uniform signal code
- 🔨 **Steam hammer**: one blow of the hammer head carries the energy of dozens of sledgehammer blows; hands, tongs and flying scale all cause injuries
- 🚂 **Railways and ships**: people struck, derailments, runaway wagons, capsizing, falling overboard, fire on board. Railways need brakes, signals and the rule that "only one train is on a section of line at a time"
- 🌫️ **Dust and noise**: cotton dust in mills causes lung disease and can burn; the noise of weaving sheds causes deafness
- 👶 **Children must not work beside running machinery.** Historically factories used large numbers of child workers, sending them under running spinning machines to pick up fluff and piece broken ends; countless were killed and injured. This must never be repeated

If an accident happens, call 120 immediately if you can get through; if not, give first aid as in part 01: for bleeding see [Wound care – Stopping bleeding](../01-first-aid-and-family-health/02-wounds-and-injuries.md#1-stop-the-bleeding), for crush and entanglement injuries see [Bone injuries – Crush injuries](../01-first-aid-and-family-health/03-bone-and-joint-injuries.md#crush-injury), for scalds see [Wound care – Scalds and burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#scalds-and-burns).

For the principles and construction of the steam engine itself see [Steam engine principles and construction](05-steam-engine-principles-and-construction.md); for an overview of belts, gears and other machine elements see [Engineering mechanics and materials – Machine elements](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#11-machine-elements).

---

## 1. From one steam engine to a factory

### 1.1 What steam engines did first in history

```
Dates are approximate, to show the order

1712      Newcomen engine: pumping coal mines (reciprocating only; could not drive rotating machinery)
1776      Watt engine: pumping at first, then blowing blast furnaces
1780s     Watt rotative engine: with crank and flywheel, began driving mills, spinning mills and rolling mills
around 1800  Steam spinning mills: factories no longer had to be built by rivers
1807      Fulton's paddle steamer ran a regular river service
1825      First public railway (Stockton–Darlington)
1830      First intercity railway worked entirely by steam locomotives (Liverpool–Manchester)
1840s     Steam hammer, portable engines (threshing on farms), screw-propelled ships
1850s on  Steam ploughs, road locomotives

Pattern: stationary first, mobile later; slow and heavy first, fast and light later
- Stationary engines can be very heavy, inefficient and low-pressure
- Mobile engines (ships, vehicles) must be light, which means high pressure, which means good boilers
```

### 1.2 Recommended order for rebuilding

| Step | Application | Engine needed | Boiler needed (see ch. 06) | Notes |
|------|------|-------------|-------------------|------|
| 1 | Mine pumping | Newcomen or Watt pumping engine | Low pressure, a few kPa to 0.05 MPa | Coal at the pit head is almost free, so low efficiency is still worth it |
| 2 | Blowing blast furnaces and forges | Watt engine | Low pressure | See [Scaling up iron and steel](04-scaling-up-iron-and-steel.md) |
| 3 | Line-shaft workshop: machine shop, woodworking, milling flour | Rotative single-cylinder engine, about 5 kW | 0.2–0.3 MPa | Section 2 of this chapter; the start of the factory |
| 4 | Mine winding | Rotative engine with drum | 0.2–0.4 MPa | Section 4 of this chapter |
| 5 | Steam hammer | Steam used directly, no crankshaft | 0.2–0.4 MPa | Section 5 of this chapter; prerequisite for large forgings |
| 6 | Textile mill | Rotative engine, ten to several tens of kW | 0.3–0.5 MPa | Section 3 of this chapter; needs large numbers of precision parts |
| 7 | Portable engine (farm) | Small high-pressure engine | 0.3–0.5 MPa | Section 8 of this chapter |
| 8 | River steamboat | Slow engine with paddle wheels | 0.2–0.4 MPa | Section 6 of this chapter |
| 9 | Railway locomotive | Two-cylinder high-pressure engine | 0.5–1.0 MPa, fire-tube boiler | Section 7 of this chapter; the most demanding |

```
Three principles:
1. Where there is water power, use water power first (see Water wheels, windmills and early mechanisation);
   put steam engines first where there is no river, or where power must be supplemented in the dry season
2. Drive as many machines as possible from one engine: an engine running light burns nearly as much coal as at full load,
   so keep it fully loaded to justify the few hundred kg of coal it burns each day
3. Build stationary engines first, mobile ones later: ship and locomotive boilers are the highest hurdle of all
```

### 1.3 What a 5 kW steam engine can do

The example in [Steam engine principles and construction](05-steam-engine-principles-and-construction.md) is a single-cylinder non-condensing engine of about 5 kW at 100 rpm, burning about 400 kg of coal a day (10 hours). It equals the sustained hard work of about 50 people and can drive:

```
- a machine shop: 2–3 lathes, 1 drilling machine, 1 planer, a grinding wheel, a blower
  (each machine takes about 0.3–1.5 kW when cutting, and they are never all fully loaded at once)
- or a woodworking shop: 1 circular saw (about 2–3 kW), a planer, a lathe
- or a pair of millstones grinding flour: about 100–200 kg of flour an hour (see grain and oil processing)
- or a small spinning room: about 500–800 spindles (not counting the preparatory processes)
- or pumping about 30–40 m³ of water an hour from a 30 m deep shaft (see section 4)

Note: it can actually drive more machines than their powers "add up to", because they are not all fully loaded at once;
but when starting and during heavy cuts they compete for power, the engine slows down, and the governor must keep up
```

---

## 2. Factory power transmission: line shafts and belts

### 2.1 Layout of a line-shaft system

```
Steam engine (or water wheel)
   │ flywheel doubling as the large pulley (or a separate driving pulley)
   ▼ main drive belt (the widest, longest and most heavily loaded)
Main line shaft: a long shaft under the roof of the shop, about 2.5–3.5 m above the floor
   │ one pulley on the line shaft for each machine
   ▼ belt
Countershaft: a short shaft above or beside each machine
   │ carrying "fast and loose pulleys" (see 2.7) and a set of cone pulleys (speed change)
   ▼ belt
Machine (lathe spindle, drilling machine, saw)

Multi-storey mills: a vertical shaft or rope drive takes the power to each floor, with one line shaft per floor
```

![Section of a line-shaft workshop: the engine in the engine house drives, through the main drive belt, the main line shaft about 2.5–3.5 m above the floor, hung from hangers; belts drive the fast and loose pulleys and cone pulleys on the countershaft, which drive a lathe; all moving parts below 2.5 m are guarded, the flywheel is fenced and the pit is covered](../../images/lineshaft-workshop.svg)

*Figure: One steam engine drives a whole workshop*

Why a countershaft: each machine must be able to start, stop and change speed on its own, while the line shaft must keep turning. The fast and loose pulleys on the countershaft are each machine's own "switch", and the cone pulleys its "gearbox".

### 2.2 Principles of belt drives

**Speed ratio**:

```
n1 × D1 = n2 × D2     (n: revolutions per minute, D: pulley diameter)
→ the speed ratio is the inverse of the diameter ratio
In practice the belt slips a little (about 1%–3%), so the driven pulley runs slightly slower than calculated

Belt speed v = π × D × n ÷ 60   (m/s)
```

**How much power it can transmit**:

```
A belt transmits force by friction: the side running onto the pulley is tight (tension F1), the side leaving it slack (tension F2)
  Effective pull F = F1 − F2
  Power transmitted P = F × v

The ratio of tight-side to slack-side tension has an upper limit (Euler's formula); beyond it the belt slips:
  F1 ÷ F2 ≤ e^(μθ)
  μ: coefficient of friction between belt and pulley face, leather on cast iron about 0.25–0.3, on wood about 0.3–0.4
  θ: angle of wrap (the arc of the smaller pulley covered by the belt), π (half a turn) for two pulleys of equal size
  e.g. μ = 0.25, θ = π → e^0.79 ≈ 2.2
  → the effective pull is at most about 55% of the tight-side tension

The tight-side tension a belt can carry is set by its cross-section:
  single-ply leather belt (about 5 mm thick): working tight-side tension about 12–15 N per mm of width
  → effective pull about 6–8 N per mm of width (historical rule of thumb, with ample margin)
  for home-made leather of uneven quality, design for about 5 N per mm of width
  a double-ply cemented belt carries about 1.5–1.7 times a single-ply belt
```

**Conclusions**:

```
For the same power, the faster the belt, the less pull is needed and the narrower the belt
  → belt speed is usually about 5–20 m/s
  → too slow: the belt must be very wide; too fast: centrifugal force lifts the belt off the pulley, and the pulley may burst
Pulley rim speed: cast-iron pulleys no more than about 25 m/s, wooden pulleys no more than about 15 m/s
  (the same limit as for flywheels, see Steam engine principles and construction)
The small pulley must not be too small: at least about 30 times the belt thickness in diameter, or repeated sharp bending soon cracks the belt
The ratio of the two pulley diameters is generally no more than about 1:6; for a larger ratio use two stages
```

### 2.3 Example: a 5 kW engine driving a machine shop

```
Given: engine effective power 5 kW, 100 rpm (the example in ch. 05)
Aim: line shaft at 150 rpm; lathe spindle at about 40–300 rpm (turning iron)

Step 1: main drive
  fit a cast-iron pulley 1.2 m in diameter on the engine crankshaft
  v = π × 1.2 × 100 ÷ 60 ≈ 6.3 m/s   ✓ (between 5 and 20 m/s)
  pulley on the line shaft: D2 = 1.2 × 100 ÷ 150 = 0.8 m
  (actual speed about 147 rpm; a little short does not matter)

Step 2: width of the main drive belt
  effective pull F = P ÷ v = 5000 ÷ 6.3 ≈ 800 N
  at 5 N per mm of width for home-made leather: width = 800 ÷ 5 = 160 mm
  → use a single-ply belt 160 mm wide; with a margin (starting, overload), make the pulley face about 180 mm wide

Step 3: belt length (open drive, centre distance C = 5 m)
  L ≈ 2C + π(D1 + D2) ÷ 2 + (D1 − D2)² ÷ (4C)
    = 10 + 3.14 × 2.0 ÷ 2 + 0.16 ÷ 20
    ≈ 10 + 3.14 + 0.01 ≈ 13.2 m
  → cut the belt to the calculated length first, then after fitting shorten it, tension it and join it (see 2.4)

Step 4: line shaft to lathe countershaft
  0.5 m pulley on the line shaft, 0.25 m pulley on the countershaft → countershaft about 300 rpm

Step 5: cone pulleys (a four-step cone on the countershaft and one on the lathe spindle, arranged in opposite directions)
  countershaft cone diameters: 150, 200, 250, 300 mm
  lathe spindle cone diameters: 300, 250, 200, 150 mm (reversed, so the belt length stays roughly constant)
  lathe spindle speeds: 300 × 150/300 = 150, 300 × 200/250 = 240,
                       300 × 250/200 = 375, 300 × 300/150 = 600 (rpm)
  add back gearing (reduction about 1:6) → low speeds about 25, 40, 62, 100
  → low speeds for large-diameter iron work, high speeds for small diameters and brass
```

Cone pulleys are a pair of stepped pulleys "arranged in opposite directions, with equal diameter sums": when the diameters of corresponding steps on the two sides add up to the same figure, the same belt is about equally tight on every step. For the construction of the lathe and back gear see [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md).

### 2.4 Belt materials and making belts

| Material | Advantages | Disadvantages | Use |
|------|------|------|------|
| Cowhide (vegetable-tanned) | Strong, durable, good grip | Needs a lot of good hide; dislikes water and oil | Main drives, important machines |
| Multi-ply stitched canvas (oiled or rubberised) | Made from cotton or hemp; can be made very long and wide | Stretches a lot, weak joints | Less important machines, damp places |
| Rope drive (hemp or cotton ropes, several side by side in V grooves) | Can transmit great power over long distances | Grooved pulleys are demanding to make | Main drive of multi-storey mills |
| Salvaged rubber conveyor belt, car V-belts | Ready-made, good quality | Will run out | Use them first while they last |

```
Making leather belting:
1. Take the strongest strip of the hide, from the back (either side of the backbone), vegetable-tanned (see Textiles, sewing and tanning);
   do not use alum-tawed leather, it is not strong enough
2. Cut into strips of equal width and skive the ends thin for scarf joints (the scarf about 1–1.5 times the belt width long)
3. Glue the scarfs (hide glue, fish glue), line them up and press tight, then stitch with leather lace or fine copper wire
   (or, without glue, lace the ends together with rawhide: easy to take apart, but the joint knocks and wears)
4. Put the grain (smooth) side against the pulley: more grip and better wear
5. Rub regularly with belt dressing made of tallow or fish oil with a little wax, to keep it supple
   ✗ Do not sprinkle rosin or sand on the belt "to stop slipping": it works for a while, then wears the belt out quickly
   ✓ The right cures for slipping: tighten a little, increase the wrap on the small pulley, widen the belt, reduce the load

New belts stretch: stop and shorten and rejoin them once or twice in the first month
```

### 2.5 The line shaft: diameter, bearings and hangers

```
The line shaft carries two kinds of load: torque (transmitting power) + bending from belt pull

Torque: T = P ÷ ω, ω = 2π × n ÷ 60
Example: 5 kW at 150 rpm
  ω = 15.7 rad/s, T = 5000 ÷ 15.7 ≈ 318 N·m

Diameter of a solid round shaft considering torque only:
  d³ = 16 × T ÷ (π × τallow)
  wrought-iron or mild-steel shaft also in bending: take allowable shear stress about 20 MPa (very conservative):
  d³ = 16 × 318 ÷ (3.14 × 20000000) ≈ 8.1 × 10⁻⁵ m³
  d ≈ 0.043 m → use 50 mm

Rule: the greater the power ÷ speed, the thicker the shaft; for the same power, a faster shaft can be thinner
  → line shafts usually run at about 120–250 rpm (lower in machine shops, higher in textile mills)
  → the section nearest the engine is most heavily loaded and can be thicker, stepping down section by section further away

Bearing spacing: about one every 2.5 m for a 50 mm shaft, every 3 m for a 75 mm shaft
  mount large pulleys as close to a bearing as possible to reduce bending
Bearings: cast-iron plummer blocks + bronze or white-metal bushes, or oil-soaked hardwood bushes (slow, light loads)
  each bearing has an oil cup; join long shafts section to section with flange couplings
Hangers: cast-iron or wrought-iron hangers hung from the roof beams; the beams must take the belt pull
  (the combined tight and slack pulls of the main drive belt can reach several kN, pulling towards the engine)
```

**Alignment**: the line shaft must be straight. When erecting, stretch a fine line along the row of bearings, or line up each one with a spirit level and straightedge; if a shaft is bent between two adjacent bearings you can feel it "bind" when turning it by hand. A crooked line shaft heats up, wears its bearings, wastes power and makes the belts run to one side.

### 2.6 Pulleys

```
Materials:
- Cast-iron pulleys: cast in one piece or in two halves (a split pulley can be fitted directly to a shaft already in place)
  rim speed ≤ about 25 m/s
- Wooden pulleys: glue layers of board into a ring with staggered joints, then turn it round; light, good grip, cheap
  rim speed ≤ about 15 m/s; warp when damp

The pulley face must be "crowned": slightly higher in the middle than at the edges (crown about 1/100–1/50 of the face width)
  → the belt climbs to the high point by itself and stays in the middle of the pulley without running off
  ✗ On a flat face the belt easily wanders and runs off (a belt coming off can lash and injure people)

Pulley face width = belt width + about 10%–20%
Fastening: sunk keys and set screws; set-screw heads must not stand proud of the hub
  (a projecting set-screw head is the commonest culprit in entanglement accidents, see section 9)
Balance statically: the same method as for flywheels (see Steam engine principles and construction)
```

### 2.7 Starting, stopping and changing speed: fast and loose pulleys and belt shifters

```
Two pulleys of the same size side by side on the countershaft:
  fast pulley: keyed to the shaft
  loose pulley: free to turn on the shaft
The corresponding pulley on the line shaft is as wide as both together

To start the machine: push the belt onto the fast pulley with the belt shifter (a rod with a fork) → the countershaft turns
To stop the machine: push it onto the loose pulley → the belt keeps running, the countershaft stops

✓ Each machine starts and stops on its own without affecting the others
✓ Put the belt-shifter handle where the operator can reach it standing at the machine;
  it is also that machine's emergency stop handle
✗ Never shift a running belt by hand
```

### 2.8 Erecting, commissioning and maintenance

```
Order of erection:
1. Measure the workshop, fix the positions of the engine, the line shaft and each machine, and draw a plan and section
2. Fit the hangers, align them with a line, fit the line shaft and couplings
3. Fit the pulleys and check each for runout (hold a fixed pointer close to the rim and watch the gap change through one turn)
4. Fit the main drive belt last: with the engine stopped, hang the belt on with a tackle, tension it and join it
5. Run light for half an hour first: feel the temperature of every bearing (normal if you can keep your hand on it for a few seconds, below about 60°C)
6. Then put the machines on load one at a time

Routine maintenance:
- Fill all oil cups before starting each shift (with the machinery stopped!)
- Check belt joints, tension and cracks weekly
- A bearing running hot or smelling burnt → stop at once and check the oil supply
```

| Symptom | Possible causes | Action |
|------|-----------|------|
| Belt slips and squeals | Too slack; load too great; belt too narrow; oil on the belt | Tighten or shorten and rejoin; fit a wider belt; wipe the pulley face clean |
| Belt runs to one side or comes off | Shafts not parallel; pulley not crowned; line shaft bent | Realign; turn a crown on the pulley |
| Belt flaps and whips | Too slack; centre distance too long | Tighten; add an idler |
| Bearing runs hot | Short of oil; too tight; shaft crooked; belt too tight | Oil it, slacken the bearing cap a little, realign |
| Line-shaft speed varies | Engine governor faulty; load fluctuating | Repair the governor; stagger the starting of heavy loads |
| One bearing wears unusually fast | Pulley too far from the bearing | Add a bearing or move the pulley |

### 2.9 Drawbacks of line-shaft workshops and the way forward

Line-shaft friction losses are large: in a long workshop the line shaft, countershafts and belts running light take about 20%–40% of the engine's power. The workshop layout is locked to the line shaft, and moving one machine means changing belts. The roof of the workshop is full of belts, dark and dangerous.

The second industrial revolution solved this with the electric motor: first one motor driving a section of line shaft (group drive), later one motor for each machine. Once you have [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md), take out the line shafts step by step.

---

## 3. Mechanising textiles

### 3.1 Why textiles were mechanised first

```
- Enormous demand: everyone needs clothes and cloth every year, and hand spinning and weaving take enormous labour
  hand spinning 1 kg of cotton yarn takes some tens of working hours; one weaver needs several spinners to supply yarn
- The work can be split into steps: opening, carding, drafting, twisting, weaving; each is a simple repetitive motion
- Each machine needs little power: a spinning machine needs only about 5–10 W per spindle
  → a water wheel or a small engine can drive hundreds of spindles
- Raw material can be brought in; the product is light and valuable and easy to trade

This part covers only principles and the rebuilding route; for hand spinning and weaving see Textiles, sewing and tanning
```

For hand methods see [Textiles, sewing and tanning – Spinning](../07-everyday-living-skills/07-textiles-sewing-and-tanning.md#spinning) and [Simple weaving](../07-everyday-living-skills/07-textiles-sewing-and-tanning.md#simple-weaving); for the layout of a water-powered spinning mill see [Water wheels, windmills and early mechanisation](01-water-wheels-windmills-and-early-mechanisation.md).

**Raw material**: cotton grows only in warm regions; elsewhere use bast fibres (ramie, hemp, flax), wool or silk. The principles are the same, but the fibre length differs, so the spacing of the drafting rollers and the process must change with it (see 3.4).

### 3.2 Overview of the processes

```
Cotton spinning (other fibres are similar):

1. Opening and cleaning: beat the compressed bales loose and remove seed fragments and trash
   (by hand: bowing; by machine: beaters and dust cages)
2. Carding: comb the fibres open and straight into a web, gathered into a soft "sliver"   → 3.3
3. Drawing: combine 6–8 slivers and draw them out again, to even out the thickness      → 3.4
4. Roving: draw out further, put in a little twist and wind as roving
5. Spinning: draw out to the required count and put in full twist to make yarn          → 3.5, 3.6
6. Winding, warping, sizing: wind the yarn onto the warp beam the loom needs; size the warp yarn to strengthen it
7. Weaving                                                                              → 3.7

Order of mechanisation (the same historically and when rebuilding):
  flying shuttle for weaving (hand-operated) → spinning machines → carding engine → power loom
  each step came because the step before became so fast that the one after was the bottleneck
```

### 3.3 Carding: how the carding engine works

```
By hand: two wooden boards covered with fine steel wire teeth (hand cards); a tuft of fibre is combed back and forth between them

The carding engine: hand cards "rolled up" into cylinders
  - a large cylinder (swift), about 1–1.3 m in diameter, at about 100–180 rpm
    covered with "card clothing": leather or multi-ply cloth densely set with fine steel wire bent into hooks,
    several tens per square centimetre
  - above the cylinder, an arc of flats (or several pairs of small rollers), also clothed, their points facing those of the cylinder
    with a very small gap (about 0.2–0.5 mm)
  - the fibre lap fed in is caught by the cylinder teeth and combed out repeatedly between cylinder and flats
  - a slowly turning small cylinder (doffer) strips a thin web off the cylinder,
    which is gathered into a sliver and coiled into a can

Difficulties:
- Card clothing: needs large quantities of uniform fine steel wire (about 0.3–0.5 mm in diameter),
  each piece bent to the same shape and set into leather. Historically this was very heavy handwork
  → build one engine first and use it to supply a few dozen spindles, then expand step by step
- The cylinder must be very round, with the same gap to the flats everywhere (needs a lathe and balancing)

A small carding engine needs about 0.2–0.4 kW and cards about 5–10 kg of cotton an hour
```

For drawing fine steel wire see [Plate and wire](../05-metallurgy/11-sheet-and-wire.md).

### 3.4 Drafting: how rollers draw out the sliver

```
Principle: two pairs of rollers one behind the other (a leather-covered top roller pressing on a finely fluted iron bottom roller)
  the back rollers turn slowly, the front rollers fast → when a fibre is gripped by the front rollers, its rear end is still held by the slow back rollers,
  so the fibres slide past each other and the sliver becomes longer and thinner

Draft = surface speed of front rollers ÷ surface speed of back rollers

Roller setting (the distance between the nips of the two pairs of rollers):
  slightly more than the fibre length → no fibre is gripped by both pairs at once (it would be broken)
  cotton fibres about 25–35 mm → roller setting about 30–40 mm
  wool and bast fibres are much longer and need much larger settings, or combs to help control the fibres

Example:
  back roller 25 mm in diameter at 10 rpm; front roller 25 mm at 60 rpm
  draft = 60 ÷ 10 = 6
  a sliver weighing 5 g per metre → after drafting about 0.83 g per metre
  three pairs of rollers (two drafting zones, about 3 times each): total draft about 9, more even than a single zone

The speed ratio between rollers is fixed by gears (change gears to change the draft)
  → the gears must be accurate (see Precision machine tools and measurement)
```

![Roller drafting and flyer twisting: the sliver passes through back, middle and front pairs of rollers, slow to fast, about 3 times in each of two zones for a total draft of about 9, roller setting about 30–40 mm; the strand passes down to the flyer to be twisted and wound](../../images/roller-drafting-flyer.svg)

*Figure: The roller setting is slightly more than the fibre length*

### 3.5 Spinning machines: the recommended rebuilding route

| Machine | Date | Power | Principle | Use when rebuilding |
|------|------|------|------|-------------|
| Hand wheel, treadle wheel | Ancient | Human | One spindle, hand drafting and twisting | Already covered, see part 07 |
| Spinning jenny | About 1764 | Hand-cranked | One large wheel drives 8–80 spindles; one bar clamps all the rovings and draws them back while twisting | **Step 1**: all wood; a blacksmith and carpenter can make it; one person replaces several to dozens of spinners |
| Water frame (flyer spinning) | About 1769 | Water or steam | Roller drafting + continuous flyer twisting and winding | **Step 2**: needs rollers and gears; strong yarn, suits warp |
| Spinning mule | About 1779 | Semi-manual at first, fully automatic after 1830 | Roller drafting + spindles on a carriage that runs back and forth, drawing out and twisting as it runs out | Fine, even yarn but complex mechanism; build it once machine-shop skills have matured |
| Ring spinning frame | About 1830 | Power | Ring and traveller replace the flyer; spindles run faster | Final goal: simpler than the mule and more productive, but the spindles must run fast and balanced |

```
Recommendations:
1. Build several spinning jennies first so that yarn is no longer the bottleneck, and to train carpenters and blacksmiths
2. At the same time, work on roller drafting: build a prototype with only 4–8 spindles and try drafts and settings over and over
3. Once the prototype works, make them in batches from the same drawings and gauges and connect them to the line shaft
   → this step uses standardisation and interchangeable parts (see From technology to industry)
```

### 3.6 Twisting: how to set the twist

```
Yarn strength comes from twist: the fibres are twisted together, pressed against each other and held by friction
Too little twist: loose yarn that breaks at a pull; too much: hard, snarling yarn and low output

Twist (turns per metre) = spindle speed ÷ front roller delivery speed

Example:
  spindle 3000 rpm, front roller 25 mm in diameter at 76 rpm
  delivery speed = π × 0.025 × 76 ≈ 6.0 m/min
  twist = 3000 ÷ 6.0 = 500 turns/m

Experience:
- the finer the yarn, the more twist it needs (roughly inversely proportional to the square root of the yarn thickness)
- medium cotton yarn about 500–900 turns per metre; warp is twisted more than weft (it must stand the pull of the loom)
- to change twist: change the drive gear of the front rollers (spindle speed unchanged)

Output per spindle per hour = delivery speed × 60 × yarn weight per metre
  yarn in the example about 0.05 g per metre (medium yarn): 6.0 × 60 × 0.05 ≈ 18 g/h
  → a 100-spindle machine makes about 18 kg of yarn per shift (10 hours)
```

### 3.7 The power loom

```
The three primary motions of weaving (all done by the weaver on a hand loom):
1. Shedding: half the warp threads raised, half lowered, opening a "shed" between them
   (heald shafts, worked by treadles or cams)
2. Picking: the shuttle carries the weft through the shed
   (flying shuttle: a picker strikes the shuttle so it flies along a wooden race; invented 1733, works by hand)
3. Beating up: the reed (a comb-like frame) pushes the newly laid weft tight against the edge of the cloth

And two secondary motions:
4. Let-off: the warp beam slowly lets out warp, keeping the tension
5. Take-up: the woven cloth is wound onto the cloth roller, keeping the weft density

Power loom (from 1785, practical in the 1820s): each turn of the main shaft
  works the sley through cranks to beat up, the heald shafts through cams to shed, and another set of cams and pickers throws the shuttle
  early looms about 100–120 picks a minute, one weaver minding 2–4 looms
  each needs about 0.15–0.3 kW

Key difficulties:
- the loom must stop by itself when the weft or a warp thread breaks (weft fork, warp stop motion), or it weaves a large piece of waste cloth
- a shuttle flying out of the shed injures people: fit shuttle guards; weavers must not stand in the line a shuttle would fly
- the warp must be sized, or it cannot stand the friction of thousands of passes

Recommendation: first fit flying shuttles to all hand looms (output roughly doubles);
      build power looms only when the spinning machines produce more yarn than the hand looms can weave
```

![The five motions of a power loom: ① heald shafts shedding, ② shuttle picking, ③ reed beating up, ④ warp beam letting off, ⑤ cloth roller taking up; one pick per turn of the main shaft, cranks drive the sley, cams drive the heald shafts and the picking](../../images/power-loom-motions.svg)

*Figure: The loom must stop by itself when the weft or a warp thread breaks*

### 3.8 Scale and labour

| Scale | Equipment | Power (approx.) | Labour (approx.) | Daily output (10 hours, approx.) |
|------|------|---------|---------|---------------|
| Workshop | 3–5 jennies (24–40 spindles each), hand cards, flying-shuttle hand looms | Human | 10–20 people | 5–10 kg of yarn |
| Small spinning mill | 1–2 carding engines, drawing and roving, 500 spinning spindles | 5–8 kW | 20–30 people | About 60–90 kg of yarn |
| Textile mill | 3000 spindles, 40 power looms | 30–50 kW | 100–200 people | About 1500–2500 m of cloth |

```
How much cloth do 100 people use in a year? About 5–10 m² per person per year (clothes, bedding, sacks, sails)
  → 500–1000 m² a year. The yarn from a small 500-spindle mill can supply several thousand people
  → a textile mill is the typical case of "one community producing for several around it"; it needs trade and transport
```

### 3.9 Hazards peculiar to textile mills

```
☠️ Cotton dust: long-term inhalation causes "byssinosis" (chest tightness and cough, worst on Monday mornings);
   flax and hemp dust do the same
   → ventilate the opening and carding rooms and damp the dust down with water; workers wear several layers of wet cloth as a mask; rotate jobs
🔥 Fire: fluff, oily rags and dust burn very easily; one hot bearing can start a great fire;
   historically many mills burned down completely
   → no naked lights (use enclosed lamps); oil bearings often; sweep up fluff every day;
     keep buckets of water and sand ready; never block stairs and exits; doors open outwards
🔊 Noise: power-loom weaving sheds are extremely noisy, and long work there causes deafness
   → ear plugs (waxed cotton), job rotation, timber under the looms to damp vibration
⚙️ Entanglement: rollers, gears, spindle bands, belts → section 9
⚠️ Flying shuttles: very fast; can injure eyes and heads
```

---

## 4. Mine drainage and winding

Mines were the steam engine's first customer, and the one that can least do without it: the deeper the mine, the more water seeps in, and the further the coal must be raised. For prospecting, driving shafts and roadways, ventilation and firedamp see [Coal and coke](03-coal-and-coke.md); this section covers only how steam engines bring the water and coal up.

### 4.1 How much power drainage needs

```
Power needed to raise water:
  Pwater = ρ × g × Q × H
  ρ: density of water 1000 kg/m³; g ≈ 9.8 m/s²
  Q: flow (m³/s); H: total head (m; shaft depth plus pipe losses, losses about 5%–10% of the depth)

Engine power actually needed = Pwater ÷ efficiency of the pumping system
  efficiency of the pumping system (leather piston pumps, long pump rods, leakage) about 0.5–0.6

Example: shaft 30 m deep, 20 m³ of water seeping in per hour
  Q = 20 ÷ 3600 ≈ 0.0056 m³/s
  H ≈ 30 × 1.1 = 33 m
  Pwater = 1000 × 9.8 × 0.0056 × 33 ≈ 1.8 kW
  engine power ≈ 1.8 ÷ 0.55 ≈ 3.3 kW

Coal per day (24 hours) (coal per kWh, see Steam engine principles and construction 9.1):
  3.3 kW × 24 h ≈ 80 kWh
  Newcomen engine (about 12–25 kg/kWh): about 1–2 t of coal a day
  Watt pumping engine (about 4–6 kg/kWh): about 0.3–0.5 t of coal a day
  → at a coal pit head even a Newcomen engine is affordable; at metal mines far from coal only a Watt engine pays
  → this is exactly why historically the Newcomen engine spread in coal mines and the Watt engine in Cornish tin mines
```

**Measure the inflow first**: it can vary several times between the wet and dry seasons. Choose the engine and pumps for about 1.5 times the maximum wet-season inflow, and have a standby (two pumps, or one pump plus a means of hand bailing), because when the engine stops the people underground are in danger.

### 4.2 Choosing pumps: why the pump goes at the bottom of the shaft

```
The limit of suction:
  a pump "sucks" water from below by letting atmospheric pressure push the water up
  atmospheric pressure can hold up at most about 10.3 m of water (see Physics, Steam engine principles and construction 1.1)
  in practice, because of air leaks, air in the water and valve resistance, keep suction lift below about 6–7 m

→ for a 30 m shaft you cannot put a pump at the top and suck
→ the pump must be at the bottom of the shaft (or one every so often), "forcing" or "lifting" the water up

The historical method (Newcomen and Cornish pumping engines):
  the engine stands at the top of the shaft, and a long wooden or iron "pump rod" reaches to the bottom,
  working the pump there up and down
  - lift pump (bucket pump): a non-return valve in the piston; on the up stroke it lifts the water above the piston
  - plunger pump (force pump): on the down stroke the plunger forces water into the rising main, with pressure supplied by the weight of the pump rod
    (the engine only lifts the pump rod, and the rod's own weight forces the water: suits single-acting atmospheric engines)
  - very deep shafts are pumped in stages: each stage about 30–60 m; one pump lifts water to the sump of the stage above,
    whose pump lifts it on; the same pump rod drives the pumps of all the stages
```

![Two-stage pumping by an engine at the shaft top: the beam drives a pump rod down the shaft, and a balance bob with a counterweight offsets the rod's weight; the same rod drives two plunger pumps, at the bottom and halfway, forcing water from the bottom sump to the middle sump and then to the drainage channel at the top; suction lift no more than about 6–7 m](../../images/mine-pumping-two-stage.svg)

*Figure: Pumps go at the bottom and force water up; you cannot suck from the top*

**Pump sizing example** (continuing 4.1):

```
20 m³ an hour = about 0.33 m³ a minute
Engine making 10 strokes a minute, pump stroke 1.5 m, volumetric efficiency (leakage) about 0.8
  each stroke must deliver: 0.33 ÷ 10 ÷ 0.8 ≈ 0.042 m³
  pump barrel cross-section = 0.042 ÷ 1.5 = 0.028 m²
  pump barrel bore = √(4 × 0.028 ÷ π) ≈ 0.19 m → use 190–200 mm

Rising main: take a velocity of about 1–1.5 m/s
  about 0.0056 m³ a second → cross-section about 0.004–0.0056 m² → bore about 75–85 mm,
  but a reciprocating pump delivers intermittently, with peaks about 3 times the average → in practice use about 130–150 mm

Weight of the pump rod: a 30 m wooden rod (about 150 mm square) with iron joints weighs about 0.5–1 t
  → hang a counterweight on the other end of a balance bob to offset part of it, or the engine wastes its effort lifting the rod
```

**Key points in making pumps**:

```
- Pump barrel: cast iron or cast bronze, bored round; mine water is often acid (coal-mine water) and corrodes cast iron;
  use cast bronze, or a wooden lining, where possible
- Piston and valves: seal the piston with several leather cups; valves of leather flaps with iron weight plates (clack valves)
  → leather wears out: keep a large stock of spares and schedule regular raising for replacement
- Pump-rod joints: wrought-iron strapping plates and bolts; inspect every joint; a broken rod smashes the pump at the bottom
- Fit a strainer on the intake (to stop lumps of coal and wood chips jamming the valves)
```

### 4.3 Winding: the winding engine

```
The simplest steam winding engine:
  rotative engine → gear reduction → drum (rope wound on it)
  above the drum is the headframe with a sheave on top; the rope passes over the sheave and hangs down the shaft carrying a cage or kibble

Balanced cages: two ropes wound in opposite directions on one drum, one cage going up while the other goes down
  → the weights of the two cages and empty tubs cancel, so the engine only lifts the coal itself and the rope
  → cuts the power needed by more than half; strongly recommended

Power: P = m × g × v ÷ η
  m: unbalanced mass (for a balanced system only the coal and part of the rope); v: winding speed;
  η: transmission and friction efficiency about 0.6–0.7

Example: shaft 50 m deep, balanced double cage, 400 kg of coal per wind, winding speed 0.8 m/s
  P = 400 × 9.8 × 0.8 ÷ 0.65 ≈ 4.8 kW → the 5 kW engine of ch. 05 is just right
  each wind: 50 ÷ 0.8 ≈ 63 s; with loading, unloading, acceleration and braking about 1 minute → about 2 minutes per trip
  about 30 trips an hour × 0.4 t = 12 t (theoretical); in practice about 5–8 t
  → about 50–80 t of coal per shift (10 hours)

Drum and reduction:
  drum diameter at least about 60 times the diameter of a wire rope, about 30 times that of a hemp rope
  (too small and the rope is bent sharply again and again and soon breaks wires)
  e.g. drum 1.2 m in diameter, winding speed 0.8 m/s → drum about 13 rpm
     engine at 100 rpm → gear reduction about 1:8 (in two stages)
```

![Balanced double-cage winding: the engine drives the drum through reduction gears; the drum has a band brake and a depth indicator; two ropes wound in opposite directions on the drum pass over the sheaves on the headframe, each carrying a cage, one up and one down; the cages run in guides, and the headframe has overwind stops](../../images/balanced-cage-hoist.svg)

*Figure: No people may be wound without brake, depth indicator, overwind protection and safety catches*

### 4.4 Ropes and safety factors

```
Safety factor = breaking load of the rope ÷ maximum working load

Minimum safety factors for winding ropes (order of magnitude from historical experience and modern regulations):
  coal and materials only: not less than about 6–7
  carrying people: not less than about 9
  → and ropes wear and rust, so after a period of use their actual strength falls

Maximum working load = (cage + tub + coal + the length of rope in the shaft) × g
  plus the shock of starting acceleration and emergency stops (multiply by a further 1.2–1.5)

Hemp rope vs wire rope:
- Hemp rope: you can make it yourself (see Rope and knots), but it is weak and rots when damp;
  in shafts deeper than 50 m the rope's own weight becomes a big problem
- Wire rope (used in mines from the 1830s): about 4–6 times as strong as good hemp rope of the same thickness,
  and far more durable. Needs the ability to draw large quantities of uniform iron or steel wire (see Plate and wire) and lay it into rope
  → the rope is the part of a winding system that most needs uniform testing

Testing:
✓ Cut a length from each batch of rope for a breaking test (load it with a lever and weights or a winch until it breaks),
  record the breaking load, calculate the permitted load from the safety factor, and write it on a board at the shaft top
✓ Inspect the whole length by eye before each shift: broken wires, rust, thinning, kinks, flattening
✓ If broken wires within one lay length (the length in which a strand makes one turn) exceed about 5%–10% of all wires,
  or the diameter has fallen by about 10%, replace the rope at once
✓ The connection between rope end and cage is the most likely to fail: use rope clamps or a poured socket, and regularly cut off a length and remake it
```

For the strength of ropes and safety factors in general see [Rope and knots – Safety factor](../07-everyday-living-skills/17-rope-and-knots.md#safety-factor-use-only-a-small-fraction-of-the-breaking-strength).

### 4.5 Safety devices for winding

```
Required (no people may be wound if any is missing):
1. Brake: a band or block brake on the drum that the driver can apply with one foot or hand to hold a loaded cage;
   preferably also a weight-applied brake that clamps on automatically when steam is shut off
2. Depth indicator: a pointer geared to the drum, or a slider on a lead screw, telling the driver where the cage is
   mark the drum conspicuously for the approach to the shaft top (paint, strips of cloth)
3. Overwind protection: a cage pulled past the shaft top hits the sheave, breaks the rope and falls back down the shaft
   → leave an overwind height (about several m) above the normal stopping position on the headframe,
     with stops there that shut off steam and apply the brake automatically when struck
4. Guides: the cage runs up and down wooden guides so it cannot swing and hit the shaft wall
5. Safety catches: spring-loaded dogs on top of the cage; if the rope breaks the springs are released
   and the dogs bite into the wooden guides and hold the cage (the same principle as a lift's safety gear)
6. Shaft top: fences and gates; the gates stay closed when the cage is not there, so people and tubs cannot fall in
7. Signals: bells between the shaft bottom, the shaft top and the engine house, with a uniform code written on the wall at each place
   e.g. 1 ring = stop; 2 rings = wind up; 3 rings = lower;
       before winding people, send a special "people" signal, and the driver answers with a signal to confirm
   ✓ The driver moves the engine only on a signal; any signal not clearly heard counts as "stop"

Rules for people:
- The winding-engine driver must be a specially trained adult and must not leave the controls while the engine is running
- When winding people, reduce the speed (to about half) and limit the number, written on the cage
- Never carry people in a kibble (unless it has guides and protection)
```

### 4.6 Other uses in mines

- **Ventilation**: large mines use an engine to drive a large fan or reciprocating air pump to exhaust air, which is much safer than burning a fire at the shaft bottom to create a draught (furnace ventilation); furnace ventilation is **forbidden** in mines with firedamp. For airflow and firedamp testing see [Coal and coke](03-coal-and-coke.md).
- **Surface haulage**: lay rails between the pit top, the coke yard and the wharf, worked by horses or by a stationary engine hauling a rope (see section 7).
- **Crushing and washing coal**: engines drive coal-crushing rolls and jig washers, improving coke quality (see [Coal and coke](03-coal-and-coke.md)).

---

## 5. Steam hammers and other workshop uses

### 5.1 Why a steam hammer is needed

```
The head of a water-powered hammer (see Water wheels, windmills and early mechanisation) is usually tens to one or two hundred kg,
and its lift and blow are limited by the cams and helve, so it cannot forge large pieces right through:
  - engine crankshafts, ships' propeller shafts, locomotive axles, large anchors, rolls
  - these forgings are over 100 mm in diameter; hand hammers and small water hammers only work the surface,
    leaving slag and voids inside unconsolidated → they crack from the inside in service

Steam hammer (Nasmyth, designed 1839, in production about 1842):
  the hammer head hangs directly from the piston rod of a vertical steam cylinder
  - admit steam: the piston lifts the head
  - exhaust: the head falls freely and strikes (single-acting)
  - or admit steam above the piston too, driving the head down (double-acting), for a much heavier blow
  - the operator controls it with a valve: it can strike crushing blows, or tap so lightly as to crack an eggshell in a glass without breaking the glass
```

### 5.2 Calculating the blow energy

```
Single-acting (free fall):
  E = m × g × h
  e.g. head (with piston and rod) 250 kg, falling 0.6 m
  E = 250 × 9.8 × 0.6 ≈ 1.5 kJ

Double-acting (steam pressure above):
  E = m × g × h + p × A × h
  e.g. as above, cylinder 200 mm in diameter (A ≈ 0.031 m²), steam at 0.3 MPa gauge
  added = 300000 × 0.031 × 0.6 ≈ 5.6 kJ
  E ≈ 1.5 + 5.6 ≈ 7.1 kJ

Comparison: one person swinging a 6 kg sledgehammer, head speed about 8 m/s
  E = ½ × 6 × 8² ≈ 0.19 kJ
  → one blow of this steam hammer equals about 35–40 sledgehammer blows, and it can strike tens to over a hundred times a minute

Steam consumption: one cylinder full per blow; at 60 blows a minute
  cylinder volume 0.031 × 0.6 ≈ 0.019 m³; saturated steam at 0.4 MPa (absolute) about 2.2 kg/m³
  about 0.04 kg per blow, about 2.5 kg a minute, about 150 kg an hour (about 200 kg with leakage)
  → about as much steam as a 5 kW engine uses; the boiler must have this capacity set aside separately
```

### 5.3 Construction and foundations

```
Main parts:
- Cylinder: vertical, with a valve chest on top (hand-worked slide valve or cock)
- Head (tup): cast iron or forged steel, with a replaceable upper die underneath (forged steel, hardened)
- Frame: two cast-iron standards or a single C-shaped standard, with guides keeping the head moving straight up and down
- Anvil block: a large block of cast iron carrying the lower die

The anvil block must be heavy: about 10–15 times the mass of the head (the falling parts)
  → if it is too light, the blow energy is absorbed by the anvil and the ground, the forging is not worked through, and the frame is shaken to pieces
  → for a 250 kg head, an anvil block of about 2.5–4 t

Foundations:
- Separate foundations for the anvil block and the frame: the anvil's vibration must not reach the frame and cylinder
- Under the anvil: rammed ground → stone or concrete pier → several layers of hardwood baulks (to absorb shock) → anvil block
- Fix the frame foundation with holding-down bolts
- Keep it well away from the building walls and other machine foundations, or it will shake the walls to cracks
```

![Single-frame steam hammer: a C-shaped single standard carries the cylinder and valve on top, and the piston rod moves the head up and down in guides; below is a separate anvil block on hardwood baulks and a stone pier, apart from the frame foundation](../../images/single-frame-steam-hammer.svg)

*Figure: The anvil block weighs about 10–15 times the head*

### 5.4 Steam hammer operating rules

```
1. Before starting, drain the condensate from the cylinder (otherwise on the first stroke the head is "held" by water and goes out of control)
2. Only one person works the valve, taking orders or signals only from the smith holding the tongs
3. When not forging, let the head down to rest on the lower die, or prop it on a sound wooden block,
   and close the steam valve; nobody puts a hand or head under a raised head
4. Grip the tongs firmly, and never with the handles pointing at the body: if the forging is struck off-centre the tongs spring out
   and can break ribs. Hold the handles to the side of the body
5. When the forging cools below dull red, stop and return it to the fire: hammering cold cracks it and makes fragments fly
6. Scale flying off at each blow is red hot: wear goggles, a leather apron and heavy boots
7. Upper and lower dies must be aligned and their faces parallel; an oblique blow can throw the forging out
8. Check the connection between piston rod and head every shift (if it parts, the head falls)
```

For forging itself see [Simple tool forging](../05-metallurgy/03-forging-simple-tools.md) and [Metalworking techniques](../05-metallurgy/04-metalworking.md).

### 5.5 Other workshop uses

| Use | Method | Power (approx.) | See |
|------|------|---------|------|
| Blast-furnace blowing | Engine drives a large blowing cylinder (piston type) directly | Small furnace 10–30 kW | [Scaling up iron and steel](04-scaling-up-iron-and-steel.md), [Blowing equipment and forges](../05-metallurgy/08-bellows-and-forges.md) |
| Rolling mill | Engine with a large flywheel drives the rolls; the flywheel stores energy to ride through the shock of the bite | Tens of kW and up | [Scaling up iron and steel](04-scaling-up-iron-and-steel.md) |
| Sawing timber | Line shaft drives a circular saw or a reciprocating frame saw | Circular saw about 2–5 kW | [Woodworking and tool maintenance](../07-everyday-living-skills/09-woodworking-and-tool-maintenance.md) |
| Milling flour | Line shaft drives millstones or roller mills | About 3–5 kW per pair of stones | [Grain and oil processing](../07-everyday-living-skills/14-grain-and-oil-processing.md) |
| Oil pressing, rice hulling | Line shaft drives the press screw or huller | About 2–5 kW | As above |
| Pumping town water | Engine drives plunger pumps delivering water to a high-level reservoir | Calculate as in 4.1 | [Water engineering and supply](../07-everyday-living-skills/10-water-supply.md) |
| Generating electricity | Engine drives a generator by belt | According to output | [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md) |

```
⚠️ Dust explosions in flour mills and sawmills:
  flour and wood dust suspended in air explode when they meet a spark (see the overview of this part)
  → clean and ventilate regularly; no naked flames; bearings must not overheat;
    electric lamps (later) must be enclosed; belts must not slip and rub hot for long
```

---

## 6. Steamboats

### 6.1 Why boats before trains

```
- Resistance in water is tiny at low speed: one horse towing from the bank can move a barge of several tens of t
- Boats need no roads or bridges: rivers and coasts are already there
- Engines on boats can be fairly heavy, so low-pressure engines will do; condensing with river water gives better efficiency than a locomotive
- The difficulty: if a boiler explodes or catches fire on a boat, there is nowhere to escape
```

For the construction, buoyancy and loading of river craft themselves see [Vehicles, boats and roads – On the water: rafts and boats](../07-everyday-living-skills/18-vehicles-boats-and-roads.md#on-the-water-rafts-and-boats).

### 6.2 How much power a boat needs

```
At moderate speeds the power needed is roughly proportional to the cube of the speed:
  double the speed and the power rises about 8 times → steamboats must be slow

Empirical formula (displacement hulls, for estimates):
  P ≈ Δ^(2/3) × v³ ÷ K
  P: propeller shaft power (kW); Δ: displacement (t); v: speed (m/s)
  K: about 35–55 (high for long, slim, smooth, flat-bottomed river boats; low for short, beamy boats)

Example: a 15 m river boat, 20 t displacement fully loaded, target speed 3 m/s (about 11 km/h)
  Δ^(2/3) = 20^(2/3) ≈ 7.4
  v³ = 27
  P ≈ 7.4 × 27 ÷ 45 ≈ 4.4 kW → the 5 kW engine of ch. 05 is just right
  for the same boat to run at 6 m/s: about 35 kW, with a much larger boiler and bunker: not practical

Upstream: speed over the ground = speed through the water − current
  in a 1.5 m/s current, the boat above makes only 1.5 m/s over the ground
  → going upstream through fast reaches is the real test of a steamboat's power; design for upstream

Coal: small non-condensing engine about 5–8 kg/kWh (see Steam engine principles and construction 9.1)
  4.4 kW × 10 h ≈ 44 kWh → about 220–350 kg of coal a day
  with a condenser about 3–5 kg/kWh → about 130–220 kg of coal a day
  → there must be coaling stations along the river, or burn wood collected on the way (about twice the weight of coal)
```

### 6.3 Paddle wheels

```
Principle: a large wheel on each side or at the stern; its floats push water back and the boat goes forward

Paddle "slip": the floats move through the water faster than the boat; the difference is the slip, about 15%–25%
  speed of the float centres = boat speed ÷ (1 − slip)

Example (continuing 6.2): boat speed 3 m/s, slip 20%
  float-centre speed = 3 ÷ 0.8 = 3.75 m/s
  take the circle through the float centres as 2.4 m in diameter → circumference about 7.5 m
  speed = 3.75 ÷ 7.5 × 60 ≈ 30 rpm
  → with the engine at 100 rpm, reduce about 1:3.3 by gears or belt

Proportions from experience:
- float width (along the shaft) about 1/3–1/2 of the wheel diameter, depth about 1/8–1/6 of the diameter
- immerse the floats about one float depth; do not bury them too deep (wastes power, splashes)
- side wheels: one each side on the same shaft; driving the two wheels separately helps steering
- stern wheel: one wide wheel at the stern; suits shallow, narrow rivers, and the hull can be very narrow

Advantages: shallow draught, can work shallow rivers with many sandbanks; slow-turning, driven directly by a slow engine;
      simple to make from wood and iron; easy to repair
Disadvantages: when the hull rolls the two wheels dip unequally, so they are inefficient at sea and in big waves;
      vulnerable to driftwood and ice; floats waste much energy slapping in and out of the water
→ first choice for rivers
```

![Side and stern paddle wheels: the side view marks the float-centre circle diameter D, float depth about 1/8–1/6 of D, immersion about one float depth, and draught; in plan the side wheels are on one shaft, float width about 1/3–1/2 of D; the stern wheel is one wide wheel at the stern](../../images/paddle-wheel-layout.svg)

*Figure: Paddle wheels have shallow draught and are the first choice for rivers*

### 6.4 Screw propellers

```
Principle: a propeller is like a screw turning in water; in theory it advances one "pitch" per revolution
  in practice it advances a little less; the difference is the slip, about 20%–30%

Speed needed = boat speed ÷ (1 − slip) ÷ pitch × 60

Example: the same boat, speed 3 m/s, slip 25%, pitch 1.0 m
  speed = 3 ÷ 0.75 ÷ 1.0 × 60 = 240 rpm
  → much faster than a paddle wheel; the engine needs step-up gearing, or a fast-running engine driving directly

Proportions from experience:
- diameter as large as possible (more efficient), but the blade tips need clearance from the surface and the hull; generally no more than about 0.7 times the draught
- pitch about 0.8–1.2 times the diameter
- 2–4 blades; cast iron or cast bronze; after casting, dress the blades evenly and balance statically

Stern shaft: the propeller shaft passes out through the hull and needs a stern tube
- bearings in the stern tube of hardwood (a very oily hardwood such as lignum vitae), lubricated by river water
- a stuffing box at the inboard end to stop leaks (like the stuffing box of the engine)
- thrust bearing: the propeller pushes the boat forward, and this thrust must be passed to the hull through thrust collars on the shaft

Advantages: unaffected by waves and rolling, nothing sticking out from the sides; suits the sea and large rivers
Disadvantages: needs deeper water; runs fast; casting, balancing and stern-shaft sealing are demanding
→ build once machine-shop and foundry skills are good; the first choice for sea-going vessels
```

### 6.5 Engines and boilers on boats

```
- Put the engine, boiler and bunker amidships to keep the boat in trim,
  with the centre of gravity as low as possible; seat the boiler on an iron or brick base insulated from the wooden hull
- Boiler feed: river water can be used directly with frequent blowdown; seawater scales extremely fast,
  so sea-going vessels must use a "surface condenser" (cooling water outside the tubes, steam inside) to return the condensate to the boiler
  (for feed-water treatment see Boilers and high-pressure steam)
- The funnel must stand well above the deck with a spark arrester on top, to keep sparks off sails, cargo and the wooden deck
- Fence off the moving parts of the engine and the paddle wheels with guards and rails; passengers must not go near
- Range: the bunker must hold enough coal for the run between two coaling stations plus half as much again
```

### 6.6 Safety on boats

```
Lesson from history: in the 19th century boiler explosions and fires on American river steamboats killed thousands,
  some explosions killing over a thousand at once. The causes were almost always:
  - holding down the safety valves and running over pressure to go fast and win business
  - suddenly feeding cold water after running short of water
  - overloading, and boilers going uninspected for years
→ boilers on boats must be inspected and operated strictly according to the Boilers and high-pressure steam chapter;
  seal the safety valves with lead; neither the captain nor the fireman has the right to hold them down

Other rules:
- limit passengers and cargo according to the size of the boat, and mark the load line (fully loaded waterline) on the hull
- everyone has a life-saving aid (blocks of wood, hollow gourds, cork lifebuoys),
  and the boat carries a small boat or raft
- carry lights when travelling at night; do not sail in high winds, floods or thick fog
- keep buckets of water, sand and axes on board; hold fire drills
- rescuing someone overboard: throw something that floats first, then send a swimmer in on a line
```

For first aid for falling overboard and drowning see [Acute symptoms – Drowning](../01-first-aid-and-family-health/05-acute-symptoms.md#drowning).

---

## 7. Railways

### 7.1 Why rails: rolling resistance

```
Resistance a vehicle must overcome = resistance coefficient × vehicle weight × g

Resistance coefficients (approx.):
  dirt road (dry): 5%–10%; over 15% when muddy
  good macadam road: 2%–4%
  wooden rails faced with iron strip: about 1%
  iron rails, iron wheels: about 0.2%–0.5%

A horse can pull about 500 N continuously for long periods (about 500 W, at about 1 m/s):
  macadam road (3%): 500 ÷ (0.03 × 9.8) ≈ 1.7 t (vehicle and load)
  iron rails (0.4%): 500 ÷ (0.004 × 9.8) ≈ 13 t
  → the same horse can haul about 7–8 times as much on rails
  → rails by themselves are a huge advance; you need not wait for locomotives

But gradients matter particularly on rails:
  each 1% of gradient adds resistance equal to 1% of the vehicle weight
  on a 1% upgrade: total resistance on rails goes from 0.4% to 1.4%, and the horse can haul only about 3.6 t
  → railways must be as level as possible: main lines preferably no steeper than about 1%, short lengths no more than about 2%–3%
```

For route selection, drainage of the formation and basic bridge building see [Vehicles, boats and roads – Roads](../07-everyday-living-skills/18-vehicles-boats-and-roads.md#roads) and [Vehicles, boats and roads – Bridges](../07-everyday-living-skills/18-vehicles-boats-and-roads.md#bridges).

### 7.2 Horse-drawn tracks first, locomotives later

```
The historical route, which is also the recommended rebuilding route:

Step 1: wooden waggonways (17th–18th-century collieries)
  wooden rails nailed to sleepers; horses haul coal waggons from the pit to the riverside wharf
  wooden rails wear quickly → nail wrought-iron strips on top

Step 2: iron rails + horses (or people pushing)
  rails rolled from wrought iron (needs a rolling mill, see Scaling up iron and steel)
  ✓ horses and people are enough to carry coal, ore and grain; settle the standards for track and vehicles first

Step 3: gravity and stationary engines
  - self-acting inclines: where coal goes downhill, lay two tracks on the incline;
    loaded waggons going down haul the empties up by a drum and rope at the top, with no power at all
  - rope haulage by stationary engine: put a steam winding engine at the top of a steep incline and haul the waggons up by rope
    (the same machine as for mine winding, see section 4)

Step 4: steam locomotives
  worth it only when traffic is too heavy to keep enough horses and lines too long to work by rope
  locomotives need fire-tube boilers of 0.5 MPa or more (see Boilers and high-pressure steam): the most demanding application in this chapter
```

### 7.3 Track

```
Gauge (distance between the inside faces of the two rails):
  standard gauge 1435 mm: modern main lines
  narrow gauge 600–1000 mm: recommended when rebuilding
    ✓ light rails, using less than half the material
    ✓ takes much sharper curves (radius about 30–60 m; standard gauge generally needs 200 m or more)
    ✓ narrow formation, less earthwork; locomotives and vehicles are small and easy to build
    ✗ narrow vehicles that cannot be very tall or fast; limited capacity
  → for mine, factory and wharf lines within a community, 600–760 mm is enough
  → use only one gauge throughout the community from the start, so all vehicles can run everywhere

Rails:
  early cast-iron rails (about 1 m long) were brittle and often broke → do not make rails of cast iron
  rolled wrought iron or steel of I or T section, each length about 4–6 m
  mass per metre: horse lines about 7–10 kg/m; small locomotives (5–10 t) about 12–20 kg/m
  → 1 km of single track (two rails) takes about 15–40 t of steel; this is why railways need iron and steel on a large scale

Sleepers: hardwood (or preservative-treated timber), about 1.2–1.5 m long (narrow gauge),
  spaced about 0.7–0.9 m; rails fixed to the sleepers with spikes or bolts
Ballast: broken stone, about 150–250 mm deep; drains, spreads the load and holds the sleepers
Joints: leave about 3–6 mm expansion gaps between rails (heat expansion and contraction), joined with fishplates and bolts
Curves: raise the outer rail slightly above the inner (superelevation) so vehicles do not lean outwards;
  on tight narrow-gauge curves widen the gauge by a few mm
```

![Cross-section of narrow-gauge track: cambered formation with drainage ditches on both sides, ballast about 150–250 mm deep, hardwood sleepers about 1.2–1.5 m long, I- or T-section rails fixed with spikes; narrow gauge 600–1000 mm](../../images/narrow-gauge-track.svg)

*Figure: Use only one gauge throughout the community*

### 7.4 How a locomotive works

```
The simplest steam locomotive = a locomotive-type fire-tube boiler + two cylinders + two or three pairs of coupled driving wheels

Key design features (all settled around the time of the Rocket in 1829; copy them directly):
1. Fire-tube boiler: square firebox + dozens of fire tubes, raises steam fast (see Boilers and high-pressure steam)
2. Exhaust draught: exhaust steam from the cylinders blasts up from a nozzle at the base of the chimney,
   drawing the flue gas through the fire tubes → the faster the locomotive runs, the more steam it uses and the fiercer the fire
   → the secret of a small boiler producing great power; without it the locomotive "runs out of breath"
3. Two cylinders with cranks at 90° to each other: at any position at least one cylinder can push,
   so the locomotive can start wherever it stops
4. Driving wheels coupled by rods: all driving wheels contribute to traction
5. Wheels: flanges on the inside (to prevent derailment), treads slightly coned (slightly smaller towards the outside)
   → a wheelset centres itself automatically on curves; this is the key to how railways turn corners
6. Spring suspension: leaf springs at every axlebox, so every wheel stays on the rail when the track is uneven
7. Sanding: drop dry sand in front of the driving wheels when the rails are slippery
8. Tender: a small locomotive needs water every few tens of km

A small narrow-gauge locomotive to build first (order of magnitude):
  total weight about 5–8 t, all of it on the driving wheels (no leading wheels)
  boiler about 0.6–0.8 MPa, two cylinders about 150–200 mm in diameter with a stroke of about 250–300 mm
  driving wheels about 0.6–0.8 m in diameter, power about 15–30 kW, speed about 10–20 km/h
```

![Small narrow-gauge steam locomotive: square firebox, fire-tube boiler, smokebox and blast nozzle, cylinder, crosshead and slide bars, connecting rod, two pairs of driving wheels joined by coupling rods, sandbox, brake blocks; the cranks on the two sides are at 90°](../../images/narrow-gauge-locomotive.svg)

*Figure: The exhaust draught lets a small boiler produce great power*

### 7.5 How much it can haul: adhesion and gradient

```
A locomotive hauls by friction ("adhesion") between driving wheels and rails; however strong it is, it cannot exceed:
  maximum tractive effort = μ × weight on driving wheels × g
  μ (coefficient of adhesion): clean dry rail about 0.2–0.25; wet about 0.15;
               leaves, oil or frost about 0.1; sanding can raise it to about 0.25–0.3

Tractive effort the cylinders can produce (two cylinders, estimate):
  F ≈ 0.85 × p × d² × s ÷ D
  p: boiler pressure (Pa, gauge); d: cylinder diameter; s: stroke; D: driving-wheel diameter (all in m)

Example: locomotive 7 t, all on the driving wheels, p = 0.7 MPa, d = 0.18 m, s = 0.28 m, D = 0.7 m
  cylinder tractive effort F ≈ 0.85 × 700000 × 0.0324 × 0.28 ÷ 0.7 ≈ 7.7 kN
  adhesion limit (wet rail, μ = 0.15): 0.15 × 7000 × 9.8 ≈ 10.3 kN
  → cylinder tractive effort is below the adhesion limit, so the wheels do not slip when starting  ✓
  (if the cylinder effort exceeds the adhesion limit, the driving wheels spin as soon as steam is applied: add weight or use smaller cylinders)

How heavy a train it can start (including the locomotive):
  resistance per t of train = (0.004 + gradient) × 1000 × 9.8 N
  level:      7700 ÷ (0.004 × 9800) ≈ 196 t
  1% grade:   7700 ÷ (0.014 × 9800) ≈ 56 t
  2% grade:   7700 ÷ (0.024 × 9800) ≈ 33 t
  → a 1% grade cuts the load to about 1/3 of that on the level
  → and once moving, power is limited: 20 kW at 3 m/s gives only about 6.7 kN of tractive effort
  → when laying out the line, prefer a longer route to reduce gradients; work steep sections by stationary engine and rope, or in portions
```

### 7.6 Brakes and signals

```
Stopping distance:
  s = v² ÷ (2a) + v × treaction
  a: deceleration (m/s²); treaction: time from the driver seeing danger to the brake blocks biting, about 2–4 s

Early trains had hand brakes only on the locomotive and a few vehicles, decelerating at about 0.3–0.5 m/s²
  Example: speed 8 m/s (about 29 km/h), a = 0.4 m/s², reaction 3 s
  s = 64 ÷ 0.8 + 8 × 3 = 80 + 24 = 104 m
  on a 1% downgrade subtract about 0.1 m/s² from the deceleration: s ≈ 64 ÷ 0.6 + 24 ≈ 131 m
  → the driver must be able to see obstructions more than 100 m ahead; go slower on curves, in fog and at night
  → when rebuilding, limit the maximum speed to about 20–30 km/h, and lower downhill

Method:
- fit a hand brake to every vehicle (lever or screw pressing wooden or cast-iron brake blocks),
  with a brakesman for every few vehicles, braking on the locomotive's whistle signals
- later, continuous brakes (one driver brakes all vehicles at once through a pipe running the length of the train):
  vacuum or air brakes; need reliable hoses and valves; adopt them as soon as you can
- always put on the hand brake of a parked vehicle and chock its wheels;
  at the end of sidings on gradients, put a "derailer" or sand drag so runaway vehicles stop there

Signals and operating rules:
- the greatest danger on a single-track railway is two trains on the same section heading towards each other
  → the "staff" system: each section of line has only one staff (a wooden or iron token engraved with the section name),
    and a driver may enter the section only while holding it; it is handed over at the next station
  → this is the simplest and most reliable method and needs no telegraph
- once there is a telegraph (see Batteries and electromagnetism), stations confirm by telegraph that "the section is clear"
- a uniform whistle code: e.g. one long blast = departing/attention; three short = brakes on; continuous short blasts = danger
- level crossings: gates and signs; locomotives whistle when approaching; nobody may walk, sit or sleep on the track
```

### 7.7 Railway safety

```
☠️ Being struck or run over: the commonest cause of death on railways
   → fence both sides of the line; restrict people at platforms and crossings;
     nobody stands between two vehicles when coupling them (use a shunting pole, or wait until they have stopped)
☠️ Derailment and overturning: speeding on curves, loose track, gauge spreading, spikes working loose
   → a lengthman walks and inspects the whole line every day; check the formation and bridges after rain
☠️ Runaways: parked vehicles not braked roll away down a gradient into trains or people
☠️ Locomotive boiler explosion: locomotive boilers have the highest pressure and the most shaking; rules as in Boilers and high-pressure steam
🔥 Sparks start fires in woods and haystacks along the line: fit a spark arrester to the chimney; clear dry grass along the line in the dry season
```

---

## 8. Steam traction engines and portable engines

### 8.1 Portable engines first

```
Portable engine (1840s): a small boiler and engine on a four-wheeled carriage;
  it does not move itself; horses draw it to the field, threshing floor or timber yard
  then a long belt drives a threshing machine, sawmill, pump or rice huller

Typical figures: about 3–8 kW, total weight about 1.5–3 t, boiler about 0.3–0.5 MPa (small locomotive-type fire-tube boiler)
Advantages:
✓ one machine works in turn for several villages (threshing at harvest, sawing in winter)
✓ much lighter and simpler than a traction engine; no drive to the wheels; does not damage roads
✓ can burn straw and firewood (with a larger firebox)
→ recommended as the first step in steam power for farming

Points of use:
- stand it on level ground with the wheels chocked
- belt about 10–20 m long, keeping the engine some distance from the threshing machine
  so that sparks from the chimney do not fall on the straw stack; fit a spark arrester
- keep buckets of water beside threshing and sawing sites; the fireman does not leave the boiler
```

### 8.2 Traction engines and steam ploughing

```
Traction engine (road locomotive, from the 1860s): a portable engine with gearing to the rear wheels,
  able to move itself and haul wagons
  typical: about 8–15 t, speed about 3–6 km/h, rear wheels about 1.5–2 m in diameter and about 0.4–0.5 m wide

Steam ploughing: a traction engine is too heavy to go on the land directly; it compacts the soil and sinks in
  historical method: two engines stand at either end of the field, each with a drum,
  hauling a multi-furrow plough back and forth on a wire rope → the engines themselves do not go on the land
  one set can plough about 5–10 ha a day

Why it is not recommended early in rebuilding:
✗ Too heavy: damages dirt roads and small bridges (check a bridge's capacity before crossing, see Vehicles, boats and roads)
✗ Expensive: two engines, several hundred m of wire rope, good gears and high-pressure boilers needed
✗ In small-scale farming, oxen and horses are better suited and need no coal
→ consider it once steel and wire rope are plentiful and large areas of flat land need breaking in

Safety:
- go downhill in low gear, slowly, with reliable brakes; historically many traction engines ran away downhill and overturned
- have someone guiding in front and behind; never drive through crowds
- guard the large rotating gears and the flywheel
```

---

## 9. Protection against entanglement injuries

All the machines in this chapter have one thing in common: once started they keep turning, with far more strength than a person. A steam engine does not stop because a hand has been caught, and the energy stored in the flywheel keeps it turning several more revolutions. **Protection must be in place before an accident happens.**

### 9.1 How entanglement happens

```
The most dangerous places (roughly in order of number of accidents):
1. Where a belt runs onto a pulley (the "in-running nip"): hands, sleeves and rags are carried in by the belt
2. Between two meshing gears, or two rollers turning towards each other (drafting rollers, mill rolls)
3. Keys, set-screw heads and coupling bolts sticking out of rotating shafts: they catch clothing and wind the person onto the shaft
   → even a smooth shaft, turning fast enough, can catch long hair and loose clothing
4. Reciprocating parts: crossheads, connecting rods, steam-hammer heads, loom sleys; they crush and strike
5. Falling belts: a belt that breaks or runs off lashes through the air

Typical situations:
- oiling bearings, wiping machines or clearing fluff while running
- shifting a running belt by hand, or climbing a ladder beside a turning line shaft to put on a belt
- sleeves, apron strings, long hair, scarves, gloves
- new workers, tired workers (the last few hours of a long shift), children
```

### 9.2 Order of protection

```
From most to least effective:
1. Eliminate: make projecting set-screw heads and keys flush; cut shaft ends short; use smooth couplings
2. Separate: guards and rails so people cannot touch moving parts ← the main measure
3. Stop quickly: each machine has its own stop handle; each shop has a way to tell the engine house to stop
4. Rules and training: lock-out and tag, no oiling or cleaning while running, dress rules
5. Personal protection: hair tied up under a cap, tight cuffs, no gloves on rotating machines

Do not rely on "being careful": people get tired and distracted, and once is enough
```

### 9.3 Making guards

```
Materials: boards, wooden palings, wire mesh, sheet iron; strong enough not to break when someone leans or falls on them

Principles for sizes:
- enclose the whole nip and moving part, not just one side
- mesh or gaps no larger than about 12 mm, and at least about 100 mm from the moving part
  (fingers cannot get in, and if they do they cannot reach)
- guard all belts, line shafts and couplings less than 2.5 m above the floor;
  best of all, put the whole line shaft above 2.5 m where people standing on the floor cannot touch it
- where belts pass through floors and walls, fence the openings
- put rails round the engine flywheel and crank (about 1 m away), and cover the pit under the flywheel
- guards must be easy to remove for maintenance, but must be put back afterwards;
  the machine may not be started until the guards are back (checked by the foreman)

Places that need frequent oiling: oil from outside the guard with a long-spouted oilcan, or pipe the oil cups to outside the guard
```

### 9.4 Emergency stops

```
- Each machine: the belt-shifter handle of the fast and loose pulleys is the stop handle; place it where the operator can reach it instantly
- Each shop: run a pull cord from every shop to the engine house that rings a bell there
  → on hearing it the driver shuts off steam at once and applies the flywheel brake (band brake)
  → without a brake, an engine with a large flywheel keeps turning for a minute or two after steam is shut off
- Write on the wall of each shop: what the stop signal is, where the engine house is, and who is responsible
- Drill regularly: record how many seconds it takes from pulling the bell to the line shaft stopping
```

### 9.5 Operating rules: lock-out and tag

```
Before anyone does maintenance, changes a belt, cleans, or climbs inside a machine:
1. Tell the driver and the foreman
2. Have the engine shut off and stopped (or shift this machine's belt to the loose pulley and take it off)
3. Hang a tag on the engine's steam valve and lock it:
   "Maintenance in progress, do not start — (name)", with the person doing the work keeping the key
4. Make sure it really has stopped: push a pulley gently by hand to see whether it is driven
5. When finished: refit all guards, count the tools, everyone stands clear, the same person removes the tag and lock, then tells the driver to start

Before starting:
- the driver rings a bell or blows a whistle and waits a few seconds before opening steam, so everyone can stand clear of the machines

Dress:
- tie long hair up and tuck it into a cap; no scarves or necklaces
- tie sleeve cuffs tight; no loose coats or long aprons; tuck shirts in
- no gloves when working rotating machines (lathes, drilling machines, rollers): a glove is caught more easily than a hand

Management:
- new workers work alongside experienced ones for at least several weeks before minding a machine alone
- limit the hours of each shift, with rest between shifts; fatigue is a major cause of accidents
- no children under 16 in machine shops
- record, discuss and improve the guarding after every accident (including near misses in which nobody was hurt)
```

For making occupational safety a matter of organisation see [From technology to industry](../../../docs/11-工业革命重建/12-从技术到工业.md).

### 9.6 First aid after entanglement

```
1. Give the stop signal at once (pull the bell, shout "Stop!"), and at the same time shift this machine's belt to the loose pulley
2. Do not pull the trapped person out by force: once the machine has stopped, turn the pulleys backwards or dismantle parts to free them
3. Call 120 (if you can get through)
4. Stop bleeding: direct pressure for heavy bleeding; a tourniquet if necessary
5. Severed fingers or limbs: wrap in a clean damp cloth, put in a plastic bag, and put the bag in iced water
   (not in direct contact with the ice); send it with the casualty to hospital
6. Crushed limbs: beware the special dangers of crush injury (shock and kidney failure may follow when the pressure is released)
7. Torn-off scalp: press with a clean cloth to stop bleeding, and wrap the torn scalp and send it too
```

For first aid see [Wound care – Stopping bleeding](../01-first-aid-and-family-health/02-wounds-and-injuries.md#1-stop-the-bleeding) and [Bone injuries – Crush injuries](../01-first-aid-and-family-health/03-bone-and-joint-injuries.md#crush-injury).

---

## 10. Difficulty and risk

| Item | Difficulty | Risk | Prerequisites | Notes |
|------|------|------|------|------|
| Line shafts and belt drives | ⭐⭐ | ☠️☠️☠️ | Lathe, cast-iron pulleys, leather | Technically easy; the most entanglement accidents |
| Spinning jenny, flying shuttle | ⭐⭐ | ☠️ | Carpenter, blacksmith | Can be done first |
| Roller spinning machines, carding engine | ⭐⭐⭐⭐ | ☠️☠️ | Precision turning, gears, wire drawing | Need large numbers of identical parts |
| Power loom | ⭐⭐⭐⭐ | ☠️☠️ | Cams, stop motions | Noise, flying shuttles |
| Mine drainage | ⭐⭐⭐ | ☠️☠️☠️ | Atmospheric or Watt engine, bored pump barrels | When the pumps stop, the people underground are in danger |
| Mine winding | ⭐⭐⭐ | ☠️☠️☠️☠️ | Rotative engine, wire rope, brakes | Broken ropes, overwinds, falls |
| Steam hammer | ⭐⭐⭐ | ☠️☠️☠️ | Large castings, heavy anvil block | Hammer head, flying tongs and scale |
| Portable engine | ⭐⭐⭐ | ☠️☠️☠️ | Small fire-tube boiler | Boiler and sparks |
| River paddle steamer | ⭐⭐⭐ | ☠️☠️☠️☠️ | Low to medium-pressure boiler, hull | Boiler, fire, falling overboard |
| Screw steamer | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Cast propeller, stern-shaft seal | As above |
| Horse-drawn railway | ⭐⭐⭐ | ☠️☠️ | Rolled iron rails | Do this first |
| Steam locomotives and railway operation | ⭐⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Fire-tube boilers, large quantities of rail, organisation | The most demanding |
| Traction engines, steam ploughing | ⭐⭐⭐⭐ | ☠️☠️☠️ | High-pressure boilers, large gears, wire rope | Not recommended for now |

Difficulty: ⭐ reading and understanding only → ⭐⭐⭐⭐⭐ needs years of experience and a large team; risk: ☠️ low → ☠️☠️☠️☠️☠️ one mistake can kill several people.

```
The commonest causes of failure:
✗ The engine is built but there are not enough machines for it to drive → it spends most of its time running light and burning coal
✗ Crooked line shafts, unbalanced pulleys → half the power lost in friction, bearings burning every day
✗ Spinning-machine parts each made differently, so breakages cannot be replaced → a machine stands idle waiting for one part
✗ Skipping horse-drawn track and building locomotives directly → no track, vehicles or rules, and the locomotive cannot run
✗ No guards and no stop rules → casualties in the first month, and workers afraid to go near the machines
✗ Overpressure and low water in ship and locomotive boilers → the most dangerous of all
```

---

## 11. Checklists

### Before building a workshop

- [ ] Worked out which machines to drive and the power each needs; engine size matched to the load
- [ ] Plan and section of the workshop drawn: engine, line shaft, each machine, gangways and exits
- [ ] Line shaft more than 2.5 m above the floor; roof beams can take the belt pull
- [ ] Pulley diameters and belt widths calculated as in 2.2 and 2.3; rim speeds within safe limits
- [ ] Every machine has fast and loose pulleys and a belt shifter

### Before starting up

- [ ] Boiler inspected and passed according to [Boilers and high-pressure steam](06-boilers-and-high-pressure-steam.md)
- [ ] All belts, gears, couplings and flywheels guarded and railed
- [ ] Projecting set-screw heads and keys made flush or covered
- [ ] Every shop has a stop bell-pull to the engine house, and it has been drilled
- [ ] Lock-out and tag rules written and posted on the wall; every worker has learned them
- [ ] First-aid kit, tourniquet and stretcher in the workshop, and someone who can use them

### Mine winding and drainage

- [ ] Pumps chosen for about 1.5 times the wet-season inflow, with a standby
- [ ] Winding rope breaking-tested, with an adequate safety factor (not less than about 9 for people)
- [ ] Brake, depth indicator, overwind protection, safety catches, shaft-top gates and signals all in place
- [ ] Winding-engine driver a specially trained adult

### Boats and railways

- [ ] Load line and maximum number of people marked on the boat; a life-saving aid for everyone
- [ ] Horse-drawn line built first; one gauge throughout; gradients no more than about 1%–2%
- [ ] Hand brake on every vehicle; parked vehicles braked and chocked
- [ ] Staff system on single-track lines; uniform whistle code
- [ ] Speed limits on boards beside the line

### Every day

- [ ] Stop and oil before starting; check belts and guards
- [ ] Ring the bell before starting and wait for people to stand clear
- [ ] Patrol while running, checking bearing temperatures and unusual noises
- [ ] Sweep up fluff, sawdust and dust at the end of the shift
- [ ] Record running hours, coal used, faults and near misses

---

## Related chapters

- ⏮️ [Boilers and high-pressure steam](06-boilers-and-high-pressure-steam.md) - **the boiler behind every machine in this chapter: design, safety fittings, inspection and operating rules**
- ⏮️ [Steam engine principles and construction](05-steam-engine-principles-and-construction.md) - the 5 kW rotative engine and coal consumption used in this chapter's examples
- ⏭️ [Basic chemical industry](../../../docs/11-工业革命重建/08-基础化学工业.md) - the other half once you have power and iron: acids, alkalis and fertilisers
- 🔗 [Water wheels, windmills and early mechanisation](01-water-wheels-windmills-and-early-mechanisation.md) - gears, the forerunners of line shafts, water-powered spinning mills and forge hammers
- 🔗 [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md) - lathes, cone pulleys, back gears and interchangeable parts
- 🔗 [Coal and coke](03-coal-and-coke.md) - opening up mines, ventilation and firedamp protection
- 🔗 [Scaling up iron and steel](04-scaling-up-iron-and-steel.md) - rolled rails, wire and large forgings
- 🔗 [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md) - replacing line shafts with electric motors
- 🔗 [From technology to industry](../../../docs/11-工业革命重建/12-从技术到工业.md) - the factory system, standardisation and occupational safety
- 🔗 [Vehicles, boats and roads](../07-everyday-living-skills/18-vehicles-boats-and-roads.md) - basics of roads, bridges and wooden boats
- 🔗 [Textiles, sewing and tanning](../07-everyday-living-skills/07-textiles-sewing-and-tanning.md) - hand spinning, weaving, and tanning leather for belting
- 🔗 [Thermodynamics and power machinery](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md) - principles of steam engines and comparing energy sources

---

**Remember: a steam engine's worth lies in how many machines it drives, how much water it pumps and how much freight it moves. Build stationary engines first, mobile ones later; guard every belt and every gear before starting up: the machine will not stop because it has caught a person.**
