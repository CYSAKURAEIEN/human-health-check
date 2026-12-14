# Steam Engine Principles and Construction

> **The steam engine was not first driven by steam "pushing" but by steam "disappearing": when the steam condenses, the cylinder becomes a vacuum and atmospheric pressure pushes the piston down. Build this clumsy low-pressure machine first, then work step by step towards high pressure**

## ⚠️ Safety first

**This chapter is written only for the case where civilisation has collapsed and there is no ready-made power at all.** While you can find ready-made engines, electric motors and pumps, use them first; the steam engine is worth putting dozens of people and a year or two into rebuilding only after all of these are used up.

- 💥 **Boiler explosion is the deadliest danger of the steam engine**, and this chapter does not cover boilers. Boiler design, wall-thickness calculations, safety valves, water gauges, hydraulic testing and operating rules are all in [Boilers and High-Pressure Steam](../../../docs/11-工业革命重建/06-锅炉与高压蒸汽.md). **No boiler may be fired that has not been hydraulically tested according to that chapter and fitted with a safety valve and a water gauge.** The Newcomen atmospheric engine in the first half of this chapter needs steam only just above atmospheric pressure, which is one of the reasons to build it first
- 💥 **Water hammer and "hydraulic lock"**: condensate collects in a cold cylinder; the piston strikes the incompressible water and can blow off the cylinder cover or bend the connecting rod. Open the drain cocks before every start and warm the engine slowly
- 🔥 **Steam burns** are worse than scalds from boiling water; an invisible jet of high-pressure steam can cut skin directly. When steam leaks, shut the valve and wait for the pressure to fall; never feel for it or try to block it by hand. For burns, see [Wound Care - Scalds and burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#scalds-and-burns)
- 💥 **Flywheel bursts**: a cast-iron flywheel turning too fast flies apart, and the pieces can go through walls. A governor is a must, and the rim speed of the flywheel must not exceed about 25 m/s
- ⚙️ **Drawing in**: flywheels, cranks, connecting rods and belts turn without pause and can draw in clothing, hair and hands. Moving parts must be fenced; operators tie up their hair and wear no loose clothing; repairs only with the engine stopped
- ☠️ **Carbon monoxide**: burning coal or wood in a badly ventilated boiler house can poison people; see [Accidents at Home and on the Road - Carbon monoxide poisoning](../01-first-aid-and-family-health/07-home-and-traffic-accidents.md#carbon-monoxide-poisoning)
- 🔥 Cylinder and steam-pipe surfaces are above 100°C; lag them and mark the hot areas

In an accident, call 120 at once if you can reach help; if not, give first aid as in part 01.

For an overview of thermodynamics and the properties of steam, see [Thermodynamics and Power Machinery](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md); this chapter goes as far as building.

---

## 1. Principle: atmospheric pressure and vacuum

### 1.1 How large atmospheric pressure is

```
1 standard atmosphere ≈ 101 kPa
→ about 10 N (the weight of about 1 kg) on every square centimetre
→ about 101 kN (the weight of about 10 t) on every square metre

We do not normally feel it because it acts on both sides — inside and outside
the body, on both sides of a piston — and cancels out
Remove the air from one side (make a vacuum) and the atmospheric pressure on the
other side becomes a real force

Example: a piston 30 cm across, area = π × 0.15² ≈ 0.0707 m²
    With a perfect vacuum beneath, the force of the atmosphere
    ≈ 101 kPa × 0.0707 m² ≈ 7.1 kN
    About the weight of 720 kg — far beyond the strength of one person
```

For the basics of atmospheric pressure, see [Physics - Atmospheric pressure: pumps and siphons](../08-basic-science/02-physics.md#44-air-pressure-pumps-and-siphons).

### 1.2 How steam makes a vacuum

```
Steam at 100°C and 1 atm has about 1700 times the volume of the same mass of
liquid water

Fill a vessel with steam, then cool it with cold water:
  the steam condenses back to water, shrinking to about 1/1700 of its volume
  → almost nothing is left in the vessel: a vacuum (in fact a "partial vacuum")

The vacuum actually reached depends on the temperature after cooling:
  cooled to about 40°C, the remaining water vapour is at about 7 kPa (absolute)
  cooled to about 60°C, about 20 kPa
  add the air mixed in (leaking in, dissolved in the water),
  and early engines got only to about 30-50 kPa (absolute) in the cylinder
  → the effective pressure difference across the piston was about 50-70 kPa,
    about a half to two-thirds of an atmosphere
```

### 1.3 Three experiments on the principle

Do the experiments first so that everyone involved sees the power of atmospheric pressure with their own eyes, then build the machine.

```
Experiment 1: crushing a can
Materials: a thin sheet-iron can (better with a screw cap), a fire, a basin of
cold water, tongs
1. Pour a little water into the can (about 1-2 cm deep) and boil it open on the
   fire
2. Let it boil for about a minute so the steam drives the air out
3. Grip it with tongs and quickly turn it upside down into the cold water (mouth
   down, under the water)
4. The can is crushed with a "bang"
→ Explanation: the steam condensed, leaving the can almost empty, and the
  atmosphere outside crushed it
⚠️ The can and the steam are very hot; wear thick gloves and keep your face away
```

```
Experiment 2: Papin's piston (the first "steam piston engine", built by Papin
in 1690)
Materials: a metal tube with a smooth bore (about 5 cm bore, about 40 cm long,
      closed at one end),
      a wooden piston that slides in it (sealed with oiled hemp cord or leather
      round the outside),
      a piston rod, cord, pulley, a weight
1. Stand the tube upright, closed end down, with about 1 cm of water inside
2. Put the piston in and push it down to just above the water
3. Heat the bottom of the tube; the water boils and the steam pushes the piston
   to the top
4. Take away the fire and cool the tube with a wet cloth or cold water
5. The steam condenses; atmospheric pressure pushes the piston down, lifting
   the weight by the cord and pulley
Calculation: piston area = π × 0.025² ≈ 0.00196 m²
      Ideal force ≈ 101 kPa × 0.00196 m² ≈ 200 N
      In practice only about 50-100 N (incomplete vacuum, leaks, friction),
      enough to lift about 5-10 kg
→ Explanation: this is the whole principle of the steam engine, but each stroke
  takes minutes — too slow
```

```
Experiment 3: measuring the vacuum
Fit a thin glass tube (or clear hose) to the tube of experiment 2, its lower end
in a basin of water
→ the height the water is drawn up after condensing × 9.8 kPa/m ≈ the pressure
  difference reached
   Example: water drawn up 5 m → difference about 49 kPa, about half an
   atmosphere
→ Check the vacuum in condensers and cylinders the same way later (or with a
  mercury vacuum gauge)
```

![Papin's piston experiment: ① heat the bottom of the tube and the steam pushes the piston up; ② take away the fire and cool it, the steam condenses and the tube is almost empty; ③ atmospheric pressure pushes the piston down, lifting a weight of about 5-10 kg by cord and pulley](../../images/papin-piston-experiment.svg)

*Figure: each stroke takes minutes, but this is the whole principle of the steam engine*

### 1.4 Why it does work: a little thermodynamics

```
A steam engine turns the heat of fuel into mechanical work, but most of the heat
is thrown away; this is set by the laws of physics
(see the second law of thermodynamics). The largest share that can ideally be
converted (Carnot efficiency):

  Maximum efficiency = 1 − T_cold ÷ T_hot   (T in kelvin, K = °C + 273)

Example 1: steam at 100°C (373 K), condensed at about 50°C (323 K)
     Maximum efficiency = 1 − 323 ÷ 373 ≈ 13%
Example 2: steam at 0.3 MPa gauge, about 144°C (417 K), exhausting straight to
     the atmosphere (100°C, 373 K)
     Maximum efficiency = 1 − 373 ÷ 417 ≈ 11%
Example 3: the same 0.3 MPa steam, exhausting to a condenser (about 50°C, 323 K)
     Maximum efficiency = 1 − 323 ÷ 417 ≈ 23%

Conclusions:
✓ At low pressure a condenser gains more than raising the pressure
  → this is why Watt's low-pressure condensing engines ruled for fifty years
✓ Real engines reach only a small part of this limit (steam leaks, heat loss
  from the cylinder, friction)
```

For a table of saturated-steam temperature and pressure, see [Thermodynamics and Power Machinery - Properties of water and steam](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#2-properties-of-water-and-steam).

---

## 2. The historical route and shortcuts you can copy

### 2.1 The road travelled in history

| Date | Engine | Principle | Efficiency (about) | Main use |
|------|------|------|---------|---------|
| 1698 | Savery's "Miner's Friend" | Steam presses on the water directly; condensing sucks water up; no piston | About 0.5% | Pumping, but low lift and the joints often burst |
| 1712 | Newcomen atmospheric engine | Cold water sprayed into the cylinder condenses the steam; the atmosphere pushes the piston | 0.5%-1% | Mine pumping, for seventy years |
| 1770s | Newcomen engine improved by Smeaton | As above, with better proportions and workmanship | About 1%-1.4% | Pumping |
| 1776 | Watt pumping engine | Separate condenser; cylinder kept hot | About 2%-3% | Pumping, with coal use cut to about a quarter |
| 1780s | Watt rotative double-acting engine | Double action, parallel motion, governor, sun-and-planet gear | About 3%-4% | Factory power |
| About 1800 | Trevithick high-pressure engine | High-pressure steam exhausted to the atmosphere; no condenser | About 5%-7% | Locomotives, small power units, Cornish pumping |
| After 1850 | Compound, triple expansion | Steam expands in two or three cylinders in turn | 10%-20% | Ships, large factories |
| After the 1880s | Steam turbine | High-speed steam strikes blades | 20%-40% | Electricity generation |

![Timeline of steam-engine development: Savery about 0.5%, Newcomen 0.5%-1%, Smeaton about 1%-1.4%, Watt pumping engine about 2%-3%, rotative double-acting engine about 3%-4%, Trevithick high-pressure engine about 5%-7%, compound and triple expansion 10%-20%, steam turbine 20%-40%](../../images/steam-engine-timeline.svg)

*Figure: each step up in efficiency came from one key improvement*

### 2.2 Why build the Newcomen engine first

```
✓ Low pressure: the boiler needs only a little above atmospheric (a few kPa
  gauge);
  if it bursts it is nothing like as deadly as a high-pressure boiler
  — the force comes from the atmosphere, not the boiler
✓ Low precision: a layer of water on top of the piston seals it, so the engine
  works even with a bore a few millimetres out
✓ Simple construction: no slide valve, crank or flywheel; valves can be worked
  by hand at first and automated later
✓ Modest materials: the cylinder can be cast iron or bronze, or in the very
  earliest trials rolled and joined copper sheet;
  the beam is timber; chains and pump rods wrought iron
✓ A clear use: draining mines — without drainage there are no deep coal mines,
  and so no coal to burn in steam engines (see Coal and Coke)

Drawbacks:
✗ Enormous coal consumption; worth it only at the pit head (where there is
  endless small coal)
✗ Only reciprocating pumping; cannot drive rotating machinery directly
✗ Very bulky: an engine of a few kW needs an engine house two or three storeys
  high
```

### 2.3 Recommended order for rebuilding

```
Step 1 Experiments on the principle (section 1.3)
  People: 2-3  Time: a few days  Prerequisites: sheet iron, metal tube

Step 2 A small Newcomen engine (section 3)
  People: 10-20 (founders, smiths, carpenters, masons, labourers)
  Time: about 6-18 months
  Prerequisites: able to cast a cast-iron or bronze cylinder about 30 cm across
        and about 1.5 m long (see Scaling Up Iron and Steel);
        able to forge wrought-iron chain and pump rods; large timber; a brick or
        stone engine house
  Precision: bore within about 2-3 mm

Step 3 A Watt pumping engine with a separate condenser (section 4)
  Prerequisites: a boring mill (see Precision Machine Tools and Measurement),
  bore within about 0.5-1 mm
  Coal use falls to about a quarter to a third of the Newcomen engine's

Step 4 A rotative double-acting engine (sections 4 and 5)
  Prerequisites: a lathe that can turn shafts and pistons several dozen
  centimetres across; able to scrape flat surfaces (slide valve); able to forge
  a crankshaft
  Precision: cylinder about 0.1-0.2 mm; slide-valve faces scraped so they let
  light through nowhere and steam through nowhere
  → this is the mainstay of factory power; section 5 of this chapter gives a
    complete worked design

Step 5 Medium-pressure non-condensing, high-pressure and compound engines
  Prerequisites: a boiler that withstands over 0.3 MPa gauge, inspected to the
  rules
  → for the boiler, see Boilers and High-Pressure Steam; the engine itself is
    built like step 4, only stronger

Shortcuts:
✓ The principles are known, so there is no need to grope for decades as history
  did: step 2 need only work;
  do not polish the Newcomen engine — move on to steps 3 and 4 as soon as you
  can
✓ With salvaged materials at hand (steel tube, seamless gas-cylinder shells, old
  engine cylinder liners, bearings, spring steel), you can skip casting and
  boring — but make sure the material can withstand the pressure and
  temperature
✓ In step 4, use a crosshead and guides instead of Watt's parallel motion, and a
  crank instead of the sun-and-planet gear
  (historically those two existed only to get round other people's patents)
```

---

## 3. The Newcomen atmospheric engine

### 3.1 Construction and working cycle

```
Main parts:
- Boiler: on the ground floor of the engine house, like a large covered pan,
  making steam only just above atmospheric pressure
- Cylinder: mounted vertically above the boiler, open at the top
- Piston: hung by a chain from one end of the beam; a layer of water always kept
  on top of it (water seal)
- Beam (rocking beam): pivoted in the middle on the wall of the engine house,
  like a see-saw
- Pump rods: hung from the other end of the beam, reaching down the shaft to
  work the pumps below
- Valves: steam valve (boiler to cylinder), injection valve (cold water sprayed
  into the cylinder),
          eduction valve (lets out condensate), snifting valve (lets out air)

Working cycle (about 10-15 strokes a minute):
1. The pump-rod end is heavier and pulls its end of the beam down, drawing the
   piston to the top of the cylinder;
   meanwhile the steam valve is open and steam fills the cylinder (driving out
   air and what is left from last time)
2. Close the steam valve, open the injection valve; a jet of cold water sprays
   into the cylinder
3. The steam condenses and the pressure in the cylinder falls sharply
4. Atmospheric pressure pushes the piston down, the other end of the beam rises,
   and the pump rods lift water
5. Condensate and injection water run away down the eduction pipe; back to
   step 1
```

![Section of a Newcomen engine: boiler below; the piston in the open-topped cylinder has a water seal and hangs by a chain from one end of the beam; the pump rods hang from the other end down the shaft; steam valve, injection valve, eduction valve, snifting valve and cistern](../../images/newcomen-engine.svg)

*Figure: a jet of cold water condenses the steam and the atmosphere pushes the piston down*

### 3.2 Design calculation: a small Newcomen engine

```
Aim: drain water from a mine 20 m deep

Chosen:
  Cylinder bore D = 0.30 m → piston area A = π × 0.15² ≈ 0.0707 m²
  Effective pressure difference Δp ≈ 40 kPa (a conservative figure for early
  engines)
  Piston stroke L = 1.2 m
  n = 10 strokes a minute

Piston force F = Δp × A = 40000 Pa × 0.0707 m² ≈ 2.83 kN
Work per stroke W = F × L = 2.83 kN × 1.2 m ≈ 3.4 kJ
Power P = W × n ÷ 60 = 3.4 kJ × 10 ÷ 60 ≈ 0.57 kW
  → equal to about 6-8 people working continuously (one person can keep up
    about 75-100 W)

Water raised:
  Taking about 60% efficiency for pumps and transmission, useful power
  ≈ 0.57 × 0.6 ≈ 0.34 kW
  Flow Q = P ÷ (ρ × g × h) = 340 W ÷ (1000 kg/m³ × 9.8 m/s² × 20 m)
        ≈ 0.0017 m³/s ≈ 1.7 L/s ≈ 6 m³/h
  → about 150 m³ a day, enough for the inflow of a small coal pit

Balancing the forces at the two ends of the beam:
  The pump-rod end (pump rods, pump buckets, counterweight) must be heavier than
  the piston end, by enough
  to pull the piston to the top during the steam stroke; but not too heavy,
  or the atmosphere must lift that extra weight as well when it pushes the
  piston down
  → usually make the pump-rod end heavier by about 10%-20% of the piston force,
    adjusted with a counterweight box
```

```
Historical reference: the first Newcomen engine, at Dudley Castle in England,
1712
  Cylinder bore about 0.53 m, about 12 strokes a minute, about 4 kW
  Drained water from about 50 m down, a little over ten m³ an hour
```

### 3.3 Coal and water consumption

```
The Newcomen engine's greatest waste: each injection of cold water cools the
cylinder itself,
and more than half of the next charge of steam goes into heating the cylinder
again, doing no work

Estimate for the example above:
  Cylinder volume = 0.0707 m² × 1.2 m ≈ 0.085 m³
  Steam to fill it (100°C, density about 0.6 kg/m³) is only about 0.05 kg
  but actual use is about 0.15-0.2 kg (three to four times as much, all wasted
  reheating the cylinder)

Injection water per stroke:
  1 kg of steam condensing gives off about 2260 kJ;
  1 kg of cold water warming from about 15°C to about 60°C takes up about 190 kJ
  → about 12 kg of cold water per kg of steam; about 2 kg of cold water a stroke

Coal:
  At 0.5% efficiency, a 0.57 kW engine must burn about 114 kW of heat
  Calorific value of coal about 25-29 MJ/kg
  → about 14-16 kg of coal an hour, about 350 kg a day
  → worth it only at the pit head, burning small coal that cannot be sold
```

### 3.4 Construction points

```
1. Engine house
   - Brick or stone, the walls able to take the repeated shocks of the beam:
     the wall carrying the beam (bob wall)
     about 0.8-1.2 m thick, on solid foundations
   - Boiler on the ground floor, cylinder on the floor above, the beam pivot at
     the top
   - Roof ventilated; boiler chimney above the roof

2. Cylinder
   - Cast iron (best) or bronze, walls about 2-3 cm thick, cast upright, with a
     flange at the lower end
   - Grind the bore back and forth with a lap (coarse sand and water, or a wooden
     bar fitted with cutters, worked by hand)
   - Requirements: bore within about 2-3 mm everywhere, no lumps or sand holes in
     the bore
   - For casting methods, see Advanced Casting; for large iron castings, Scaling
     Up Iron and Steel

3. Piston
   - A cast-iron disc about 1-2 cm smaller than the bore
   - A ring of thick leather nailed round the edge, or oiled hemp cord wound on,
     as a seal
   - About 3-5 cm of water always kept on top (topped up slowly from the
     cistern);
     the water seals the gap and keeps the leather wet so it does not scorch

4. Beam
   - A single hardwood log (oak, elm, locust and the like), about 5-7 m long,
     about 40 cm × 50 cm in section;
     if timber that large is not available, build it up from two or three,
     clamped with iron bands and bolts
   - Arch heads at both ends, the chains wrapping over the curved faces,
     so the piston rod and pump rods always move straight up and down, not
     pulled askew
   - The central gudgeon forged in wrought iron, resting in iron or bronze
     bearings

5. Boiler
   - A low-pressure boiler needing only a few kPa gauge, but it must still have a
     safety valve (or an open standpipe as a water-seal relief pipe)
     and a visible water level; for methods and requirements, see Boilers and
     High-Pressure Steam
   - Early ones were riveted from copper or iron plate, with an arched top, fired
     directly underneath

6. Valves and automatic gear
   - Steam valve: a flat slide valve or a cone valve, between the boiler top and
     the cylinder bottom
   - Injection valve: water from a cistern high up, sprayed into the bottom of
     the cylinder by its head of pressure
   - At first opened and shut by hand (historically by a valve boy, one per
     shift)
   - Once running well, make it automatic: hang a "plug rod" from the beam; pegs
     on the rod knock the valve levers open and shut on the up and down strokes
     — one of the earliest pieces of "automatic control"

7. Pumps
   - Below ground, lift pumps (bucket pumps), the barrel of cast iron or bored
     timber,
     the bucket with a leather non-return valve
   - One stage lifts no more than about 50-60 m; deeper shafts use several
     stages,
     each lifting water to an intermediate cistern from which the next stage
     pumps
```

### 3.5 Commissioning the Newcomen engine

```
1. Cold check: rock the beam by hand (with a winch); the piston moves smoothly
   through its full stroke, touching neither the cylinder bottom nor the mouth
2. Check the boiler as required by Boilers and High-Pressure Steam, then light
   it; first raise steam with the steam valve shut
3. Open the steam valve and let the steam drive the air out of the cylinder
   through the snifting valve (the "snifting clack")
4. Close the steam valve, open the injection valve, and see whether the piston
   comes down
5. If it does not: check the cylinder for leaks (enough water on the piston,
   lower flange tight),
   whether the injection water is plentiful and cold enough, whether the air has
   been driven out completely
6. If it comes down too hard and strikes the bottom: the pump-rod end is too
   light or the load too small; add counterweight;
   fit timber buffer beams (spring beams) under the cylinder and beam
7. Work the valves by hand until everyone is practised and knows the timing of
   every step, then fit the automatic gear
```

---

## 4. Watt's improvements

All of Watt's improvements revolve around one problem: **the cylinder should not be cooled.** Move the condensing out of the cylinder, and the rest of his inventions follow from that.

### 4.1 The separate condenser

```
How:
- Keep the cylinder hot all the time (a steam jacket round it, then lagging)
- Beside the cylinder build a separate condenser standing in cold water,
  connected by a pipe and valve
- On the working stroke open the connecting valve; the steam in the cylinder
  rushes into the condenser and is condensed there by a spray of cold water
- The condenser stays at a vacuum, so the cylinder becomes a vacuum too, and the
  piston is pushed

An air pump is essential:
- Condensate, injection water and leaked-in air build up in the condenser
- A piston pump (air pump) worked by the beam pumps them out continuously
- The warm water pumped out goes into the "hot well" as boiler feed (saves fuel,
  and it is soft water)

Effect:
✓ The cylinder is no longer reheated every stroke; coal for the same work falls
  to about 1/4-1/3
✓ The condenser holds a vacuum of about 15-25 kPa (absolute), better than in the
  Newcomen cylinder

Prerequisites:
- The cylinder must be bored round and straight, because water can no longer be
  kept on the piston (it would enter the hot cylinder and boil)
  → historically Watt's engine only truly succeeded after Wilkinson's boring
    mill of 1774
- The piston sealed with hemp packing and grease (tallow), later with cast-iron
  piston rings (see section 5.4)
```

![Watt pumping engine: the cylinder with steam jacket and lagging stays hot; steam passes through the connecting valve into a condenser standing in cold water and is condensed by a spray; the air pump pumps condensate, cooling water and air into the hot well, and the warm water becomes boiler feed](../../images/watt-separate-condenser.svg)

*Figure: the cylinder is no longer cooled, and coal use falls to about 1/4-1/3*

### 4.2 From single to double action

```
Single acting: steam on one side of the piston only; the return stroke by
gravity (enough for pumping)
Double acting: both ends of the cylinder closed; steam admitted to each side of
       the piston in turn,
       while the other side is open to the condenser (or exhausts to the
       atmosphere)
       → both strokes do work; the same cylinder gives about twice the power,
         and turns more smoothly
       → to drive rotating machinery (mills, textile machines, machine tools),
         double action is a must

New problems double action brings:
✗ The piston rod must push as well as pull, so it can no longer be a chain; it
  needs a rigid rod
✗ Where the piston rod passes through the cylinder cover it must be sealed →
  stuffing box (see section 5.5)
✗ Valve gear is needed to switch admission and exhaust between the two sides
  automatically → slide valve (see section 5.6)
```

### 4.3 Parallel motion and the crosshead

```
Problem: the end of the beam moves in an arc, but the piston rod must move in a
straight line; a rigid connection would bend the piston rod

Watt's parallel motion (1784):
  A linkage of several bars in which one point moves in a near-straight line
  over part of its travel;
  the piston rod is attached at that point — ingenious, but awkward to design
  and adjust

The shortcut for rebuilding — a crosshead and guides:
  A sliding block (crosshead) on the end of the piston rod, sliding between two
  straight guide bars
  The connecting rod joins the crosshead at one end and the crank at the other
  → the guides take the side thrust of the connecting rod; the piston rod
    carries only axial force
  → needs only two planed (or scraped) guide bars; easier to make and maintain
    than parallel motion
  → later almost every horizontal steam engine used this arrangement
```

### 4.4 Crank, sun-and-planet gear and flywheel

```
Turning reciprocating motion into rotation:
- Crank and connecting rod: the simplest. Watt invented the "sun-and-planet
  gear" (the planet wheel rolling round the sun wheel, doubling the speed as a
  bonus) only because someone else had patented the crank
- When rebuilding, just use a crank

The crank's "dead centres":
  With the piston at either end, connecting rod and crank lie in a straight
  line, and no amount of force will turn the crank
  → a single-cylinder engine gets past dead centre on the flywheel's momentum
  → stopped on dead centre it cannot start; bar the flywheel round with a lever
    (barring) to move it off
  → two cylinders with cranks set 90° apart can start from any position (all
    locomotives do this)
```

### 4.5 The centrifugal governor

```
Purpose: when the load falls and the speed rises, the governor automatically
closes the steam; when the load rises, it opens it
Principle (conical pendulum):
  Two heavy balls hang on either side of a vertical spindle, which the engine
  turns
  The faster it turns, the wider and higher the balls fly; through links the
  balls move a sleeve up and down the spindle,
  and the sleeve, through levers, closes or opens the throttle valve

Height of the conical pendulum (vertical distance from the ball centres to the
pivot):
  h = g ÷ ω²   (ω is the governor spindle's angular speed in rad/s;
               ω = 2π × r/min ÷ 60)

Example: spindle at 60 r/min → ω ≈ 6.28 rad/s → h ≈ 9.8 ÷ 39.5 ≈ 0.25 m
         spindle at 75 r/min → ω ≈ 7.85 rad/s → h ≈ 9.8 ÷ 61.7 ≈ 0.16 m
  → the speed changed by only 25%, the height by about 9 cm, enough to work a
    valve
  → the higher the speed, the smaller the change in height for the same change
    in speed, and the more "sluggish" the governor
    so a simple conical-pendulum governor spindle usually works at about
    40-80 r/min,
    driven from the main shaft in proportion by belt or gears

Improvement (Porter governor): a heavier central weight on the sleeve
  lets the spindle turn faster, with more governing force and more sensitivity

Common problems:
✗ "Hunting" (speed swinging back and forth): the governor is too sensitive or
  the valve has play
  → add a damper (a small piston in oil) to reduce sensitivity
✗ Governor does not act: sleeve and spindle sticking; clean and oil them
  regularly
⚠️ If the governor belt breaks, the engine "runs away" (faster and faster until
   the flywheel bursts)
  → the governor drive must be reliable; on important engines fit an overspeed
    trip that shuts off the steam automatically
```

![Centrifugal governor: two flyballs hang from a pivot at the top of the vertical spindle; links from the balls move the sleeve, and the sleeve works the throttle valve through a lever; conical-pendulum height h = g ÷ ω², about 0.25 m at 60 r/min and about 0.16 m at 75 r/min](../../images/centrifugal-governor.svg)

*Figure: faster, the balls fly higher, the sleeve rises and the steam is closed down*

---

## 5. Designing a single-cylinder double-acting rotative steam engine

This is the mainstay for rebuilding factory power: horizontal, single cylinder, double acting, slide-valve gear, crosshead, crank, flywheel and centrifugal governor; it can run condensing or exhaust straight to the atmosphere. Below is a complete estimate for an engine of about 5 kW.

### 5.1 The power formula

```
Indicated power (the work done by the steam in the cylinder):
  P_ind = p_mean × A × L × n × 2 ÷ 60
  p_mean: mean effective pressure (Pa), the average over a stroke of the
          pressure difference across the piston
  A: piston area (m²)
  L: stroke (m)
  n: crankshaft revolutions per minute
  2: double acting, two working strokes per revolution

Brake power (actually delivered at the flywheel shaft):
  P_brake = P_ind × mechanical efficiency   (about 0.75-0.85 for small engines)

Mean piston speed:
  v = 2 × L × n ÷ 60   (m/s)
  → generally about 1-2 m/s; any faster and the valves and ports cannot pass the
    steam in and out in time, and wear is heavy
```

### 5.2 Estimating the mean effective pressure

```
Admission: steam is cut off when the piston has travelled part of its stroke
(the cut-off, e.g. 50%)
Expansion: for the rest of the stroke the steam in the cylinder does work by
expanding, its pressure gradually falling

Ideal mean pressure (taking steam roughly to obey p × V = constant):
  p_mean,ideal = p1 × e × (1 + ln(1 ÷ e)) − p_back
  p1: absolute pressure at admission; e: cut-off; p_back: absolute pressure on
  the exhaust side

In practice multiply by a "diagram factor" (valve throttling, port losses, early
release, etc.),
about 0.7-0.8 for small slide-valve engines

Example: boiler at 0.3 MPa gauge, about 0.35 MPa (absolute) left at the cylinder
         after pipes and valves
    Cut-off e = 0.5, ln(2) ≈ 0.693
    Non-condensing, exhausting to atmosphere, p_back ≈ 0.11 MPa (absolute)
  p_mean,ideal = 0.35 × 0.5 × 1.693 − 0.11 ≈ 0.296 − 0.11 ≈ 0.19 MPa
  p_mean,actual ≈ 0.19 × 0.8 ≈ 0.15 MPa

  The same engine with a condenser, p_back ≈ 0.02 MPa:
  p_mean,ideal ≈ 0.296 − 0.02 ≈ 0.28 MPa, actual about 0.22 MPa
  → about half as much power again, for almost the same coal
```

### 5.3 Worked example: a 5 kW factory engine

```
Aim: about 5 kW brake power, driving the line shaft of a small workshop (see
Applications of Steam Power)
Steam: boiler at 0.3 MPa gauge, non-condensing (do the simple version first,
add a condenser later)

1. Choose speed and stroke
   n = 100 r/min, stroke L = 0.40 m
   Mean piston speed v = 2 × 0.40 × 100 ÷ 60 ≈ 1.33 m/s  ✓ (between 1 and
   2 m/s)

2. Find the bore
   Indicated power needed = 5 kW ÷ 0.8 ≈ 6.3 kW
   A = P_ind × 60 ÷ (p_mean × L × n × 2)
     = 6300 × 60 ÷ (150000 × 0.40 × 100 × 2)
     ≈ 0.0315 m²
   D = √(4 × A ÷ π) ≈ 0.20 m
   → bore 200 mm, stroke 400 mm (a stroke of about 1.5-2.5 times the bore is a
     common proportion)

3. Piston rod
   Estimate the maximum force with full boiler pressure on the piston (to be
   safe):
   F = 0.3 MPa × 0.0314 m² ≈ 9.4 kN
   Allowable stress for wrought iron about 35 MPa (allowing for fatigue under
   repeated tension and compression):
   Section = 9400 ÷ 35000000 ≈ 2.7 × 10⁻⁴ m² → diameter about 19 mm
   It must also not bend in compression (buckling); in practice take about
   35-40 mm (about 1/5-1/6 of the bore)

4. Crank and connecting rod
   Crank radius = stroke ÷ 2 = 0.20 m
   Connecting rod about 5 times the crank radius = 1.0 m
   (too short and the side thrust on the crosshead is large and the guides wear
   fast)

5. Crankshaft
   Forged in wrought iron or mild steel, main journals about 80-100 mm
   (carrying torque, the weight of the flywheel and bending from the piston
   force at once)

6. Cylinder wall thickness
   By the thin-cylinder formula the stress is very small
   (σ = p × D ÷ (2 × t); only about 1.5 MPa with t = 20 mm)
   The wall thickness is really set by casting and later reboring: take about
   18-25 mm
   ⚠️ This only shows the cast-iron cylinder is not the weak point; pressure
      safety depends on the boiler,
      see Boilers and High-Pressure Steam

7. Steam consumption
   Steam admitted per stroke = 0.0314 × 0.40 × 0.5 ≈ 0.0063 m³
   Saturated steam at 0.35 MPa about 1.9 kg/m³ → about 0.012 kg a stroke
   200 strokes a minute → about 2.4 kg/min ≈ 143 kg/h
   Plus cylinder condensation and leakage (about 30%-50%) → about 200 kg/h
   → about 40 kg of steam per kWh. The boiler must make about 200 kg of steam an
     hour
```

### 5.4 The flywheel

```
In a single-cylinder engine the turning force varies greatly in one revolution
(near zero at dead centre); the flywheel stores energy to even out the speed

Estimate:
  Work per revolution W = 2 × p_mean × A × L ≈ 2 × 150000 × 0.0314 × 0.40
  ≈ 3.8 kJ
  Largest swing of energy in a revolution ΔE ≈ 0.25 × W ≈ 940 J (rule of thumb
  for single-cylinder double-acting engines)
  Allowed speed fluctuation Cs: about 0.03 (±1.5%) for general machinery,
  about 0.01-0.02 for spinning and weaving
  Moment of inertia the flywheel needs I = ΔE ÷ (Cs × ω²)
    ω = 2π × 100 ÷ 60 ≈ 10.5 rad/s, ω² ≈ 110
    I = 940 ÷ (0.03 × 110) ≈ 285 kg·m²

  For a rim-type flywheel (most of the mass in the rim) I ≈ m × r²
    Take a mean rim radius r = 0.8 m (about 1.6 m diameter)
    m = 285 ÷ 0.64 ≈ 450 kg of cast iron in the rim

Check the rim speed:
  v = ω × r = 10.5 × 0.8 ≈ 8.4 m/s
  ⚠️ Keep cast-iron flywheel rims below about 25 m/s; beyond that centrifugal
     force tears them apart
  → this example is within safe limits; but if the governor failed and the
    speed rose to three times, it would be on the edge of danger

Making it:
- Cast in one piece, or cast in two halves joined with bolts and shrunk-on iron
  rings
- Fix the hub to the shaft with a key (a tapered iron key)
- Balance it statically once fitted: let the flywheel turn freely on its shaft;
  if it always stops in the same position, that side is heavy;
  add weight inside the rim opposite or drill some away from the heavy side,
  until it will stop in any position
```

![General arrangement of a horizontal single-cylinder double-acting steam engine: cylinder and valve chest, piston rod and stuffing box, crosshead and guides, connecting rod, crank, crankshaft and eccentric, flywheel, governor and throttle valve; bore 200 mm, stroke 400 mm, crank radius 0.20 m, connecting rod about 1.0 m, flywheel about 1.6 m diameter](../../images/horizontal-steam-engine.svg)

*Figure: the 5 kW worked example, 100 r/min*

### 5.5 The stuffing box

```
Where the piston rod passes through the cylinder cover and the valve spindle
through the valve-chest cover, they must slide yet not leak steam

Construction:
- A projecting sleeve on the cover (the stuffing box), its bore about 10-15 mm
  larger than the piston rod
- A few turns of packing inside: greased hemp or cotton cord; later soaked in a
  mix of graphite and oil
- A gland on top, pulled down by two bolts

In use:
✓ Tighten just enough to stop steam leaking, no more (too tight burns the
  packing and scores the rod)
✓ A little moisture while running is normal
✓ Replace the packing when it goes hard and black
```

### 5.6 The slide valve and valve gear

```
D slide valve (invented by Murdoch in 1799; the commonest):
  A flat "valve face" on the side of the cylinder, with three ports:
    two steam ports at the ends, leading to each end of the cylinder
    one exhaust port in the middle
  The slide valve is an inverted box sliding back and forth on the valve face,
  all enclosed in the valve chest,
  which is full of steam from the boiler
  - Valve moved one way: one steam port is uncovered, admitting steam to that
    end of the cylinder;
    the other steam port is connected by the valve's cavity to the exhaust port
  - Valve moved the other way: the reverse
  - The valve is driven by an eccentric on the crankshaft (an eccentric is in
    effect a small crank)

Port size (from the velocity of steam in the ports):
  Port area ≈ piston area × mean piston speed ÷ steam velocity
  Admission about 30 m/s, exhaust about 20 m/s (the exhaust port must be larger)
  Example: 0.0314 m² × 1.33 m/s ÷ 20 m/s ≈ 0.0021 m² ≈ 21 cm²
      Port length about 0.8 times the bore = 16 cm → width about 1.3 cm

Key dimensions:
- Steam lap (outside lap): how far the valve overlaps the outer edge of the port
  in mid position
  → with it, admission can be cut off part way through the stroke so the steam
    can do work by expanding
  → with lap about 0.6-0.8 times the port width, cut-off is about 65%-75%
  → the more lap, the earlier cut-off, the less steam used, but the less power
- Lead: how much the port is already open when the piston reaches the end of its
  stroke (about 1-3 mm)
  → admits steam early to "cushion" the piston at the end, for a smooth reversal
- Eccentric throw = port width + steam lap
  Example: 1.3 cm + 1.0 cm ≈ 2.3 cm
- Setting of the eccentric: 90° ahead of the crank, plus an "angle of advance"
  (to allow for lap and lead, generally about 20°-35°), finally adjusted on
  assembly as in section 7.2

Workmanship:
✓ The faces of the valve and valve seat must be scraped flat (see scraping in
  Fitting and Machining),
  checked with marking blue for even contact; leaks waste steam directly
✓ Leave an adjustable thread between the valve spindle and the eccentric rod,
  for setting the position
```

![The three positions of a D slide valve: in mid position both steam ports are covered, with the steam lap marked; moved to one side, one end takes steam while the other is connected through the valve cavity to the exhaust port](../../images/d-slide-valve.svg)

*Figure: eccentric throw = port width + steam lap*

```
Reversing:
  Simple engines: slacken the eccentric, turn it to the symmetrical other
  position and fix it again
  Engines that reverse often (locomotives, winders, ships): two eccentrics with
  "Stephenson link motion";
  moving a lever switches between forward and reverse, and also changes the
  cut-off
  → for this mechanism, see Applications of Steam Power
```

### 5.7 The condenser (optional, but strongly recommended)

```
On a fixed engine with plenty of water, a condenser raises the power by about
half for almost the same coal

Jet condenser (the easiest):
- A sealed cast-iron or riveted iron box, the exhaust pipe entering at the top
- Cooling water sprayed in from the top, mixing directly with the steam
- An air pump at the bottom draws out water and air together
- Cooling water: about 20-30 kg of cold water per kg of steam (less the colder
  the water)
  This example, about 200 kg/h of steam → about 4-6 m³/h of cooling water
- The air pump worked from the crosshead or crankshaft through levers, its
  displacement about 1/6-1/8 of the cylinder volume

Surface condenser (later):
- Steam outside the tubes, cold water inside (or the other way round); the
  condensate does not mix with the cooling water
- The condensate is clean and can go straight back to the boiler; essential at
  sea (sea water must not enter the boiler)
- Needs a great deal of copper or brass tube; hard to make
```

---

## 6. Construction steps

### 6.1 What you need

```
People (one 5 kW engine):
  2-4 founders, 2-3 smiths, 2-3 turners and borers, 2-3 fitters, 1-2
  patternmakers, several labourers; 1 experienced person in overall charge
Equipment:
  A cupola able to pour about 0.5 t of iron (see Scaling Up Iron and Steel)
  A boring mill (or a large lathe that can take a boring bar), lathe, planer or
  the means to scrape by hand
  A forge and heavy hammers for large forgings (preferably a water-powered
  hammer)
Materials (about):
  Grey cast iron about 1.5-2 t (cylinder, covers, piston, valve chest, flywheel,
  bedplate, bearing pedestals)
  Wrought iron or mild steel about 200-300 kg (crankshaft, piston rod,
  connecting rod, bolts)
  Bronze about 20-40 kg (bearing brasses, valve-spindle nuts)
  Hemp, cotton, grease, graphite (packing and lubrication)
Time: with the equipment above and skilled workers, about 3-6 months; the first
engine usually takes twice as long
```

### 6.2 Casting the cylinder

```
1. Make the wooden pattern: cylinder outline, end flanges, valve-face boss,
   steam passages,
   allowing for shrinkage (about 1% for cast iron) and machining (about 5-8 mm a
   side in the bore)
2. The steam passages and bore are formed with sand cores; the passage cores are
   long and thin and need core-irons and vents
3. Pour it upright (or, if cast on its side, with the bore to be machined
   downwards),
   so sand and slag float up into the riser at the top, which is cut off later
4. Use grey iron: grey fracture, can be turned and bored; white iron cannot be
   machined
5. Cool slowly: leave it in the mould 1-2 days before knocking out, to prevent
   internal stresses and cracks
6. After fettling, inspect: a clear ring when struck; no large sand holes or
   shrinkage; steam passages clear (check with a light and a rod)
```

For casting methods, see [Advanced Casting](../05-metallurgy/07-advanced-casting.md); for grey cast iron, see [Advanced Casting - Cast iron](../05-metallurgy/07-advanced-casting.md#7-cast-iron).

### 6.3 Boring the cylinder

```
Boring the cylinder is the most precise and most critical step in building the
whole engine
For building the boring mill itself, see Precision Machine Tools and Measurement

Key points:
- The boring bar passes right through the cylinder and is supported in bearings
  at both ends (Wilkinson's key improvement),
  so the bore comes out straight, not bell-mouthed from an overhanging bar
  sagging
- The cylinder stays still; the boring bar turns the cutter head and feeds
  slowly
- Cutting speed: about 5-10 m/min for cast iron with carbon-steel tools
  200 mm bore: r/min = speed ÷ (π × diameter) ≈ 8 ÷ 0.63 ≈ 13
- 2-3 roughing cuts of about 1-2 mm each; a very light finishing cut (about
  0.2 mm) with slow feed

Steps:
1. First set the centres at both ends so the boring bar lies on the cylinder
   axis (measure from the bore with scriber and calipers)
2. Rough bore, stopping to let the work cool (heat from cutting upsets the size)
3. Finish bore
4. Check: with inside calipers or a bore gauge, measure at both ends and the
   middle,
   top, bottom, left and right; error no more than about 0.1-0.2 mm
5. A taper or ovality out of limits can take another finishing cut; an oversize
   bore is matched by the piston
6. At the same setting, face both end flanges so the faces are square to the
   bore
```

### 6.4 Piston and piston rings

```
Piston:
- A cast-iron disc about 1-2 mm smaller than the bore, with 2-3 ring grooves
  turned in its rim
- The centre hole made taper, to fit the taper end of the piston rod, locked
  with a nut

Piston rings (Ramsbottom's cast-iron spring rings of 1852, still used today):
1. Cast an iron tube (or cut from thick-walled tube)
2. Turn rings about 3% larger outside than the cylinder bore
3. Cut out a short piece to make a gap, so that when the ring is closed to the
   bore about 0.5-1 mm of gap is left
   (allowance for thermal expansion)
4. Close it and put it into the cylinder, then check: against the light, almost
   no light shows between ring and wall
5. Fit in the grooves, with the gaps of the rings 120° apart so steam cannot
   leak straight through

Without cast-iron rings:
- Turn one wide groove in the piston rim, fill it with hemp soaked in grease and
  graphite, and press it in with a junk ring
  (the practice of Watt's day); needs regular adjustment and renewal
```

### 6.5 Other parts

```
Piston rod: forged in wrought iron, turned round, as smooth as possible (at the
       stuffing box); a taper end into the piston,
       the other end into the crosshead, both fixed by taper and nut or cotter
Crosshead and guides: crosshead of cast or wrought iron, sliding faces lined
       with bronze or white metal;
       guides planed or scraped, strictly parallel to the cylinder axis
Connecting rod: forged in wrought iron, with adjustable "big end" and "small
       end";
       bronze brasses, the clearance taken up with cotters and shims as they wear
Crankshaft: forging it whole in wrought iron is the hardest forging of all;
       it can also be built up: a straight shaft with a cast or wrought-iron
       crank disc, the crankpin shrunk or pressed in
Main bearings: cast-iron pedestals, bronze brasses, an oil cup on top
Eccentric and strap: eccentric sheave of cast iron in two halves clamped on the
       shaft; strap of bronze, or cast iron lined with bronze
Valve chest and cover: cast iron, the joint faces scraped flat, with oiled
       millboard or an asbestos substitute between
Bedplate: a one-piece cast-iron bed is best; without large castings use a
       hardwood frame
       on a brick, stone or lime-concrete foundation, holding-down bolts set in
       the foundation
```

### 6.6 Lubrication

```
✓ Bearings, crosshead, eccentric: vegetable oil, animal oil or salvaged engine
  oil, dripped from oil cups
✓ Cylinder and slide valve: a high-temperature "cylinder oil"
  - Tallow and other animal fats break down in hot steam to acids that corrode
    the cylinder and valve faces
  - Where there is mineral oil (salvaged engine oil, gear oil), prefer it
  - Use a "displacement lubricator" (a small pot in which condensate sinks to the
    bottom and pushes the oil into the steam pipe)
    so the oil goes into the cylinder with the steam
✓ Fill all oil cups before starting each shift; walk round about every hour
  while running
✗ A bearing without oil "runs hot" within minutes (bronze and shaft seize,
  heating and smoking)
```

---

## 7. Erection, adjustment and trial running

### 7.1 Erecting and aligning

```
1. Foundation: about 3-5 times the weight of the engine, brick, stone or
   concrete, cured long enough before the engine goes on
2. The cylinder axis and crankshaft axis must be at right angles and in the same
   horizontal plane
   - Stretch a fine line along the cylinder axis, through the centre of the
     cylinder, all the way to the crankshaft
   - Check with a square that the crankshaft is at right angles to the line
   - Check with a level that cylinder, guides and crankshaft are all level
3. Guides parallel to the line (measure at both ends, vertically and
   horizontally)
4. With the connecting rod on, bar the engine round a full turn by hand, checking
   for no binding or striking anywhere
5. With the piston at either end, leave about 5-10 mm clearance to the cover,
   as equal at both ends as possible
   (adjust the length of the joint between piston rod and crosshead)
```

### 7.2 Setting the slide valve

```
Finding dead centre:
1. Bar the engine round until the crosshead is near one end; scribe a line on
   the guide in line with the crosshead,
   and at the same time make a mark on the flywheel
2. Keep barring past dead centre until the crosshead comes back to the same
   line, and make another mark on the flywheel
3. Exactly halfway between the two marks is true dead centre; turn the flywheel
   there
4. Find dead centre at the other end the same way

Setting the valve:
1. Crank on front dead centre: measure how far the front steam port is open
   (lead)
2. Crank on back dead centre: measure how far the back port is open
3. If the two leads differ: adjust the valve-spindle length (on its thread) to
   make them equal
4. If both leads are too large or too small: turn the eccentric on the shaft
5. Adjust again and again until both leads are about 1-3 mm and equal, then
   tighten the eccentric
6. Check the cut-off: bar round until the front port just closes, and measure
   how far the crosshead has travelled;
   do the same for the back; they should be roughly equal
```

### 7.3 Trial running

```
⚠️ The boiler must already have been hydraulically tested and fitted with a
   safety valve and water gauge as in Boilers and High-Pressure Steam

1. Hydraulically test the cylinder and valve chest on their own (pressure and
   method as in the boiler chapter),
   looking for sand holes weeping in the castings
2. Fill all oil cups; oil the cylinder and slide valve by hand
3. Open the drain cocks at both ends of the cylinder
4. Bar the engine off dead centre
5. Open the steam valve very slightly, letting a little steam warm the engine
   for about 10-20 minutes:
   the drain cocks give water first, then steam, and the cylinder feels evenly
   warm
6. Open the steam gradually; the engine starts to turn slowly; run it light for
   about half an hour,
   listening, feeling the bearings (you can keep your hand on them: below about
   60°C)
7. Close the drain cocks; check the governor acts (open the steam more and see
   whether the speed is held)
8. Add load gradually, watching the speed and listening; run several days
   before full load
9. Stopping: close the steam valve → open the drain cocks → in winter drain all
   water (against frost cracking)
```

### 7.4 Measuring power

```
Indicator (Watt's invention): a small cylinder connected to the engine cylinder,
  its piston pressing on a spring,
  with a pencil on top; the paper moves back and forth with the crosshead, the
  pencil up and down with the pressure
  → the area of the closed curve drawn (the indicator diagram) = the work of one
    stroke
  → it shows whether admission is enough, cut-off sharp, exhaust free, and the
    valves set right

Prony brake (measuring actual output power):
  Clamp two wooden brake blocks on the flywheel or a pulley, tightened with
  bolts to make friction
  A long horizontal arm attached to the blocks, its far end bearing on a scale
  P = 2π × n × F × R ÷ 60
    n: r/min; F: force read on the scale (N); R: arm length (from shaft centre
    to scale, m)
  Example: R = 1.0 m, scale reads 50 kg (about 490 N), 100 r/min
      P = 2 × 3.14 × 100 × 490 × 1.0 ÷ 60 ≈ 5.1 kW
  ⚠️ The blocks get hot and smoke; cool them with water; do not run the test too
     long
```

![Prony brake: two wooden brake blocks clamped above and below the flywheel, tightened with bolts; a long horizontal arm from the blocks bears on a platform scale, P = 2π × n × F × R ÷ 60](../../images/prony-brake.svg)

*Figure: about 5.1 kW with R = 1.0 m, the scale reading 50 kg, at 100 r/min*

---

## 8. Troubleshooting

| Symptom | Possible causes | Remedy |
|------|---------|------|
| Will not turn when steam is put on | Stopped on dead centre; drain cocks not open, full of water; steam valve blocked | Bar off dead centre; open the drain cocks; check the valves |
| Strong at one end, weak at the other (a "heavy-light" beat) | Unequal lead or cut-off at the two ends | Reset the valve as in 7.2 |
| Thumping in the cylinder | Water (water hammer); piston striking the cover; piston loose | Open the drain cocks; check clearances; tighten the piston nut |
| Knock at each reversal | Too much clearance in the big and small ends or main bearings | Adjust the cotters, add shims |
| Exhaust blows steam all the time, little power | Piston rings leaking; slide valve not flat, leaking | Stop and inspect rings and bore; rescrape the slide valve |
| Steam blowing from the packing | Packing worn or unevenly tightened | Tighten the gland evenly; repack |
| Bearing hot and smoking | No oil; too tight; out of line | Stop at once; inspect when cool; scrape the brasses, adjust |
| Speed surging up and down | Governor too sensitive or sticking; play in the valve | Add damping; clean and oil; take up the play |
| Speed rising out of control | Governor belt broken, throttle valve stuck | **Shut the main steam valve at once**; everyone keep out of the plane of the flywheel |
| Poor vacuum in the condenser | Air leaks; too little or too warm cooling water; air pump worn | Find leaks with soapy water; more cooling water; repair the air pump |
| Score marks in the bore | Too little lubrication; grit in the water or steam | Improve the oiling; check the boiler feed |
| Whole engine shaking | Foundation loose; flywheel out of balance | Tighten the holding-down bolts; rebalance |

```
⚠️ Rule: with any unusual noise, heat or steam, stop first, let the pressure
   down, then inspect
⚠️ Never touch moving parts or tighten bolts by hand while the engine is running
```

---

## 9. Efficiency and coal consumption

### 9.1 Comparing engines

```
Calorific value of coal about 29 MJ/kg (good bituminous coal); 1 kWh = 3.6 MJ

Coal per kWh of useful work ≈ 3.6 ÷ (efficiency × 29)
```

| Engine | Overall efficiency (about) | Coal per kWh (about) | Notes |
|------|-----------|---------------|------|
| Newcomen engine | 0.5%-1% | 12-25 kg | Only at the pit head |
| Watt pumping engine | 2%-3% | 4-6 kg | With condenser |
| This chapter's 5 kW non-condensing engine | About 1.5%-2.5% | 5-8 kg | Small engine, low pressure, large losses |
| The same with a condenser | About 2.5%-4% | 3-5 kg | Recommended |
| Medium-pressure condensing engine (0.5-0.8 MPa) | 5%-8% | 1.5-2.5 kg | Needs a sound boiler |
| Compound condensing engine | 10%-15% | 0.8-1.2 kg | See Boilers and High-Pressure Steam |

```
Fuel for this chapter's 5 kW engine for a day (10 hours):
  At about 8 kg of coal per kWh: 5 kW × 10 h × 8 kg ≈ 400 kg of coal
  With dry wood (about 15 MJ/kg): about 800 kg, nearly a cartload
  → fuel supply is the first question for whether a steam engine can keep
    running;
    site it near a coal mine, a woodland or a wharf (see Coal and Coke)
```

### 9.2 How to save coal

```
✓ Add a condenser (the most effective)
✓ Lag the cylinder, valve chest and all steam pipes (asbestos substitutes, slag
  wool, straw-ash mud, felt wrapped in sheet iron)
✓ Steam-jacket the cylinder to reduce condensation on the cylinder walls
✓ Use valve settings with earlier cut-off (more lap) so the steam expands fully
  — but with too short a cut-off a small engine loses more to cylinder
  condensation; generally not below about 30%
✓ Preheat the boiler feed with hot water from the exhaust or condenser
✓ Stop every steam leak: one leak with visible white steam may lose several kg
  of steam an hour
✓ For coal savings at the boiler (grates, flues, descaling), see Boilers and
  High-Pressure Steam
✓ Match the engine to the load: a steam engine running long at very light load
  is very inefficient
```

---

## 10. Difficulty and risk

| Item | Difficulty | Risk | Prerequisites | Notes |
|------|------|------|------|------|
| Experiments on the principle (crushed can, Papin's piston) | ⭐ | ☠️ | Sheet iron, metal tube | Beware of scalds |
| Newcomen atmospheric engine | ⭐⭐⭐ | ☠️☠️ | Large castings, large timber, engine house | Low pressure; the main dangers are scalds and blows from the beam and pump rods |
| Watt pumping engine (separate condenser) | ⭐⭐⭐⭐ | ☠️☠️ | Boring mill | Finding leaks in the vacuum system takes time |
| Rotative double-acting low-pressure engine | ⭐⭐⭐⭐ | ☠️☠️☠️ | Boring mill, lathe, scraping, large forgings | Flywheel, drawing in, water hammer |
| Medium-pressure non-condensing engine | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | A sound medium-pressure boiler | The risk comes mainly from the boiler |
| High-pressure and compound engines | ⭐⭐⭐⭐⭐ | ☠️☠️☠️☠️☠️ | Steel-plate boiler, inspection to the rules | See Boilers and High-Pressure Steam |

```
The commonest causes of failure:
✗ Cylinder not bored round or straight → serious steam leaks, an engine with no
  strength
✗ Sand holes and shrinkage in the castings → weeping under hydraulic test, or
  cracking in service
✗ Badly forged crankshaft with laminations → breaks after a time in service
✗ Underestimating fuel: the engine is built but there is not enough coal or
  wood to run it every day
✗ Skipping the boiler inspection in the rush to run → the most dangerous of all
```

---

## 11. Checklists

### Before starting work

- [ ] The experiments on the principle have been done, and everyone involved understands atmospheric pressure and condensation
- [ ] Use and power needed decided, engine type chosen (Newcomen, Watt, rotative)
- [ ] Fuel supply reliable: daily coal or wood worked out, someone responsible for hauling
- [ ] Cooling water and boiler feed water reliable (condensing engines use a lot of water)
- [ ] Boiler designed and built according to [Boilers and High-Pressure Steam](../../../docs/11-工业革命重建/06-锅炉与高压蒸汽.md)

### During construction

- [ ] Cylinder casting free of large sand holes and shrinkage, rings clear when struck
- [ ] Bore measured at both ends and the middle in four directions, within limits
- [ ] Piston rings checked against the light once fitted; almost no light shows
- [ ] Slide valve and seat scraped, contact even
- [ ] Crankshaft, piston rod and connecting rod free of cracks and laminations
- [ ] Flywheel statically balanced, rim speed no more than about 25 m/s

### Before trial running

- [ ] Boiler passed its hydraulic test; safety valve, pressure gauge and water gauge fitted and checked
- [ ] Cylinder and valve chest hydraulically tested
- [ ] Cylinder axis, guides and crankshaft aligned
- [ ] Leads equal at both ends, cut-offs roughly equal
- [ ] All oil cups full, cylinder lubricator filled
- [ ] Flywheel, crank and belts fenced
- [ ] Governor fitted, its drive reliable
- [ ] Drain cocks open; people nearby know the engine is starting

### Every shift

- [ ] Before starting: oil, warm through, drain
- [ ] While running: regular rounds for bearing temperatures, packing, unusual noises
- [ ] After stopping: shut off steam, drain; in winter drain all water
- [ ] Record running hours, coal used and faults (see From Technology to Industry)

---

## Related chapters

- ⏮️ [Scaling Up Iron and Steel](04-scaling-up-iron-and-steel.md) - large iron castings for cylinders, flywheels and bedplates; wrought-iron crankshafts
- ⏭️ [Boilers and High-Pressure Steam](../../../docs/11-工业革命重建/06-锅炉与高压蒸汽.md) - **boiler design, safety fittings, hydraulic testing and operating rules; read before lighting up**
- 🔗 [Applications of Steam Power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md) - line shafts, belts, pumping, locomotives and ships
- 🔗 [Precision Machine Tools and Measurement](02-precision-machine-tools-and-measurement.md) - boring mills, lathes, planers and gauges
- 🔗 [Coal and Coke](03-coal-and-coke.md) - fuel for the steam engine, and the place that first needed steam engines for drainage
- 🔗 [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md) - power before steam; where there is water power, use it first
- 🔗 [From Technology to Industry](../../../docs/11-工业革命重建/12-从技术到工业.md) - standardisation, drawings, records and occupational safety
- 🔗 [Thermodynamics and Power Machinery](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md) - laws of thermodynamics, properties of steam, Stirling engines
- 🔗 [Advanced Casting](../05-metallurgy/07-advanced-casting.md) - sand moulds, cores and cast iron
- 🔗 [Fitting and Machining](../05-metallurgy/09-bench-work-and-machining.md) - scraping, turning, tapping
- 🔗 [Physics](../08-basic-science/02-physics.md) - atmospheric pressure, work and power, heat

---

**Remember: let the atmosphere do the work first, then steam; bore the cylinder round first, then talk about power; and however good the engine, no boiler is fired until it has been inspected.**
