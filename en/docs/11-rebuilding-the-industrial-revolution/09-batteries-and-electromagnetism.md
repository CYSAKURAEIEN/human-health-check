# Batteries and Electromagnetism

> **The electricity of the second industrial revolution did not begin with the generator but with a cup of salt water, two pieces of metal and a compass needle. First make a steady cell, then instruments that can be read, see how electricity makes magnetism and magnetism makes electricity, and then send a message several tens of km along one iron wire**

## ⚠️ Safety first

**This chapter is only for a civilisation-collapse scenario with no ready-made batteries or electrical equipment.** Car batteries, dry cells, multimeters, enamelled wire, magnets and electronic components from the ruins are far more useful than anything this chapter can make; use the ready-made ones first.

- ⚡ **Voltage**: the batteries and telegraph lines in this chapter are all kept below 36 V. **Treat anything above 36 V (too many cells in series, induction coils, banks of Leyden jars) as a real shock hazard**, and first read the electrical safety part of [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md). With wet hands or standing on damp ground, even lower voltages are not reliably safe
- 🔥 **Short circuits**: a lead-acid storage battery has very low internal resistance; an iron wire across its terminals carries several hundred A, the wire glows red instantly and spatters molten metal. Take off rings and watches, and insulate tool handles
- 💥 **Hydrogen explosions**: lead-acid batteries on charge and copper-zinc cells at work both give off hydrogen, which explodes on meeting a spark in a closed box. Keep batteries in a ventilated place, no naked flames while charging, and when connecting or disconnecting, break the circuit first (the break makes a spark)
- 🧪 **Sulphuric acid**: lead-acid batteries and some primary cells use dilute sulphuric acid. When diluting, **only ever pour the acid slowly into the water**, never the other way round; see [Chemistry – Diluting strong acid: acid into water](../08-basic-science/03-chemistry.md#64-diluting-concentrated-acid-acid-into-water). For splashes on the skin see [Wound care – Chemical burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#chemical-burns); in the eyes see [Foreign bodies – Chemicals in the eye (emergency!)](../01-first-aid-and-family-health/04-foreign-bodies-and-choking.md#chemicals-in-the-eye-emergency)
- ☠️ **Lead and copper salts are poisonous**: lead plates, lead paste, copper sulphate and zinc sulphate must never be swallowed or put in food vessels; wash your hands afterwards. Pregnant women and children do not take part in making lead plates. See [Chemistry – Heavy metals](../08-basic-science/03-chemistry.md#93-heavy-metals)
- ☠️ **Do not use mercury or nitric acid**: historical cells often had their zinc rubbed with mercury ("amalgamation") or used strong nitric acid as the positive liquid (Grove and Bunsen cells); the first is a highly toxic heavy metal, the second gives off poisonous red-brown nitrogen dioxide. None of the cells in this chapter needs them
- ⚡ **Static electricity and induction coils**: the discharge of one Leyden jar is only a fright, but several connected together can kill; an induction coil can produce over ten thousand V. **Never discharge one into a person, never use one as a "joke"**. Static sparks can also ignite firedamp in coal mines, dust and petrol vapour
- 🌩️ **Lightning**: overhead telegraph lines bring lightning into the building. Lightning arresters and earthing are essential; in thunderstorms disconnect the instruments and do not work the telegraph; see section 9 and [Weather disasters – Lightning](../02-disaster-response/02-weather-disasters.md#lightning)

When something goes wrong, call 120 at once if you can get through. For electric shock first aid see [Acute symptoms – Electric shock injuries](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries); for burns see [Wound care – Scalds and burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#scalds-and-burns).

For the basics of voltage, current and Ohm's law see [Physics – Electricity and magnetism](../08-basic-science/02-physics.md#7-electricity-and-magnetism); for electrode potentials and Faraday's laws see [Advanced chemistry – Electrochemistry](../09-advanced-science-and-engineering/05-advanced-chemistry.md#5-electrochemistry); for the whole picture of electrical principles see [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md). This chapter goes as far as doing it with your own hands.

---

## 1. Why electricity starts with the cell

### 1.1 The road history took

```
Years are approximate, for understanding the order

1600     Gilbert distinguishes electricity from magnetism, studies electricity by friction
1660s    Guericke's sulphur-ball friction machine
1745     the Leyden jar: electricity can be "stored" for the first time
1752     Franklin shows that lightning is electricity
1775     Volta's electrophorus
1780s    Galvani's frog-leg experiments
1800     the voltaic pile: a continuous current for the first time
1807     Davy electrolyses out potassium and sodium with a large battery
1820     Oersted finds that a current deflects a magnetic needle; Ampère's and Schweigger's galvanometers
1825     Sturgeon's electromagnet
1827     Ohm's law
c. 1830  Henry winds multi-layer coils of insulated wire; electromagnets lift over a t of iron
1831     Faraday's electromagnetic induction
1836     the Daniell cell: the first cell with a steady voltage that works for a long time
1837     Cooke and Wheatstone's needle telegraph; Morse's telegraph
1844     Morse telegraph lines begin commercial use
1859     Planté's lead-acid storage battery
1866     the Leclanché cell (forerunner of the dry cell)
1881     Faure's pasted lead-acid battery, capacity greatly increased
```

```
From the voltaic pile (1800) to the commercial telegraph (1844) took only just over 40 years,
and every material needed was already available long before 1800: copper, zinc, iron, sulphuric acid, silk thread, wax, glass.
What was missing was not material but knowledge. Rebuilders already have that knowledge.
```

### 1.2 Why cells come before generators

| | Cell | Generator |
|---|---|---|
| Power needed | None | Water wheel, steam engine |
| Precision needed | Very low: pottery jars and metal plates | Bearings, air gap, commutator; needs a lathe |
| Voltage | Steady, known precisely (Daniell cell about 1.10 V) | Varies with speed |
| What it can do | Electromagnetic experiments, calibrating instruments, the telegraph, electroplating small items, the first forming of storage batteries | Lighting, motors, electrolysis, large power |
| Drawbacks | Consumes zinc and chemicals, small power, expensive | Large up-front investment |

```
Conclusions:
1. Cells are the power source for experiments, calibrating instruments and sending telegrams; one small workshop can make them
2. Without cells and instruments you cannot check whether a generator has been made right
3. Once you have generators, the cell's role becomes the "storage battery": storing the generator's electricity
```

### 1.3 Recommended order of rebuilding

```
Step 1  electroscope, voltaic pile (a few days)        see electricity, understand voltage
Step 2  Daniell cell (a few weeks)                     a steady source and a voltage standard
Step 3  galvanometer, Oersted's experiment, electromagnet (a few weeks)   see current; electricity becomes force
Step 4  calibrating instruments: ammeter, voltmeter, resistance standard, bridge (1-3 months)
Step 5  Faraday's induction experiments (a few days)   preparing for the generator
Step 6  the craft of covering wire and winding coils (1-3 months to master)
Step 7  lead-acid storage battery (a few months; forming is slow)
Step 8  telegraph: first across one yard, then to the next community (half a year to 2 years, mostly line building)

Static electricity (section 2) is not a required step and can be skipped; but the electroscope is useful for checking insulation
```

### 1.4 Short cuts you can take

```
✓ Salvaged multimeters: one saves most of the work of section 7; use it to calibrate home-made instruments
✓ Salvaged car batteries: the plates are spent, but the lead and the case are still usable; the electrolyte is dilute sulphuric acid (careful)
✓ Salvaged dry cells: the zinc can, manganese dioxide and carbon rod can all be taken out and reused
✓ Salvaged enamelled wire: found in motors, transformers, loudspeakers and relays; the most precious,
  keep it for generators and instruments, do not use it for line wire
✓ Salvaged magnets: from loudspeakers, motors and hard disks; useful for galvanometers and generators
✓ Salvaged telephone and network cable: fine copper wire with plastic insulation; wind coils with it directly
```

### 1.5 Prerequisites and inputs

| Item | What is needed | Where from |
|------|---------|--------|
| Copper | Sheet, wire; the purer the better | [Copper smelting](../05-metallurgy/02-copper-smelting.md), preferably electrolytically refined |
| Zinc | Sheet, rod | Mainly salvaged; see [Other metals – Zinc](../05-metallurgy/10-other-metals.md#4-zinc) |
| Lead | Sheet | Mainly salvaged; see [Other metals – Lead](../05-metallurgy/10-other-metals.md#3-lead) |
| Soft iron | Electromagnet cores | Annealed wrought iron; see [Scaling up iron and steel](04-scaling-up-iron-and-steel.md) |
| Sulphuric acid | Dilute, for copper sulphate and storage batteries | [Basic chemical industry](08-basic-chemical-industry.md) |
| Pottery | Outer jars (glazed), porous biscuit pots (unglazed) | [Pottery, glass and papermaking](../07-everyday-living-skills/11-pottery-glass-and-papermaking.md) |
| Glass | Leyden jars, instrument covers | As above; mainly salvaged |
| Insulation | Cotton yarn, silk thread, beeswax, shellac, linseed oil, pitch | Section 8 |
| Wire drawing | Draw plate, windlass | [Sheet and wire – Wire](../05-metallurgy/11-sheet-and-wire.md#4-wire) |

```
People: a small workshop of 2-5 can complete steps 1-7; a telegraph line also needs a line gang of 10-20
Time: with salvaged materials, a few months; making everything yourself, 1-3 years (the bottleneck is drawing fine copper wire and covering it)
```

---

## 2. Static electricity: friction machines and Leyden jars

### 2.1 Principle

```
Rub two different materials together and electrons move from one to the other: one becomes positive, the other negative
  glass + silk: the glass becomes positive
  resin, amber, sulphur + fur: the resin becomes negative
Like charges repel; unlike charges attract

What static electricity is like: very high voltage (several thousand to several tens of thousands of V), but very little charge
  → the sparks are frightening, but it can do almost no work
  → static electricity was studied for over a hundred years without producing a single useful machine
  → real electrical power had to wait for continuous current (the cell)
```

Static electricity has only three uses in rebuilding: understanding charge; checking insulation with an electroscope; knowing that static sparks ignite flammable gases and dust.

### 2.2 The electroscope

```
Materials: a wide-mouthed glass jar, a cork or wax-sealed stopper, a copper wire,
      two very thin metal leaves (gold leaf is best; aluminium or tin foil will do, about 1 cm × 3 cm)

Method:
1. Pass the copper wire through the stopper; bend the top end into a ring or fit a small metal ball
2. Bend the bottom end into a small hook and hang the two leaves from it so that they hang side by side
3. Push the stopper in tight and coat its outside with wax (against damp, for insulation)

Use:
- Bring a charged object near the top of the wire and the two leaves spread apart (like charges repel)
- The wider they spread, the higher the voltage
- Checking insulation: charge the electroscope, then connect it to earth through the material under test;
  the leaves soon close → the material conducts; they do not close within a few minutes → good insulation
⚠️ In damp weather everything leaks; do experiments in dry weather
```

### 2.3 The electrophorus and the friction machine

```
Electrophorus (the simplest, Volta 1775):
1. Fill a shallow metal dish with rosin (or rosin with a little beeswax) and let it set into a flat resin cake
2. A metal plate a little smaller than the cake, with a glass or waxed wooden insulating handle in the middle
3. Rub the resin cake hard with fur to charge it negatively
4. Put the metal plate on the cake, touch the plate with a finger (letting the negative charge go), and take the finger away
5. Lift the plate by its insulating handle: it is now positively charged and gives a spark of several mm to an earthed object
6. Steps 4 and 5 can be repeated hundreds of times with almost no loss of charge from the cake

Friction machine:
- A glass cylinder or disc mounted in a wooden frame and turned by a handle
- A leather-padded rubber pressed against the glass (a little graphite powder on the leather helps;
  historically amalgam was used: do not use it)
- A row of metal points near the glass collects the charge onto a metal conductor on insulating supports
- In dry weather it gives sparks of several cm, equivalent to several tens of thousands of V
```

![Electrophorus and friction machine](../../images/electrophorus-friction-machine.svg)

*Figure: The four steps of the electrophorus (rub the cake, put on the plate, touch the plate, lift the plate) and the construction of a friction machine*

### 2.4 The Leyden jar

```
Construction: a glass jar coated inside and out with metal foil (to about 2/3 of its height),
      a dry wooden stopper with a copper rod through it, whose lower end touches the inner foil through a chain
Principle: two conductors separated by insulating glass → this is a capacitor
      the thinner the glass and the larger the foil, the more charge it stores

Energy estimate:
  a Leyden jar of about 1 L charged to about 20000 V stores about 0.1-0.5 J
  → one discharge numbs the arm and gives a fright
  → several tens in parallel as a "battery" store several tens of J, enough to kill

Discharge: with a bent copper rod on an insulating handle (a discharger), touch one end to the outer coating and the other to the central rod
```

```
⚠️ A Leyden jar stays charged after it is disconnected from the machine, for several hours
⚠️ Do not hold the jar in your hand and touch the central rod: the current then passes right through your body
⚠️ When not in use, short it with the discharger and connect the central rod to the outer coating with a wire
⚠️ No static experiments near coal pits, granaries, flour mills or oil stores
```

---

## 3. The principle of the primary cell

### 3.1 Why two metals give a voltage

Two metals of different reactivity are dipped in a conducting solution (electrolyte); the more reactive metal (zinc) loses electrons and dissolves, and the electrons flow through the external wire to the less reactive metal (copper): that is a current. The further apart the two metals are in the table of electrode potentials, the higher the voltage; see [Advanced chemistry – Galvanic cells and electrode potentials](../09-advanced-science-and-engineering/05-advanced-chemistry.md#52-galvanic-cells-and-electrode-potentials).

| Negative | Positive | Electrolyte | Open-circuit voltage (approx., V) | Notes |
|------|------|--------|-----------------|------|
| Zinc | Copper | Salt water, vinegar, dilute sulphuric acid | 0.8-1.0 | Voltaic pile; voltage falls quickly |
| Zinc | Copper (in copper sulphate) | Zinc sulphate / copper sulphate | 1.10 | Daniell cell; steady |
| Zinc | Manganese dioxide + carbon | Ammonium chloride | 1.5 | Leclanché cell, dry cell |
| Iron | Copper | Salt water | About 0.5 | Substitute when zinc is short; low voltage |
| Lead | Lead dioxide | Dilute sulphuric acid | 2.0-2.1 | Lead-acid storage battery; rechargeable |

### 3.2 Electromotive force, internal resistance and terminal voltage

```
A cell is like "an ideal source + a resistor hidden inside it (internal resistance r)"

Terminal voltage U = E - I × r
  E: electromotive force (the voltage measured when no current is drawn: open-circuit voltage)
  I: current
  r: internal resistance

Maximum current (short-circuit current) = E ÷ r

Internal resistance depends on: plate area (larger → lower), plate spacing (closer → lower),
           conductivity of the electrolyte (dilute sulphuric acid good, plain water poor)
```

**Example: why one cell cannot drive an electromagnet**

```
Electromagnet coil resistance R = 1 Ω; you want 1.5 A through it

Option 1: 1 Daniell cell, E = 1.10 V, r = 2 Ω
  I = E ÷ (R + r)= 1.10 ÷ 3 ≈ 0.37 A    → too small

Option 2: 4 Daniell cells in series, E = 4.4 V, r = 8 Ω
  I = 4.4 ÷ 9 ≈ 0.49 A                    → series does little good: the internal resistances add up too

Option 3: 4 Daniell cells in parallel, E = 1.10 V, r = 0.5 Ω
  I = 1.10 ÷ 1.5 ≈ 0.73 A                 → somewhat better

Option 4: 1 lead-acid cell, E = 2.0 V, r about 0.01 Ω
  I = 2.0 ÷ 1.01 ≈ 2.0 A                   → enough

Conclusions (the rule Henry worked out around 1830):
- Low external resistance (short, thick coils): connect cells in parallel, or use cells with low internal resistance
- High external resistance (long telegraph lines, coils of many turns of fine wire): connect cells in series
- The cell delivers the most power when external resistance = internal resistance; but to save zinc, make the external resistance larger than the internal
```

### 3.3 Capacity: how long a cell lasts

A cell's capacity is set by the amount of zinc (or lead, or copper sulphate) consumed, calculated by Faraday's law:

```
Zinc: each 1 Ah delivered dissolves 1.22 g of zinc in theory
    in practice, because of self-corrosion caused by impurities ("local action"), about 1.5-2 g/Ah
Copper: each 1 Ah from a Daniell cell deposits 1.19 g of copper and uses about 4.7 g of copper sulphate crystals (blue vitriol)
Lead-acid: each 1 Ah uses in theory about 3.9 g of lead, 4.5 g of lead dioxide and 3.7 g of sulphuric acid
      in practice the plates must hold 3-5 times this

Example: a Daniell cell with a 200 g zinc rod and 500 g of copper sulphate crystals
  the zinc can deliver: 200 ÷ 1.8 ≈ 110 Ah
  the copper sulphate can deliver: 500 ÷ 4.7 ≈ 106 Ah
  → about 100 Ah. A telegraph line averaging 0.03 A for 10 hours a day = 0.3 Ah/day,
    so it lasts about a year; meanwhile you only add copper sulphate crystals and pour off part of the concentrated zinc sulphate solution
```

### 3.4 Polarisation: why simple cells soon lose strength

```
Copper and zinc in salt water or dilute sulphuric acid give about 1 V when first connected, falling below 0.5 V within minutes
Cause: hydrogen bubbles form on the copper, separating it from the solution and producing a back voltage

Remedies (this is where the various later cells came from):
1. Brush the bubbles off (temporary)
2. Stand the positive in copper sulphate: copper rather than hydrogen is deposited on it → the Daniell cell
3. Wrap the positive in manganese dioxide: the manganese dioxide takes up the hydrogen → the Leclanché cell

Local action: impure zinc dissolves and bubbles in the electrolyte by itself, consuming zinc even when not delivering current
  Remedies: use the purest zinc you can; lift the zinc rods out when not in use;
        historically zinc plates were rubbed with mercury: not in this chapter (mercury is highly toxic)
```

---

## 4. Cells you can make

### 4.1 The voltaic pile

```
Materials: 20-30 each of zinc and copper discs (from coin-sized to palm-sized),
      absorbent cloth or card discs (a little smaller than the metal), salt water or vinegar,
      a frame of wood or glass rods (to keep the stack from falling over)

Steps:
1. Soak the cloth discs in strong salt water and squeeze them until they no longer drip
2. Stack from the bottom up: copper, wet cloth, zinc, copper, wet cloth, zinc...
   each "copper-wet cloth-zinc" is one cell, and all must face the same way
3. Connect a wire each to the bottom copper disc and the top zinc disc
4. The wet cloth must not squeeze out water that runs onto other layers (short circuit), and the sides must not touch each other

Performance (approx.):
- 0.8-1.0 V per cell, 20 cells about 16-20 V (no load)
- very high internal resistance: only a few tens of mA, falling within tens of minutes from polarisation and the cloth drying
- uses: demonstrations, deflecting a galvanometer, charging an electroscope, electrolysing a little salt water to see bubbles

⚠️ A pile of over 30 cells approaches 36 V and gives a clear tingle to wet hands; do not stack it higher
Take it apart after use and wash and dry the metal discs, or the zinc corrodes quickly
```

![Voltaic pile and cup battery](../../images/volta-pile-cups.svg)

*Figure: The voltaic pile repeats copper-wet cloth-zinc; the cup battery connects the copper of one cup to the zinc of the next*

The cup battery: a row of pottery or glass cups holding dilute salt water or dilute sulphuric acid, each with a zinc plate and a copper plate, with a wire from the copper of one cup to the zinc of the next. It is easier to maintain than the pile and cannot leak and short-circuit.

### 4.2 The Daniell cell (key)

This is the most important cell in this chapter: a steady voltage (about 1.10 V), several months of continuous work, both the main power source for the telegraph and the voltage standard (see [Rebuilding measurement standards – Electrical](../08-basic-science/09-rebuilding-measurement-standards.md#72-electricity)).

```
Principle:
  Negative: a zinc rod in zinc sulphate solution (or dilute salt water, or very dilute sulphuric acid); the zinc dissolves
  Positive: a copper plate in saturated copper sulphate solution; copper ions are deposited on the plate as copper
  The two solutions are separated by a porous biscuit-fired (unglazed) pot:
    ions pass slowly through its wall and conduct, yet the two solutions do not mix quickly
  Copper rather than hydrogen is deposited on the copper plate → no polarisation, steady voltage
```

```
Materials (one cell, about 1-2 L):
- Outer jar: a glazed pottery or glass jar, about 12-15 cm in diameter and about 20 cm high
- Copper: copper sheet about 0.5 mm thick rolled into a cylinder against the inside wall of the jar, with a copper wire led out
- Porous pot: an unglazed biscuit pot about 6-7 cm in diameter and about 18 cm high, walls about 3-5 mm thick
  (fired to about 900-1000°C, unglazed; fired too hard and dense it lets no liquid through and the internal resistance is high)
- Zinc rod: about 2-3 cm in diameter, about 15 cm long, with a copper wire cast into its top or attached by a screw
- About 200-500 g of copper sulphate crystals (blue vitriol)
- Zinc sulphate solution, or to start with, dilute salt water or about 1:20 dilute sulphuric acid

Assembly:
1. Put the copper cylinder in the outer jar and pour in saturated copper sulphate solution to about 3/4 of the height
2. Put some copper sulphate crystals between the cylinder and the jar wall or on the bottom, to dissolve and top up as it is used
   (or hang a small perforated basket of crystals on the rim of the cylinder)
3. Stand the porous pot in the middle and fill it with zinc sulphate solution (or dilute salt water)
   to about the same level as the copper sulphate outside
4. Put the zinc rod into the porous pot, not touching its wall or bottom
5. Two leads: the copper cylinder is positive (+), the zinc rod negative (-)
6. A newly assembled cell has a higher internal resistance; short it for a few minutes (or discharge it through a small resistance for a few hours) to "bring it to life"

Performance (approx.):
- open-circuit voltage 1.07-1.10 V
- internal resistance 1-5 Ω (the larger the jar and the thinner the porous pot wall, the lower)
- suits small continuous currents: 0.05-0.3 A
- capacity is set by the amount of zinc and copper sulphate; see 3.3
```

![Daniell cell, cross-section](../../images/daniell-cell.svg)

*Figure: Daniell cell cross-section: copper cylinder outside in copper sulphate solution; the porous biscuit pot holds the zinc rod and zinc sulphate solution*

```
Routine maintenance:
✓ Keep the outer solution deep blue; when it pales, add copper sulphate crystals
✓ The zinc sulphate in the porous pot grows stronger; when white crystals form, pour out half and add clean water
✓ Brush off black sludge growing on the zinc rod
✓ Scrape off copper growing on the porous pot wall (copper ions seeping through and depositing); too much will pierce the wall and short-circuit
✓ When the cell will be idle for a long time, take out the zinc rod and wash it
✗ Copper sulphate leaking to the zinc side deposits copper on the zinc and wastes zinc → replace a cracked porous pot
```

**A variant without a porous pot: the gravity cell**

```
The kind telegraph offices used most in the 19th century, because it needs no pottery pot and is easy to maintain:
- a copper plate on the bottom of a glass jar (the copper wire led out at the side in an insulating sleeve), covered with a layer of copper sulphate crystals
- zinc cast in a "crow's-foot" shape, hung just below the mouth of the jar
- filled with clean water or dilute zinc sulphate solution
- the heavy copper sulphate solution stays at the bottom and the light zinc sulphate solution floats on top: layered by density
Conditions: a small current must flow all the time (otherwise the two layers slowly mix);
      no shaking, no moving → suitable only for fixed use in a telegraph office
```

**Where copper sulphate comes from**

```
At the level of principle:
- Natural: blue "vitriol water" running out of copper mines evaporates to chalcanthite; used in ancient China
- From copper and dilute sulphuric acid: copper does not dissolve directly in dilute sulphuric acid; air must take part (repeated wetting and drying,
  or heating with air blown in), which is slow; first roasting copper scrap in air to copper oxide and then dissolving that in dilute sulphuric acid is much faster
- Leaching roasted copper sulphide ore (see Copper smelting)
☠️ Copper sulphate is poisonous: swallowing it causes violent vomiting and even death; never keep it in a container that could be taken for food,
   keep it away from children, and do not pour copper-bearing waste into water sources or fields
```

For the source and safety of sulphuric acid see [Basic chemical industry](08-basic-chemical-industry.md).

### 4.3 The Leclanché cell (forerunner of the dry cell)

```
Negative: zinc
Positive: a carbon rod wrapped in a pressed mixture of manganese dioxide and carbon powder (in a porous pot or cloth bag)
Electrolyte: ammonium chloride (sal ammoniac) solution
Voltage: about 1.5 V

Features:
- almost nothing is consumed when idle; it keeps for months or even years
- suits only intermittent small currents (door bells, an occasional press of a telegraph key);
  under continuous discharge the voltage falls, recovering after a rest
- make the electrolyte into a paste (with flour or starch) and seal it in a zinc can: that is a dry cell

Sources of materials:
- Manganese dioxide: pyrolusite (a black, very heavy mineral that blackens the hands);
  the black powder in salvaged old dry cells is this mixed with carbon powder
- Carbon rods: found in old dry cells; or press coke powder with pitch and bake it with air excluded
- Ammonium chloride: natural sal ammoniac; or from the reaction of coking by-product ammonia liquor with hydrochloric acid (see Coal and coke)
```

### 4.4 The lead-acid storage battery

A rechargeable battery, the main store of electricity once generators exist (for load levelling at a power station see [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md)). Planté in 1859 used simply two lead plates in dilute sulphuric acid; no special materials are needed, but "forming" takes a long time.

```
Principle:
  Discharge: negative lead + positive lead dioxide + sulphuric acid → lead sulphate on both plates + water
  Charge: the reverse; lead sulphate turns back into lead and lead dioxide and the acid strength rises again
  → the density of the electrolyte shows the state of charge directly

Voltage per cell (approx.):
  fully charged, at rest      2.10 V
  half discharged             about 1.95-2.0 V
  end of discharge            1.75-1.8 V (discharging further damages the plates)
  on charge                   rises gradually to about 2.4 V, when heavy gassing starts: charging is essentially complete

Electrolyte density (20°C, approx.):
  fully charged     1.26-1.28 g/cm³
  discharged        about 1.10-1.15 g/cm³
```

**Planté type (formed lead plates)**

```
Materials (one cell):
- two lead plates about 2-3 mm thick, 15 cm × 20 cm (the larger, the more capacity);
  score the surface, cut grooves or corrugate it to increase the surface area
- separators: thin waxed wooden strips, glass rods, perforated hard rubber or pottery pieces, keeping the plates about 5-10 mm apart
- container: a glazed pottery jar, glass jar, or wooden box lined with pitch
- dilute sulphuric acid: density about 1.20-1.25 g/cm³ (roughly 1 part strong sulphuric acid poured slowly into 4 parts water;
  when cool, adjust with a hydrometer)

Forming:
1. Put the two lead plates into the dilute sulphuric acid, separated by the separators, with lead strips or lead-covered copper wire led out from the tops
2. Connect a DC source and charge (at least 2.5 V per cell: at least 3 Daniell cells in series,
   a generator is better), at about 0.1-0.3 A per 100 cm² of plate
3. One plate (the positive) gradually turns dark brown (lead dioxide); the other stays grey
4. When it gasses heavily, disconnect and discharge through a resistance to 1.8 V
5. Charge again in the opposite direction (the two plates take turns as positive), and discharge again
6. Repeat several tens of times, with rests of a few days if you like. Each cycle increases the capacity a little
7. Charge the last time in a fixed direction to settle the polarity, and mark the positive with paint or a notch

Time: weeks to months; the longer the forming, the greater the capacity
Capacity (approx.): well-formed Planté plates give about 0.5-2 Ah per 100 cm² of plate area
```

**Pasted type (Faure type, much greater capacity)**

```
- Use lead grids (lead plates cast as a lattice) as the framework
- Mix lead oxide powder (from heating lead in air; yellow or red) with dilute sulphuric acid into a paste,
  press it into the grid openings and let it dry
- After assembly, charge to form it; usable in a few days to one or two weeks
- Several times the capacity of the Planté type for the same weight
☠️ Lead oxide powder is the most toxic form (the dust is inhaled): work only outdoors or with good ventilation, wear a wet mask,
   bathe and change clothes afterwards; pregnant women and children must never touch it
```

![One lead-acid cell and 6 cells in series](../../images/lead-acid-cell.svg)

*Figure: The construction of one lead-acid cell and its voltage; 6 cells in series give about 12 V*

**Example: a 12 V, 20 Ah battery for the telegraph and emergency lighting**

```
12 V → 6 cells in series
20 Ah per cell; estimating about 3 Ah per 100 cm² for pasted plates → total positive plate area about 700 cm² per cell
  → per cell, 3 positive and 4 negative plates, each about 12 cm × 10 cm, counting both faces
Lead: in theory about 20 × (3.9 + 4.5 × 0.87)≈ 150 g per cell; in practice ×5 ≈ 0.8 kg per cell
  adding grids and connecting straps, about 1.5-2 kg per cell, about 10-12 kg for 6 cells
Sulphuric acid: about 1-1.5 L of dilute acid per cell
Stored energy: 12 × 20 = 240 Wh (using only half, about 120 Wh)
  → enough for most of a year of a telegraph's use, or a few small lamps for a few hours
```

```
Use and maintenance:
✓ Charge at about 1/10 of the capacity (about 2 A for a 20 Ah battery), until about 2.4 V per cell with even gassing
✓ Recharge at half discharge: the life is much longer
✓ Do not leave it uncharged for long: the plates "sulphate" (grow a hard white crust) and lose capacity permanently
✓ Keep the electrolyte above the plates; top up only with distilled water or rainwater (never add acid)
✓ Check every cell with the hydrometer; a cell clearly lower than the rest has a fault
✗ Give an idle battery a charge once a month
```

**A home-made hydrometer**: seal a little lead shot or sand into the bottom of a thin glass tube so that it floats upright in liquid; mark it first in clean water (1.00) and in solutions of known density, then use it to test the electrolyte.

### 4.5 Comparing and choosing cells

| Cell | Voltage (approx., V) | Internal resistance | Suitable current | Difficulty to make | Uses |
|------|------------|------|-----------|---------|------|
| Voltaic pile | 0.8-1.0 per cell | Very high | Tens of mA, short time | ⭐ | Demonstrations |
| Cup battery | 0.8-1.0 per cup | High | Below 0.1 A, short time | ⭐ | Demonstrations, small electrolysis experiments |
| Daniell cell | 1.10 | 1-5 Ω | 0.05-0.3 A, continuous | ⭐⭐ | Telegraph, standard voltage, electroplating small items |
| Gravity cell | 1.10 | 2-5 Ω | 0.02-0.1 A, continuous | ⭐⭐ | Fixed telegraph offices |
| Leclanché cell | 1.5 | 0.5-2 Ω | Intermittent | ⭐⭐⭐ | Door bells, intermittently used telegraphs |
| Lead-acid battery | 2.0 | About 0.01 Ω | Several A to several tens of A | ⭐⭐⭐ | Electromagnets, storage, lighting |

### 4.6 Common cell problems

| Symptom | Possible causes | Remedy |
|------|---------|------|
| Works when first connected, soon dies | Polarisation (simple cell) | Use a Daniell cell; copper sulphate at the positive |
| Open-circuit voltage normal, drops a lot under load | Internal resistance too high | Larger plates, closer spacing, thinner porous pot, several cells in parallel |
| Zinc bubbles and thins even when idle | Impure zinc, local action | Use pure zinc; lift the zinc out when idle |
| A layer of red copper on the zinc of a Daniell cell | Cracked porous pot, copper sulphate seeping through | Replace the porous pot, scrub the zinc |
| Voltage reads negative | Connected the wrong way round | Check the polarity marks |
| One cell in a battery gets hot | Internal short in that cell (copper growth piercing the porous pot) | Open and inspect; scrape off the copper growth |
| Storage battery will not take charge, density will not rise | Sulphation | Long charge at low current; replace the plates if severe |
| One cell of a storage battery very low | Plates touching or sediment shorting them | Open it, clear the sediment, add separators |

---

## 5. Electricity makes magnetism: repeating Oersted

### 5.1 Oersted's experiment

```
Materials: a compass (or a magnetised sewing needle floating on water, see the link below),
      a 1-2 m length of copper wire, one lead-acid cell or several Daniell cells in parallel

Steps:
1. Lay the compass flat and wait until it settles, pointing north-south
2. Stretch the wire straight and hold it north-south about 1 cm directly above the compass
3. Connect the cell (only for a few seconds: at high current the wire heats up)
4. The needle swings round, nearly at right angles to the wire
5. Reverse the cell's connections: the needle swings the other way
6. Put the wire below the needle: the deflection reverses too
7. Disconnect: the needle returns to north-south

Conclusion: there is a magnetic field around a current; reverse the current and the field reverses
```

```
Right-hand rule (remembering one is enough):
  grip the wire in your right hand with the thumb along the current (from positive to negative);
  the curl of the fingers is the direction of the field (the way the north pole of a needle points)

Coil: grip the coil with the fingers of the right hand following the current; the thumb points to the north pole
```

For making a compass see [Physics – Magnets and the compass](../08-basic-science/02-physics.md#77-magnets-and-the-compass).

### 5.2 Coils and "ampere-turns"

```
The field of a single wire is weak; wound into a coil, the field of every turn adds up
The magnetic force of a coil is roughly proportional to its "ampere-turns":
  ampere-turns = current (A) × number of turns
  e.g. 0.03 A × 10000 turns = 300 ampere-turns, about the same force as 3 A × 100 turns

→ with small currents (long telegraph lines), wind many turns of fine wire; with large currents (storage batteries), few turns of thick wire
→ a soft-iron core inside the coil increases the force several hundred to over a thousand times
```

### 5.3 The electromagnet

```
Materials:
- Core: soft iron (wrought iron or low-carbon steel), about 2 cm in diameter, bent into a U with legs about 10 cm long
  → must be annealed: heat to cherry red (about 800°C) and bury in wood ash to cool slowly
  → do not use steel (hardened steel keeps its magnetism after the current is switched on, and still holds when switched off)
- Armature: a bar of the same soft iron, able to cover both end faces of the U
- Insulated copper wire: about 1 mm in diameter, about 50 m (for insulating it see section 8)
- Source: 1 lead-acid cell

Steps:
1. File the end faces of both legs flat; the closer the armature fits, the better (a gap greatly reduces the force)
2. Wrap the core in a layer of waxed paper or cloth (so it does not wear through the wire's insulation)
3. Wind about 250 turns on each leg, layer by layer, neat and tight, with waxed paper between layers
4. Mind the direction: going from one leg to the other, make one end a north pole and the other a south pole
   (imagine pulling the U straight into one bar: the winding direction should be the same along the whole bar)
5. Connect the two leads to the cell; the armature is pulled on; hang weights from a hook to test it

Performance (approx.): 500 turns, about 1 Ω, 2 A ≈ 1000 ampere-turns;
  with the armature tight it lifts several tens of kg; with a sheet of paper in between, the pull falls by more than half
```

![U-shaped electromagnet](../../images/u-electromagnet.svg)

*Figure: U-shaped electromagnet: the legs are wound so that one end is north and the other south; the armature fits tight against the end faces*

```
Testing:
- The armature should drop at once when the current is switched off → the core is soft iron, properly annealed
- It still holds after switching off → the core is too hard (too much carbon or not annealed): anneal again or use other material
- The pull is very weak → the legs are wound the wrong way (both ends the same pole): reverse the connections of one leg's coil
- The wire gets hot → the current exceeds what the wire allows; see the table in 8.2
```

The electromagnet is the basis of the telegraph sounder, the relay and the electric bell, and later of the generator's field (see [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md)).

---

## 6. Magnetism makes electricity: repeating Faraday

### 6.1 A magnet pushed into a coil

```
Materials: a hollow coil (several hundred to over a thousand turns of fine insulated copper wire on a paper or wooden tube),
      a magnet (salvaged, or a steel bar magnetised with the electromagnet), a galvanometer (see section 7)

Steps:
1. Connect the two ends of the coil to the galvanometer
2. Push the magnet quickly into the coil: the galvanometer swings one way
3. Hold the magnet still: the galvanometer returns to zero (no movement, no electricity)
4. Pull it out quickly: the galvanometer swings the other way
5. The faster you push, the larger the swing; a coil with more turns swings more; a stronger magnet swings more

Conclusion (electromagnetic induction):
  when the magnetic field through a coil changes, a voltage appears in the coil;
  the faster the change, the more turns and the stronger the field, the higher the voltage
  → this is the principle of every generator: keep the magnetic field changing
```

### 6.2 Faraday's ring

```
Materials: a soft-iron ring (outside diameter about 15 cm, section about 2 cm in diameter; wrought iron forged and welded into a ring, then annealed),
      two coils of insulated copper wire, a cell, a galvanometer

Steps:
1. Wind coil A (about 50-100 turns) on one side of the ring and connect it to the cell and a switch
2. Wind coil B (about 200-500 turns) on the other side and connect it to the galvanometer; it has no electrical connection with coil A
3. At the instant the switch is closed: the galvanometer kicks hard, then returns to zero at once
4. Keep it closed: the galvanometer does not move
5. At the instant it is opened: the galvanometer kicks the other way

Conclusion: only while the current is changing (switching on or off) is there electricity in the other coil
  → a continuously changing current (alternating current) induces continuously → this is the principle of the transformer
  → the ratio of the turns of the two coils sets the ratio of the voltages
```

![Faraday's ring](../../images/faraday-ring.svg)

*Figure: Faraday's ring: coil B has electricity only at the instant the current in coil A is switched on or off*

### 6.3 Faraday's disc

```
A copper disc turns between the poles of a horseshoe magnet,
one brush presses on the disc's central axle and another on its rim
→ while it turns there is a steady voltage between the two brushes: this was the first generator
The voltage is very low (only a few hundredths of a V) though the current can be fairly large; not practical in itself,
but it proved that "continuous turning gives continuous electricity"
```

For really practical generators (commutator, self-excitation, armature windings) see [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md).

### 6.4 The induction coil (principle only)

```
Building on Faraday's ring:
- Primary: few turns of thick wire, connected to a cell, with an automatic interrupter in the circuit
  (an electromagnet pulls a spring strip; as soon as the strip moves it breaks the circuit, then springs back and remakes it, like an electric bell)
- Secondary: tens of thousands of turns of very fine wire
→ each break of the primary current induces several thousand to several tens of thousands of V in the secondary, giving sparks of several cm

Historically used for: studying discharges in vacuum, early X-rays and radio
Used in rebuilding for: testing insulation (under high voltage, any leak is obvious)

⚡ The secondary voltage is far above 36 V and can cause a severe shock.
   Only people who know electrical safety operate it, using one hand with the other behind the back,
   with the high-voltage terminals on glass or dry wood supports and nothing flammable nearby
```

### 6.5 Making permanent magnets with an electromagnet

```
1. Choose a high-carbon steel bar (a salvaged file, spring steel) and harden it first (only hardened steel keeps its magnetism)
2. Put it in a coil carrying a large current (or stroke it repeatedly in the same direction across the poles of a strong electromagnet)
3. Switch on for a few seconds and off: the steel bar is now a magnet
4. Store two magnets head to tail, or with a piece of soft iron (a "keeper") across each pair of ends: they keep their magnetism longer
✗ Hammering, or heating to a few hundred degrees Celsius, destroys the magnetism
```

For the kinds of magnet and the fields used in generators see [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md).

---

## 7. Making measuring instruments

Without instruments, electricity is "something you cannot see": you cannot tell a good cell from a bad one, whether a coil is right, or where a line leaks. **Instruments must be made before any electrical machine.** With a salvaged multimeter, calibrate home-made instruments against it; without one, build standards of current, voltage and resistance as in this section from three things: electrolytic copper, the Daniell cell and copper wire; for the principles of these three see [Rebuilding measurement standards – Electrical](../08-basic-science/09-rebuilding-measurement-standards.md#72-electricity).

### 7.1 The simplest galvanometer

```
Method: wind 20-50 turns of insulated copper wire round a compass (with the plane of the coil north-south)
Use: put the coil in the circuit; with current, the needle swings; the direction of swing tells you the direction of the current
Sensitivity: a few mA give a visible swing; the more turns, the more sensitive
Uses: checking whether a line is continuous, the polarity of cells, whether there is leakage
```

### 7.2 The tangent galvanometer: an ammeter you can read

```
Construction:
- a vertical ring about 20 cm in diameter (wooden or brass frame), wound with a few to a few tens of turns of copper wire
- a short magnetic needle (1-2 cm; the shorter, the more accurate) at the exact centre of the ring, over a dial (0-90°)
- before use, turn the whole instrument so that the plane of the coil lies north-south like the needle

Principle: the coil's field combines with the earth's field, and the deflection angle θ satisfies
      current I = K × tan θ
      K is this instrument's constant, depending on the coil radius, the number of turns and the local earth's field

Rough figures (most of China, approx.):
  radius 10 cm, 10 turns: about 0.5 A at 45°
  radius 10 cm, 100 turns: about 50 mA at 45°
  → ten times the turns, and the same deflection corresponds to 1/10 of the current

Most accurate range of reading: deflections of about 20-70°; most accurate near 45°
```

![Tangent galvanometer](../../images/tangent-galvanometer.svg)

*Figure: Tangent galvanometer: coil plane north-south, current I = K × tan θ*

```
Calibrating K (with electrolytic copper; once is enough):
1. Connect in series the tangent galvanometer, an adjustable resistance (a length of iron wire with a sliding contact),
   a copper sulphate electrolysis cell (two copper plates) and the battery
2. Following the steps in Rebuilding measurement standards – Electrical,
   pass current for 1-2 hours, keeping the deflection constant (adjusting the resistance as you go)
3. Work out the current I from the mass of copper deposited (1 A for 1 hour deposits about 1.186 g of copper)
4. K = I ÷ tan θ. Write it on the instrument with the place (recalibrate if it is moved far away)

⚠️ No iron, other wires or magnets nearby, or every reading is wrong
```

### 7.3 Pointer ammeters (more convenient in use)

The tangent galvanometer must be aligned north-south and cannot be moved. For everyday use there is the "moving-iron" ammeter, its scale calibrated with the tangent galvanometer or electrolytic copper.

```
Moving-iron type (the simplest construction; works on DC and AC):
1. A flat coil with a slot in the middle
2. A soft-iron vane on a spindle carrying the pointer, with a fine hairspring (or a small counterweight)
   holding the pointer at zero normally
3. Current through the coil pulls the vane into it, turning the pointer
4. The scale is not even (crowded at small currents) and must be calibrated point by point

Calibration:
1. Connect it in series with a calibrated tangent galvanometer (or multimeter), a cell and an adjustable resistance
2. Adjust the resistance to give 0.1, 0.2, 0.3 A..., marking a line and number on the dial each time
3. Afterwards check again from high to low; if the two positions differ much, the spindle has too much friction
```

**Extending the range: the shunt**

```
Galvanometer full-scale current Ig, coil resistance Rg; to measure a larger current I:
connect a small resistance (a shunt) across the galvanometer
  shunt resistance Rs = Rg × Ig ÷ (I - Ig)

Example: galvanometer full scale 10 mA, coil resistance 5 Ω; make it into an ammeter reading 1 A full scale
  Rs = 5 × 0.01 ÷ (1 - 0.01)≈ 0.0505 Ω
  with copper wire of 1 mm² section (about 0.0172 Ω per m) → about 2.9 m
  wind it into a small coil without an iron core and solder both ends firmly (joint resistance makes the reading wrong)
⚠️ Copper's resistance changes with temperature (about 4% higher per 10°C rise); do not put the shunt anywhere hot
```

### 7.4 The voltmeter

```
Voltmeter = galvanometer + a large resistance in series (multiplier)
  multiplier Rm = full-scale voltage ÷ Ig - Rg

Example: galvanometer full scale 10 mA, coil resistance 5 Ω; make a voltmeter reading 15 V full scale (for the telegraph battery)
  Rm = 15 ÷ 0.01 - 5 = 1495 Ω
  with iron wire 0.2 mm in diameter (resistivity about 1.0 × 10⁻⁷ Ω·m, section about 0.0314 mm²)
    → about 3.2 Ω per m → about 470 m
  the wire is thin: 470 m weighs only about 0.1 kg; fold it double and wind it on a wooden spindle (so it makes no magnetic field),
  with waxed paper between layers, in a wooden box

A material that saves wire: heating wire from salvaged electric stoves and hair dryers (nickel-chromium alloy, resistivity about 1.1 × 10⁻⁶ Ω·m,
  ten times that of iron, so the same thickness needs only about 1/10 the length, and its resistance hardly changes with temperature)

⚠️ Iron wire's resistance changes a lot with temperature (about 5% higher per 10°C rise);
   calibrate at a known temperature and note it
✗ A voltmeter has low internal resistance and "pulls down" the cell when connected, reading lower than the true voltage;
  to measure a cell's EMF accurately, use the potentiometer of 7.5
```

### 7.5 The potentiometer: measuring voltage without drawing current

This was the most accurate way to measure voltage in 19th-century laboratories, and it **needs neither large resistances nor an accurate galvanometer**: only a uniform resistance wire and a galvanometer that can show zero.

```
Construction:
- a 1 m length of bare resistance wire of uniform thickness (nickel-chromium is best; thin iron wire will do),
  stretched straight on a board with a metre rule nailed beside it
- a working battery (1-2 lead-acid cells, higher in voltage than anything to be measured) connected across the ends of the wire
- a sliding contact that can touch the wire anywhere

Measuring:
1. Connect the positive of the standard cell (a newly assembled Daniell cell that has been left to settle, about 1.10 V) to the start of the wire
   (the same end as the working battery's positive), and its negative through the galvanometer to the sliding contact
2. Move the sliding contact along the wire to find the point where the galvanometer does not deflect, and read the length Ls
3. Put the cell to be measured in its place, find the balance point in the same way, and read the length Lx
4. The unknown voltage Ux = 1.10 × Lx ÷ Ls

Example: Ls = 55.0 cm, Lx = 95.5 cm → Ux = 1.10 × 95.5 ÷ 55.0 ≈ 1.91 V

Accuracy: at balance no current flows through the cell under test, so what you measure is exactly its EMF;
      with care about 0.5-1%, limited mainly by the error of the standard cell itself
To measure voltages above the working battery's: first divide them with two resistances in a known ratio and measure one part
```

![Potentiometer](../../images/slide-wire-potentiometer.svg)

*Figure: Potentiometer: find the point where the galvanometer does not deflect, Ux = 1.10 × Lx ÷ Ls*

### 7.6 Resistance standards and the bridge

```
Resistance standard (1 Ω):
  at 20°C, pure copper wire of 1 mm² section, about 58 m long, has a resistance of about 1 Ω
  Method: measure the wire diameter accurately (average of several places) to work out the section, cut the corresponding length,
        fold it double and wind it on a wooden spindle, solder thick copper terminals to both ends, and seal it in wax
  Note the calibration temperature; in use, correct by about 4% for every 10°C difference
  Better: if you have nickel-chromium or constantan wire (resistance almost independent of temperature), use that,
        adjusting its length on the bridge against the copper standard

Then make 10 Ω, 100 Ω, 1000 Ω: copy them step by step by comparison on the bridge (see below)
```

```
Slide-wire bridge (a simplified Wheatstone bridge):
Construction: the same 1 m uniform resistance wire as the potentiometer, its two ends connected to a standard resistance Rs and the unknown Rx,
     with the other ends of Rs and Rx joined together and the battery across the ends of the wire;
     the galvanometer goes from the junction of Rs and Rx to the sliding contact

Measuring: move the sliding contact until the galvanometer does not deflect, and read the length a (cm) to the Rx end
      Rx = Rs × a ÷ (100 - a)
      (most accurate with a between 30 and 70 cm; otherwise change Rs)

Example: Rs = 10 Ω, balance at a = 60.0 cm → Rx = 10 × 60 ÷ 40 = 15 Ω

Uses: copying resistance standards; checking coil resistance (lower than it should be if turns are shorted);
      checking whether drawn copper wire is pure (see 8.2)
```

![Slide-wire bridge](../../images/slide-wire-bridge.svg)

*Figure: Slide-wire bridge: at balance Rx = Rs × a ÷ (100 - a)*

### 7.7 The calibration chain and records

```
Current: electrolytic copper → tangent galvanometer → each ammeter
Voltage: Daniell cell (1.10 V) → potentiometer → each voltmeter
Resistance: copper wire (58 m/mm² ≈ 1 Ω) → slide-wire bridge → each resistance
Cross-check the three: measure a known resistance with an ammeter and voltmeter; U ÷ I should equal R;
             a large difference means one of the instruments is wrong

Make a card for each instrument: number, calibration date, who calibrated it, standard used, corrections, calibration temperature
Recalibrate once a year; recalibrate at once any instrument that has been dropped or got damp
```

For organising measurement more systematically see [Rebuilding measurement standards – Making and keeping standards](../08-basic-science/09-rebuilding-measurement-standards.md#8-making-and-keeping-standards).

---

## 8. Wire and insulation

### 8.1 How much copper is needed

```
Copper wire used in this chapter (approx.):
- one electromagnet: about 50 m of 1 mm wire, about 0.35 kg
- one telegraph relay: about 600 m of 0.3 mm wire, about 0.4 kg
- one tangent galvanometer, one ammeter: several tens of m each, very little
- one generator of a few kW: several tens of kg (see Generators and motors)
- telegraph trunk lines: usually not copper but galvanised iron wire (see 9.6)

Conclusion: at this chapter's stage the amount of copper is small; the difficulty is not quantity but drawing it fine and even, and then covering it well
```

### 8.2 Drawing copper wire: what electrical wire demands

For the draw plate and the basic steps of wire drawing see [Sheet and wire – Wire](../05-metallurgy/11-sheet-and-wire.md#4-wire); for annealing see [Sheet and wire – Annealing: the key to cold working](../05-metallurgy/11-sheet-and-wire.md#1-annealing-the-key-to-cold-working); for the principle of electrolytic refining see [Advanced chemistry – Electrolysis and Faraday's laws](../09-advanced-science-and-engineering/05-advanced-chemistry.md#53-electrolysis-and-faradays-law); for gauges to measure wire diameter see [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md). When making wire also note:

```
1. Purity decides resistance
   a few parts per thousand of arsenic, iron or phosphorus in copper raise its resistance markedly (by up to several tens of %)
   → copper for wire is best electrolytically refined first: crude copper as the anode, thin pure copper sheet as the cathode,
     a small current through copper sulphate solution; what grows on the cathode is pure copper
     (for the principle see Advanced chemistry – Electrolysis and Faraday's laws;
      for electrolytic refining on a large scale see Power systems and applications)
   → refining with cells takes about 850 Ah per kg of copper, which uses a lot of zinc;
     refine the small amount of copper for instruments first, and leave large-scale refining until you have generators

2. Anneal as the last step
   cold-drawn copper wire is hard and its resistance slightly higher; wire for coils must be soft,
   so anneal it after drawing to final size (heat to dull red and quench in water; unlike steel, copper stays soft when quenched)

3. Keep it even
   thin places in a wire have higher resistance and tend to overheat and break; after each coil is drawn,
   measure the diameter at several places with calipers or a micrometer (see Precision machine tools and measurement)

4. Testing purity: measure on the bridge the resistance of a length of wire of known length and diameter
   and compare it with "1 mm² × 58 m ≈ 1 Ω"; more than 10% higher means it is not pure enough
```

**Copper wire quick reference (20°C, pure copper)**

| Diameter (mm) | Section (mm²) | Resistance (Ω/m) | Continuous current in a coil (approx., A) | Weight of 100 m (approx.) | Uses |
|---|---|---|---|---|---|
| 0.1 | 0.0079 | 2.19 | 0.02 | 7 g | Sensitive galvanometers, induction-coil secondaries |
| 0.2 | 0.031 | 0.548 | 0.08 | 28 g | Telegraph relays, galvanometers |
| 0.3 | 0.071 | 0.243 | 0.18 | 63 g | Relays, electric bells |
| 0.5 | 0.196 | 0.088 | 0.5 | 176 g | Sounders, small electromagnets |
| 0.8 | 0.50 | 0.034 | 1.2 | 450 g | Electromagnets, small motors |
| 1.0 | 0.79 | 0.022 | 2 | 0.7 kg | Electromagnets, generator fields |
| 1.5 | 1.77 | 0.0097 | 4.5 | 1.6 kg | Generator armatures |
| 2.0 | 3.14 | 0.0055 | 8 | 2.8 kg | Generator armatures, shunts |

```
"Continuous current in a coil" is estimated at about 2.5 A/mm²: layer pressed on layer in a coil dissipates heat poorly,
  and home-made cotton and wax insulation fears heat, so it is much less than for overhead wire (see the current-carrying table in Power systems and applications)
For short periods (a few minutes) it can be doubled; if the coil is too hot to touch, it is overloaded
```

### 8.3 Insulating materials

| Material | Source | How used | Heat resistance (approx.) | Advantages | Drawbacks |
|------|------|------|---------|------|------|
| Cotton yarn | Spinning | Wound round the copper wire, then varnished or waxed | About 90-100°C | Easy to get | Absorbs damp; does not insulate on its own |
| Silk thread | Silkworms | As above, thinner | About 100°C | Thin; compact coils | Scarce and dear; keep for instruments |
| Beeswax, paraffin wax | Beekeeping; petroleum or shale | Impregnating cotton-covered coils | Softens at about 60°C | Good against damp | Fears heat |
| Shellac varnish | Secretion of the lac insect (produced in Yunnan and elsewhere in China), dissolved in alcohol | Brushing, impregnating | About 100°C | Dries quickly, sticks well | Limited areas of production |
| Linseed-oil varnish | Oil pressed from flax seed, boiled thick | Impregnated, then baked to a hard film | About 105°C | Raw material easy to get; tough film | Must be baked; dries slowly |
| Pitch, coal-tar pitch | Coking by-product (see [Coal and coke](03-coal-and-coke.md)), natural asphalt | Covering underground wire, impregnating hessian tape | Softens at about 50-70°C | Excellent waterproofing | Fears heat; dirty |
| Natural rubber, gutta-percha | Latex of tropical trees | Covering wire, submarine cables | About 60-70°C | Best insulation and waterproofing | Limited areas of production; ages |
| Paper, mica sheet | Papermaking; mica mines | Between coil layers, between core and wire | Paper about 100°C; mica very high | Cheap; mica withstands high heat | Paper must be varnished |
| Porcelain, glass | Kilns | Insulators for overhead lines | Very high | Most reliable | Brittle |
| Dry hardwood | Woodwork | Instrument bases, coil formers; used after boiling in wax | — | Easy to work | Leaks when damp |

### 8.4 Covering wire

```
Single cotton covering (by hand, suits fine wire):
1. Make a simple covering frame: the copper wire runs off a reel and through a hollow spindle;
   a small bobbin of yarn is mounted on the hollow spindle, and when the spindle is turned the bobbin circles round the copper wire,
   winding the cotton tightly round it in a spiral
2. The wire advances slowly while the cotton is wound on; turn must lie against turn, with no gaps
3. For important wire use "double cotton covering": after the first layer, wind a second in the opposite direction
4. Take up the covered wire on another reel

Impregnating:
5. After winding the coil (not before), dry the whole coil in an oven at about 100°C for a few hours
6. While hot, dip it in molten wax, or thin linseed-oil varnish or shellac varnish, until no more bubbles rise
7. Take it out and let it drain. With varnish, bake again at about 100°C until the film is hard (a few hours to a day)

Enamelled wire (instruments, fine wire; more compact):
- pass fine copper wire repeatedly through a small trough of thin varnish, drying it in a baking tube after each pass;
  5-10 coats, giving a film about 0.01-0.03 mm thick
- needs care: pinholes in the film cause shorts between turns; make silk- and cotton-covered wire first, and enamel only once practised
```

![Hand-cranked wire-covering frame](../../images/hand-wire-covering-frame.svg)

*Figure: Hand-cranked wire-covering frame: the yarn bobbin circles the advancing copper wire, winding cotton on in a spiral*

```
Testing insulation:
1. Water test: dip a length of covered wire (bare copper at both ends) in salt water, keeping one copper end out of the water;
   connect a battery (about 10-20 V) and a galvanometer between the copper and the salt water: the galvanometer should not deflect
2. After winding a coil: measure its resistance and compare it with the value calculated from the length;
   clearly lower → shorted turns
3. Between coil and core: check with a cell and galvanometer; there should be no continuity
4. If you have an induction coil, test with high voltage (by someone who knows the work): leaks show as sparks
```

### 8.5 Winding coils

```
Tools: a hand-cranked winding frame (or wind slowly on a lathe) with a counter
      (a wooden gear moved one tooth per turn; or simply make a mark on paper every 100 turns)

Steps:
1. Make the former: wood, or card soaked in varnish, or simply two layers of waxed paper on the iron core
2. Leave about 20 cm of lead, tie it to the former with cotton thread and slip a short cotton sleeve over it for strength
3. Lay a full layer neatly turn against turn, no crossings, no gaps
4. Put a layer of waxed paper or varnished thin paper between layers
5. Joints part-way: scrape both ends clean, twist tight and solder, wrap with silk thread and varnish; do not place a joint at the edge of the coil
6. When finished, tie the tail firmly and record the number of turns and the wire diameter
7. Measure the resistance and check it against the calculated value
8. Dry, then varnish or wax

✗ Do not wind at random ("scramble-wound" coils have uneven voltage between turns and break down easily)
✗ Do not pull the wire too tight: fine wire gets drawn thinner or even breaks
```

---

## 9. The telegraph

The telegraph is electricity's **first really useful application** in a rebuilding society: with a few cells and one iron wire, communities several tens of km apart can exchange messages within minutes: warning of floods, allocating grain, calling for medical help, reporting fires. It demands far less than electric light or motors, so it should come first.

### 9.1 The parts of a telegraph system

```
Station A               Line                    Station B
key ──► battery ──► one overhead iron wire (several tens of km) ──► relay ──► earth
                                                │
                                         local battery + sounder (clicks)
   ▲                                                           │
   └──────────── the earth as return (an earth plate buried at each station) ────────┘

- Key: a push switch; pressed, it closes the circuit; released, it opens it
- Line: only one wire is needed; the earth replaces the other half of the circuit, saving half the wire
- Relay: on long lines the current arriving is weak, enough only to pull a sensitive light armature,
  which in turn switches on the local battery so that the sounder sounds clearly
- Sounder: an electromagnet pulls down an iron lever with a "click"; on release it goes "clack";
  the operator distinguishes long and short by the interval between the two sounds
```

![Single-wire telegraph system](../../images/single-wire-telegraph.svg)

*Figure: Single-wire telegraph: one overhead wire plus earth return; station B uses a relay to switch on the local sounder*

### 9.2 Which kind first

| Type | Principle | Advantages | Drawbacks | Recommendation |
|------|------|------|------|------|
| Needle telegraph | The coil swings a needle left or right | No relay needed; sensitive | Can only be watched, not heard; must be stared at | The first set, trials within a yard |
| Sounder telegraph (Morse) | An electromagnet taps out clicks | Received by ear, hands free to write; simplest and most reliable | Operators must be trained | **Use this for real lines** |
| Recording (paper tape) | An electromagnet drives a stylus that embosses dots and dashes on paper tape | An original record that can be checked afterwards | Needs clockwork to pull the tape | Add when you have a clockmaker |

### 9.3 The key and the sounder

```
Key:
- a brass lever (or hardwood with copper strip) about 15 cm long, pivoted in the middle
- a knob at the front, with a pair of copper (preferably silver) contacts underneath
- a spring at the back lifting the lever, and an adjusting screw limiting the travel to about 1-2 mm
- a short-circuit switch at the side: closed when not sending, so the other station's current can pass
  (otherwise the whole line is open and the other station cannot send)

Sounder:
- a small U-shaped electromagnet (core about 1 cm in diameter), each leg wound with about 200-400 turns of 0.5 mm insulated copper wire
- an iron lever (armature) above, pivoted at one end, with a stop screw above and below at the other
- a spring pulling the lever up
- with current the lever is pulled down onto the lower stop, "click"; without, it springs back onto the upper stop, "clack"
- mounted on a small wooden box (resonance) for a louder sound
- powered by the local battery (2 Daniell cells or 1 lead-acid cell), about 0.2-0.3 A
```

```
Relay (needed only on long lines):
- built like the sounder, but the coils are wound with many turns of fine wire (0.2-0.3 mm),
  the armature very light, the spring very soft, the travel only a few tenths of a mm
- the armature carries a pair of contacts that close the local circuit (local battery + sounder)
- adjustment: spring too tight and weak currents cannot pull it in; too loose and it does not spring back when the current stops.
  Adjust repeatedly with the actual line current until it pulls in and releases crisply
```

### 9.4 Line calculations

**Example: two communities 20 km apart**

```
Line: galvanised iron wire 4 mm in diameter, section about 12.6 mm²
  resistivity of iron about 1.0 × 10⁻⁷ Ω·m (about 6 times that of copper; more for impure wrought iron)
  resistance per km ≈ 1.0 × 10⁻⁷ × 1000 ÷ (12.6 × 10⁻⁶)≈ 8 Ω
  20 km ≈ 160 Ω
  weight of wire: 12.6 × 10⁻⁶ m² × 20000 m × 7870 kg/m³ ≈ 2 t

Resistance of the whole circuit (approx.):
  line 160 Ω + the other station's relay 150 Ω + earths at both ends together about 20 Ω
  + battery internal resistance (12 Daniell cells × 2 Ω = 24 Ω) ≈ 354 Ω

Battery: 12 Daniell cells in series, E ≈ 13.2 V
  current ≈ 13.2 ÷ 354 ≈ 0.037 A = 37 mA

Relay: 150 Ω, about 620 m of 0.3 mm copper wire (about 0.4 kg), about 10000 turns
  37 mA × 10000 turns ≈ 370 ampere-turns → a sensitive enough relay pulls in reliably

In rain, wet insulator surfaces leak, and the current arriving may be halved:
  → leave a margin in the battery, keep 3-5 spare cells; insulators must be glazed and shaped like umbrellas
→ total voltage about 15 V, below 36 V; the longer the line, the more cells; above 36 V treat it as a high-voltage line
```

```
Where the iron wire comes from:
- salvaged iron wire, steel wire and galvanised wire is the most realistic
- drawing it yourself: drawing wrought iron to 4 mm is not hard, but 20 km is about 2 t and needs a water-powered drawing mill
  (see Scaling up iron and steel)
- against rust: galvanising (dipping in molten zinc) is best; without zinc, coat with tar or linseed oil and recoat every few years
```

### 9.5 Line building and earthing

```
Poles: straight wooden poles about 5-6 m long, about 15-20 per km (span about 50-70 m),
      set about 1 m deep, the buried part charred or tarred against rot
Insulators: glazed porcelain or glass, on wooden pins at the top of the pole;
        bell-shaped with the lower edge turned down, so the inside stays dry in rain
Wire: tied to the neck of the insulator with binding wire; never nail it directly to poles or trees (the whole line leaks in rain)
Run the line along roads where you can, for easy patrolling; where it crosses a road, no lower than about 5 m above the ground

Earthing:
- at each station bury a copper or galvanised iron plate (about 0.5-1 m²) about 1.5-2 m deep in ground that is always damp,
  or sink it to the bottom of a well; pack charcoal and salt round it (to improve conduction)
- or connect to buried metal water pipes
- earth wires of thick copper or iron wire, with soldered joints
- a poor earth greatly increases the circuit resistance, especially in drought; pour water into the earth pit
```

For general line-building practice and safety see [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md). **Telegraph lines and power lines must be built separately**, never on the same poles: voltage from a power line getting into a telegraph line can electrocute the operator.

### 9.6 Lightning protection

```
In thunderstorms an overhead line picks up very high voltages that run along it into the telegraph office,
burning out instruments, starting fires and injuring operators. Before the line enters the building every station must have:

1. A lightning arrester: two serrated copper plates with their teeth facing each other about 0.5-1 mm apart,
   one connected to the line and the other to earth; high voltage sparks across here to earth instead of into the instruments
2. A fuse: a length of very fine copper wire (about 0.1 mm) in series with the line before the instruments,
   which melts first under a large current
3. A knife switch: when a storm comes, connect the line straight to earth and disconnect all instruments

Rules:
✓ When there is thunder, stop sending and receiving, throw the switch to earth, and move away from the instruments
✓ Check the earth plates and lightning arresters once a year before the rainy season
✗ Do not climb poles or repair lines in a thunderstorm
```

For protection from lightning see [Weather disasters – Lightning](../02-disaster-response/02-weather-disasters.md#lightning).

### 9.7 Codes and operating

For the Morse code table see [Electrical engineering and electronics – Morse code](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md#82-morse-code). Chinese characters are sent in the four-digit "Chinese telegraph code"; both ends must use the same code book.

```
Training:
- practise first in one room with one cell, one key and one sounder
- learn to receive first, then to send; practise 1-2 hours a day
- in about 1-3 months you can reach 10-15 words a minute (English letter words) or several tens of digits a minute
- at least two operators per station, working shifts

Operating rules:
1. Calling: send the other station's call sign several times and wait for its reply
2. Every telegram has a number, time sent, sender and addressee
3. After receiving, the operator repeats the key points (or sends back a check figure such as the word count) to confirm it is correct
4. At an agreed time every day (such as 8 in the morning) the stations call each other once to check the line
5. Logbook: keep a copy of every telegram sent and received
6. Emergency telegrams (fire, flood, sudden illness) have priority, with a special opening signal laid down
```

### 9.8 Telegraph faults

| Symptom | Possible causes | How to find it |
|------|---------|--------|
| Nothing received at all | Broken wire; the other station's key short-circuit switch not closed; bad earth | Earth the line at your station and see whether the local galvanometer shows current; then check the line section by section |
| Signal comes and goes | Loose joints, wire rubbing on branches | Patrol the line; shake joints while watching the galvanometer |
| Signal weaker in rain | Damp insulators leaking | Clean or replace insulators; add cells |
| Sounder pulls in and does not release (held down) | Line touching earth somewhere (completing the circuit with the battery) or touching another wire | Disconnect section by section to find it |
| Sounder very faint | Local battery flat; relay contacts oxidised | Replace the battery; clean the contacts with fine sandpaper |
| Other signals mixed in | Line touching or too close to another line | Increase the spacing; check crossings |
| Signal weaker and weaker in drought | Earth drying out | Pour water into the earth pit; bury the earth plate deeper |

---

## 10. Difficulty and risk

| Item | Difficulty | Risk | Main hazards | Prerequisites |
|------|------|------|---------|------|
| Electroscope, electrophorus | ⭐ | ☠️ | Static sparks igniting flammable gases | Glass, rosin |
| Leyden jars, friction machine | ⭐⭐ | ☠️☠️ | Shock (several in parallel can kill) | Glass |
| Voltaic pile, cup battery | ⭐ | ☠️ | Salt water, dilute acid | Copper, zinc |
| Daniell cell | ⭐⭐ | ☠️☠️ | Copper sulphate poisoning, sulphuric acid | Copper, zinc, biscuit pots, copper sulphate |
| Leclanché cell | ⭐⭐⭐ | ☠️ | Manganese dust | Manganese dioxide, ammonium chloride |
| Lead-acid storage battery | ⭐⭐⭐ | ☠️☠️☠️ | Sulphuric acid, lead poisoning, hydrogen explosions, short-circuit burns | Lead, sulphuric acid, a charging source |
| Electromagnet | ⭐⭐ | ☠️ | Short-circuit heating, pinched hands | Soft iron, insulated copper wire |
| Induction experiments | ⭐⭐ | ☠️ | Low | Galvanometer, coils |
| Induction coil | ⭐⭐⭐ | ☠️☠️☠️ | Shock at over ten thousand V | Very fine enamelled wire, interrupter |
| Galvanometers, ammeters, voltmeters | ⭐⭐⭐ | ☠️ | Low | Magnetic needle, fine copper wire, resistance wire |
| Potentiometer, bridge | ⭐⭐⭐ | ☠️ | Low | Uniform resistance wire, standard cell |
| Drawing fine copper wire, covering it | ⭐⭐⭐⭐ | ☠️ | Burns from annealing, wire whipping back when it breaks in drawing | Draw plate, spinning, varnish and wax |
| Telegraph (within a yard) | ⭐⭐ | ☠️ | Low | Cells, key, sounder |
| Telegraph (lines of several tens of km) | ⭐⭐⭐⭐ | ☠️☠️ | Lightning, falls from poles | Large amounts of iron wire, insulators, organisation |

---

## 11. Checklists

### Before making cells

- [ ] Checked for salvageable batteries, multimeters, enamelled wire and magnets
- [ ] Whoever dilutes sulphuric acid knows "acid into water"; plenty of clean water, goggles and rubber gloves ready
- [ ] Lead, copper sulphate and lead oxide stored separately, marked "poison", away from food and children
- [ ] Cells kept in a ventilated place with no naked flames nearby
- [ ] Every cell marked with its polarity and assembly date

### Before making instruments

- [ ] A sensitive compass or magnetic needle
- [ ] Copper plates, copper sulphate and a balance ready for calibration by electrolytic copper
- [ ] A newly assembled Daniell cell, left to settle, as the voltage standard
- [ ] The 1 Ω copper-wire standard made, with its temperature noted
- [ ] A card for every instrument with its calibration date and corrections

### Winding coils and covering wire

- [ ] The copper wire annealed, even in thickness, its resistance measured
- [ ] The insulation passed the water test
- [ ] Wire diameter, number of turns and resistance recorded for every coil
- [ ] No continuity between coil and core checked

### Before opening a telegraph line

- [ ] The whole line patrolled: not touching trees, the ground or other wires
- [ ] Every station fitted with a lightning arrester, fuse and earthing switch
- [ ] Good earths at both stations (tested once in the rainy season and once in the dry season)
- [ ] Total battery voltage below 36 V; above that, follow the rules for high-voltage lines
- [ ] At least two qualified operators per station, with a code book and logbook
- [ ] A daily contact time and an emergency signal laid down

---

## Related chapters

- ⏮️ [Basic chemical industry](08-basic-chemical-industry.md) - sulphuric acid, copper sulphate, ammonium chloride and other cell materials
- ⏭️ [Generators and motors](../../../docs/11-工业革命重建/10-发电机与电动机.md) - magnets, commutators, self-excited generators: turning this chapter's induction into continuous power
- 🔗 [Power systems and applications](../../../docs/11-工业革命重建/11-电力系统与应用.md) - storage batteries in power stations, overhead lines, electrolytic refining of copper, **electrical safety**
- 🔗 [Overview and roadmap](00-overview-and-roadmap.md) - where the electrical stage stands in industrialisation as a whole
- 🔗 [Precision machine tools and measurement](02-precision-machine-tools-and-measurement.md) - calipers and micrometers for measuring wire, lathes for winding
- 🔗 [Sheet and wire](../05-metallurgy/11-sheet-and-wire.md) - draw plates, drawing steps and annealing
- 🔗 [Copper smelting](../05-metallurgy/02-copper-smelting.md) - sources and refining of copper
- 🔗 [Other metals](../05-metallurgy/10-other-metals.md) - sources of zinc and lead, and protection
- 🔗 [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) - an outline of the principles of circuits, cells, the telegraph and measurement
- 🔗 [Advanced chemistry – Electrochemistry](../09-advanced-science-and-engineering/05-advanced-chemistry.md#5-electrochemistry) - electrode potentials, Faraday's laws
- 🔗 [Rebuilding measurement standards – Electrical](../08-basic-science/09-rebuilding-measurement-standards.md#72-electricity) - calibrating current, voltage and resistance with electrolytic copper, the Daniell cell and copper wire
- 🔗 [Physics – Electricity and magnetism](../08-basic-science/02-physics.md#7-electricity-and-magnetism) - the basics of Ohm's law, electricity making magnetism and magnetism making electricity
- 🔗 [Lighting and energy – Storage battery safety](../07-everyday-living-skills/06-lighting-and-energy.md#battery-safety)

---

**Remember: first cells, then instruments, then coils; with inaccurate instruments, everything is guesswork. One iron wire and a dozen or so cells let two communities exchange messages within minutes: this is electricity's first gift to the rebuilder.**
