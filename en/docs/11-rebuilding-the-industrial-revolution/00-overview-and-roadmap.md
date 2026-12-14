# Overview and Roadmap

> **The industrial revolution is not one machine but a cycle that, once started, keeps itself turning: coal drives the machines, the machines dig more coal and smelt more iron, and the iron builds more machines. This chapter tells you what the cycle is made of and how to push it round, step by step**

## ⚠️ What this part is for

This part explains how to recreate the two industrial revolutions from scratch **after civilisation has collapsed, when all you have is what the earlier parts of this handbook let you make**. It only makes sense in that situation.

```
Three ground rules:
1. Use what already exists first: as long as the ruins still hold usable steel,
   electric wire, electric motors, bearings and books, use them first.
   Making your own steel or winding your own generators comes after they run out
2. Survival first: while food, clean water, hygiene and medical care are not
   stable, do not take people away to work on industry.
   The most common reason industrialisation fails is not technology but hunger
3. When something goes wrong, call 120: wherever an emergency service exists,
   always call 120 (or the local emergency number) first.
   Every dangerous job in this part is protected as if no outside help exists,
   but that is no excuse for taking risks

Dangers covered in this part (each chapter gives the details):
☠️ Boiler explosions: a small boiler stores as much energy as several kg of
   explosive and can bring a house down
☠️ Coal mines: firedamp and coal-dust explosions, carbon monoxide, flooding,
   roof falls — historically one of the deadliest trades
☠️ High voltage: a few hundred volts of direct current can kill
☠️ Molten metal and slag: splash explosively when they meet water
☠️ Strong acids, strong alkalis, chlorine: burn skin and eyes;
   chlorine can kill within minutes
☠️ Being caught in machinery: belts, gears and line shafts pull in clothing,
   hair and hands
☠️ Dust explosions: flour, coal dust and wood dust suspended in an enclosed
   space explode when they meet a flame
```

For carbon monoxide poisoning, see [Accidents at Home and on the Road - Carbon monoxide poisoning](../01-first-aid-and-family-health/07-home-and-traffic-accidents.md#carbon-monoxide-poisoning); for burns and scalds, see [Wounds and Injuries - Scalds and burns](../01-first-aid-and-family-health/02-wounds-and-injuries.md#scalds-and-burns); for electric shock, see [Acute Symptoms - Electrical injuries](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries).

This part expands "stages 2-5" (metallurgy and machinery, basic chemical industry, power, electricity) of the [Technology Rebuilding Roadmap](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md): part 09 explains the principles and the big picture; this part goes as far as **doing it with your own hands**. How the two fit together is set out in [section 6](#6-relation-to-the-part-09-roadmap).

---

## 1. What the industrial revolution is

### 1.1 Four elements: power, machines, materials, organisation

Before the industrial revolution people already had iron, water wheels and workshops. What really changed was that the following four things appeared **at the same time** and drove each other on:

| Element | Before the industrial revolution | After the industrial revolution | Chapters in this part |
|------|-----------|-----------|-----------|
| Power | A person about 75-100 W, a horse about 500 W; water wheels and windmills limited by place and season | Steam engines from a few kW to a few hundred kW, built anywhere; later electricity carried power to every machine | 01, 05, 06, 07, 10, 11 |
| Machines | Mostly wooden, made by a craftsman's feel, every one different | Iron machine tools making iron machines; parts made to drawings and gauges, interchangeable | 02, 07 |
| Materials | Charcoal iron, small output, high price; chemicals obtained here and there from wood ash, urine and minerals | Coke iron and steel; iron cheap enough to build bridges and lay rails; sulphuric acid and soda ash made in batches | 03, 04, 08 |
| Organisation | Family workshops, masters teaching apprentices, every product made differently | Factories, division of labour, standards, bookkeeping, transport networks, schools | 12 |

```
None of the four can be missing:
- Power without machines: the steam engine can only pump water;
  it cannot drive spinning or machine tools
- Machines without materials: you can build one machine, but not a hundred
- Materials without power: blowing, rolling and forging iron all rely on
  human and water power, and the scale never grows
- The first three without organisation: the technology stays in a few heads
  and dies with them
```

### 1.2 The two industrial revolutions

| | First (steam) | Second (electricity and chemicals) |
|---|---|---|
| Approximate dates (Britain, Western Europe) | About 1760-1850 | About 1860-1910 |
| Power | Water wheel → steam engine | Steam engine driving generators → electric motor |
| Materials | Coke pig iron, wrought iron | Cheap steel (converter, open hearth), copper, aluminium |
| Chemistry | Sulphuric acid, soda ash and bleaching powder begin to be made in batches | A systematic chemical industry: ammonia-soda process, contact-process sulphuric acid, electrolysis, fertilisers |
| Typical products | Machine-spun cotton yarn, iron rails, steam locomotives, steamships | Electric light, telegraph and telephone, electric motors, steel rails, fertilisers |
| Source of knowledge | Mainly craftsmen's trial and error | More and more dependent on science (electromagnetism, chemistry) |

The first revolution was groped out by craftsmen and took nearly a hundred years; the second was built on science and went much faster. The rebuilder's advantage is that **the answers to both are already known**, but materials, precision and skilled hands do not appear by themselves just because you know the answer.

### 1.3 The essence of the industrial revolution: a positive feedback loop

```
The core loop of the first industrial revolution:

        ┌──────────── more coal ◄────────────────┐
        ▼                                         │
   steam engine (burns coal) ──► pumps and hoists mines ─┘
        │
        ▼
   coke ironmaking, blowing, rolling ──► more and cheaper iron
        │                                    │
        ▼                                    ▼
   iron machine tools ──────────────► more and better steam engines, more machines
        │
        ▼
   railways, steamships ──► coal, ore and grain carried further and cheaper
                            ──► back to the start of the loop

Once the loop starts turning, every turn is bigger than the last.
The hard part of industrialisation is the first turn: the first steam engine
has to be built with human and water power, the first iron smelted with
charcoal, the first machine tool made by hand.
```

![The positive feedback loop of the first industrial revolution: coal fuels the steam engine; the steam engine pumps and hoists mines, which dig more coal, and powers blowing and rolling for ironmaking; the iron becomes machine tools, which build more steam engines, locomotives and ships; railways and steamships carry coal, ore and grain more cheaply, back to the start](../../images/industrial-feedback-loop.svg)

*Figure: once the loop starts turning, every turn is bigger than the last; the hard part is the first turn*

**Worked example: how many people's strength is 1 t of coal worth?**

```
Calorific value of coal: about 25-30 MJ/kg; use 28 MJ/kg
Heat in 1 t of coal = 1000 × 28 = 28000 MJ ≈ 7800 kWh

One adult doing a day of heavy work (8 hours, about 100 W) ≈ 0.8 kWh of
mechanical work

Efficiency of different steam engines in turning heat into mechanical work (about):
- Newcomen atmospheric engine: about 0.5-1%  → 1 t of coal gives 39-78 kWh
                                ≈ 50-100 person-days
- Watt low-pressure engine:     about 2-4%   → 1 t of coal gives 156-312 kWh
                                ≈ 200-400 person-days
- High-pressure compound engine: about 10-15% → 1 t of coal gives 780-1170 kWh
                                ≈ 1000-1500 person-days

Conclusions:
- Even the clumsiest Newcomen engine, pumping water at a coal-mine pithead
  (where coal costs almost nothing), is cheaper than hiring people
  → this is why the steam engine appeared first at coal mines
- Every doubling of efficiency opens up a large new area where steam engines
  pay (the further from the mine, the dearer the coal)
```

---

## 2. Looking back: why it happened in Britain

### 2.1 Timeline

```
The years are approximate; they are for understanding the order of events,
not for memorising

1709       Darby succeeds in smelting iron with coke at Coalbrookdale
           (coke blast furnace)
1712       Newcomen atmospheric steam engine, used to pump mines
1733       Kay's flying shuttle; weaving speeds up → not enough cotton yarn
around 1764 Spinning jenny (hand-driven, one person spins several threads at once)
1769       Arkwright's water frame → spinning moves into water-powered mills
1769       Watt's separate condenser patent
1774       Wilkinson's boring mill; for the first time large cylinders can be
           bored round enough
1776       The first Watt steam engines delivered for use
1784       Cort's puddling process and rolls; pig iron turned into wrought iron
           in large quantities
1780s      Watt's double action, sun-and-planet gear, parallel motion and
           centrifugal governor completed one after another
about 1800 Maudslay's all-metal screw-cutting lathe; the beginning of
           standard screw threads
1800       Volta's pile
1804       Trevithick's high-pressure steam locomotive
1825       Stockton and Darlington Railway
1828       Neilson's hot blast; coke consumption drops sharply
1831       Faraday's electromagnetic induction
1841       Whitworth proposes a unified screw-thread standard
1844       The telegraph comes into commercial use
1856       Bessemer converter; steel becomes cheap for the first time
1860s      Siemens-Martin open hearth; Solvay ammonia-soda process
around 1866 Self-excited generator
1870s      Gramme ring-armature generator; electric motors become practical;
           contact-process sulphuric acid begins industrial production
1879       Carbon-filament incandescent lamp
1882       The first commercial power stations
1880s-1890s Alternating current, transformers, long-distance transmission;
           electrolytic aluminium
```

```
From 1709 to 1882 is about 170 years
A rebuilder who knows the answers can skip a great deal of groping,
but cannot skip building up materials, precision and skilled people
For a realistic estimate, see section 4
```

### 2.2 Why Britain

Historians offer many explanations; the ones below are fairly widely accepted, and **each has a direct lesson for rebuilding**:

```
1. Labour was dear, energy was cheap
   - British wages were then higher than on the European continent and in Asia,
     and coal lay near the surface and was cheap
   - The point of a machine is "replacing labour with energy and capital"
   - Where labour is cheap and fuel dear, machines do not pay and nobody
     improves them
   → Lesson: after a collapse people are few and labour is very dear —
     this favours mechanisation; but you have to get the energy yourself,
     and the location of coal and water power decides where industry goes

2. A shortage of wood forced the move to coal and coke
   - Forests were cut down for charcoal and shipbuilding; charcoal got dearer
     and dearer
   - Forced to use coal → mines went deeper → mines flooded → pumps were
     needed → the steam engine
   → Lesson: fuel is the first bottleneck; see part 04, "Firewood and
     Woodland Management"

3. Solving one problem creates a new problem in the next link (chain reaction)
   - The flying shuttle made weaving faster → not enough yarn → spinning
     machines → too much yarn → the power loom
   - The steam engine needed round cylinders → the boring mill → precision
     machine tools → better steam engines
   → Lesson: do not stare at one machine; watch the slowest link in the
     whole chain

4. Craftsmen and knowledge
   - Clockmakers, instrument makers and millwrights knew gears, precision
     work and measurement
   - Scientific societies, journals and patents let knowledge spread and
     earn money
   → Lesson: literacy, records, standards and apprenticeship are the
     "software" of industry

5. Transport and markets
   - An island with a long coastline, which later dug many canals, could move
     heavy goods (coal, iron, ore) cheaply
   - The market was big enough for mass production to sell
   → Lesson: scaling up needs transport and exchange; a small community of a
     few dozen people has no market for industry

6. Capital and institutions
   - People with accumulated wealth were willing to invest in mines and
     factories; property rights and contracts were fairly reliable
   → Lesson: industry first needs years of food and labour to be "invested";
     see section 3
```

### 2.3 Why it did not happen first elsewhere

Song dynasty China was already smelting iron with coal and driving spinning wheels and bellows with water power (the water-powered blowing engine, *shuipai*), and its iron output led the world at the time, yet it did not go on to develop the steam engine and the factory system. Common explanations include: labour was relatively cheap; the coalfields were far from the economic centres; there was no pressing need like the British mines' "pump or close". Scholars still argue about it, but one thing is clear: **the technology itself had long been available; what was missing was the economic condition that sets the loop turning**.

When rebuilding, create that condition on purpose: let machines do the job in the community that is **shortest of hands and hardest work**.

---

## 3. Prerequisites for starting from scratch

### 3.1 Population

Industry needs full-time people. Below are **rough orders of magnitude**, consistent with [Technology Rebuilding Roadmap - What a small community can do](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md#6-what-a-small-community-can-achieve):

| Community size | Industry it can sustain | Full-time non-farming workers (about) |
|---------|-------------|------------------|
| A few dozen people | Handicrafts; using materials from the ruins; small water wheels; charging from salvaged generators | A few (mostly part-time) |
| A few hundred people | Water-powered workshops (mill, saw, tilt hammer, blowing); small iron furnaces; simple lathes; burning lime, bricks, pottery | A few dozen |
| A few thousand people | Coal pits and coking; small blast furnaces and puddling; machine shop and metal lathes; steam engines; sulphuric acid and soda ash; telegraph and small power station | A few hundred |
| Tens of thousands or more (several communities working together) | Coke blast furnaces and steel rolling; converter steel; railways; fertilisers; a proper power grid | A few thousand |

```
Why so many people?
- Every key skill needs at least 2-3 people who know it (so that one death
  does not end it)
- A blast furnace runs continuously for months, in three shifts, plus ore
  supply, coke supply, transport and repairs
- Behind one steam engine stand: miners, charcoal burners, furnacemen,
  moulders, smiths, fitters, turners, pattern makers, boilermen, draughtsmen,
  bookkeepers — every trade needs people
- Someone also has to teach the children, treat the sick and manage the grain
```

### 3.2 Food surplus

People who do not farm live on other people's surplus. **The surplus decides how many workers can be fed; the number of workers decides how far you can go.**

```
Worked example: how many people can a community of 1000 spare for industry?

Food needed: about 250 kg of grain per person per year (plus beans, oil,
  vegetables, meat)
  1000 people × 250 kg = 250 t of grain per year

With traditional animal-powered farming (average conditions), one farm worker
  produces about 1-1.5 t of grain per year
  Farm workers needed ≈ 250 ÷ 1.25 ≈ 200 people

Of 1000 people, about 500 are adults able to do heavy work
  - Farming (crops, livestock; more at harvest peaks): about 200-250 people
  - Cooking, fetching water, minding children, caring for the old and sick:
    about 100 people
  - Carpentry, textiles, house repair, pottery, charcoal burning, medicine,
    teaching: about 80-120 people
  - Left over for full-time metallurgy, machinery and coal mining:
    about 50-100 people

Conclusions:
- 1000 people can only support "stages 1 and 2" (water-powered workshops,
  small ironmaking, machine repair)
- To open coal pits, build blast furnaces and make steam engines, you need
  either a population of several thousand, or higher farm yields first
  (better seed, fertiliser, draught animals, labour saved by water-powered mills)
- Every farming improvement (plough, rotation, manuring, water-powered milling)
  turns directly into hands for industry
```

Around 1800 only about 1/3 of Britain's population worked on the land; this was one of the preconditions of industrialisation, not its result.

### 3.3 Division of labour and specialisation

```
Benefits of division of labour (chapter 12 goes into detail):
- One person doing one job is, after a few months, several times as efficient
  as someone doing it part-time
- Full-time people improve their tools; part-time people just make do
- But division of labour requires: surplus food to feed the specialists;
  a way to exchange and keep accounts; someone to coordinate

Trades that need to specialise first (in order of priority):
1. Blacksmith/forger (tools are the basis of everything)
2. Carpenter/millwright (water wheels, windmills, machine frames, wooden patterns)
3. Charcoal burner, kiln worker (fuel and refractories)
4. Fitter/mechanic (assembly, repair, scraping)
5. Miner (coal, iron ore, limestone)
6. Record keeper/teacher (accounts, drawings, training)
```

For how to divide labour and keep accounts, see [Bookkeeping, Trade and Division of Labour - Division of labour and cooperation](../07-everyday-living-skills/13-record-keeping-trade-and-division-of-labour.md#division-of-labour-and-cooperation).

### 3.4 Literacy and measurement

```
The "software" that must exist before industrialisation:
✓ Literacy: at least the key people in every trade can read and write operating
  rules and record data
✓ Arithmetic: multiplication and division, proportion, area and volume;
  able to follow the worked examples in this part
✓ Unified weights and measures: the whole community uses one set of standards
  for length, mass, time and temperature
  → without a unified length, drawings are useless; without a unified pressure
    unit, boilers cannot be managed
✓ Drawings: three views, dimensioning (chapter 12)
✓ The habit of recording: every heat of iron, every machine, every accident
  is written down
```

For rebuilding units, see [Rebuilding Measurement Standards](../08-basic-science/09-rebuilding-measurement-standards.md); for copying and keeping standards, see [Rebuilding Measurement Standards - Making and keeping standards](../08-basic-science/09-rebuilding-measurement-standards.md#8-making-and-keeping-standards); for teaching, see [Education and Passing On Knowledge](../07-everyday-living-skills/12-education-and-knowledge-preservation.md).

### 3.5 Resources and choice of site

Where industry goes is decided by resources, and once built it is hard to move. When choosing a site, look at all of these together:

| Resource | Use | Requirement |
|------|------|------|
| Water power | Main power in stage 1; later drives generators | A river that flows all year, with a fall of 2-10 m or more; does not freeze solid in winter |
| Forest | Charcoal, timber, wooden patterns | Woodland that can be cut in rotation; see [Firewood and Woodland Management](../04-farming-and-animal-husbandry/09-firewood-and-woodland-management.md) |
| Coal | Main fuel from stage 3 on | Outcrops or shallow coal; the closer to the workshops the better |
| Iron ore | Ironmaking | Haematite, magnetite, limonite; bog iron ore can be used first |
| Limestone | Flux for ironmaking, lime, cement, chemicals | Needed at almost every stage |
| Fireclay | Furnace linings, crucibles, firebricks | Clay or sandstone that withstands 1500°C or more |
| Transport | Moving coal, ore and grain | A navigable river or gently graded roads |

```
Historical industrial districts were almost all where "coal + iron ore +
waterway" coincide
If the three are not in one place: stay closest to coal (coal is moved in the
largest quantities; smelting 1 t of iron takes several t of coal),
then to a waterway
```

### 3.6 Prerequisite checklist

Before committing full-time people to industry, check:

- [ ] Food has been in surplus for two years or more in a row, with at least a year's reserve
- [ ] Clean water, latrines and basic hygiene are solved, with no persistent epidemic
- [ ] Someone knows basic first aid, and there is a fixed place to treat burns and injuries
- [ ] The community has unified units of length, mass and time, and well-kept standards
- [ ] At least one person who can read, write and calculate is responsible for records
- [ ] Every key craft (smithing, carpentry, kilns) has at least 2 people who know it, and they are training apprentices
- [ ] A site for water or wind power has been found, and you know where iron ore, limestone and clay are
- [ ] There is a plan for rotational woodland, or coal has been found
- [ ] Usable metal, tools and books in the ruins have been counted and stored in one place
- [ ] The community has agreed rules on "how many people and how much food go into industry"

---

## 4. Stages and realistic estimates

### 4.1 Overview

This part divides industrialisation into six stages, plus organisation-building throughout. The stages overlap: when one stage begins, the one before keeps growing.

```
              ┌──────────────────────────────────────────────────┐
              │  Throughout: organisation (division of labour,     │  Chapter 12
              │  standards, drawings, schools, bookkeeping)        │
              └──────────────────────────────────────────────────┘

Stage 1  Water-powered mechanisation  water wheels, windmills, mills,      Chapter 01
   │                                  tilt hammers, blowing
Stage 2  Machine tools and measurement  surface plates, lathes,            Chapter 02
   │                                    lead screws, gauges
Stage 3  Coal, coke and iron   coal pits, coking, blast furnaces,          Chapters 03, 04
   │                           puddling, rolling
Stage 4  Steam power           atmospheric engine → Watt engine →          Chapters 05, 06, 07
   │                           high-pressure boiler
Stage 5  Basic chemical industry  sulphuric acid, soda ash, bleaching      Chapter 08
   │                              powder, fertiliser, glass
   │                              (can run alongside stages 3 and 4)
Stage 6  Electricity           batteries and telegraph → generators and    Chapters 09, 10, 11
                               motors → small grid
                               (can come much earlier with salvaged copper
                               wire and magnets; see section 7)
```

![The six stages of industrialisation: water-powered mechanisation, machine tools and measurement, coal, coke and iron, steam power, basic chemical industry, electricity, plus organisation throughout; on the right, the matching stages 2-5 of the part 09 roadmap](../../images/industrialization-stages.svg)

*Figure: the basic chemical industry can run alongside stages 3 and 4; with salvaged copper wire and magnets, electricity can come much earlier*

### 4.2 Stage 1: water-powered mechanisation

```
Goal: use water power (or wind) instead of human strength for the hardest
      repetitive work
Key products:
  - One water wheel (overshot is best, about 2-10 kW)
  - Driving at least two of: milling flour, sawing, tilt hammer, blowing, pumping
Prerequisites: carpentry, simple ironwork (journals, hoops, pins),
               masonry (weir, channel)
People: 10-30 people for a few months to build; 2-5 full-time millwrights and
        smiths to run it
Timescale: from surveying the site to the first wheel turning, about 1-2 years
Bottlenecks: choice of site and the weir; wear of wooden gears and bearings
Graduation standard:
  ✓ The wheel runs steadily most of the year
  ✓ A water-blown furnace can smelt iron or melt copper continuously
  ✓ The water-powered tilt hammer forges usable ironwork every day
```

**Worked example**: fall 4 m, flow drawn off 0.2 m³/s, overshot efficiency about 60%:

```
Power ≈ 9.8 × 0.2 × 4 × 0.6 ≈ 4.7 kW
≈ the strength of 50 people working continuously, without eating or resting
```

For the water power formula, see [Thermodynamics and Engines - Water power](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#81-water-power); for design and construction, see [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md).

### 4.3 Stage 2: machine tools and measurement

```
Goal: be able to make interchangeable metal parts to size
Key products:
  - Three cast-iron surface plates lapped against each other (reference plane),
    straightedge, square
  - One metal lathe with a lead screw (able to cut threads)
  - Taps and dies for a standard thread, calipers, gauges
  - One boring mill that can bore cylinders (in preparation for stage 4)
Prerequisites: stage 1 water power (to drive the lathe and grinding);
               able to cast iron, or have salvaged steel
People: a machine shop of 5-15 people
Timescale: surface plates and lathe about 1-3 years; precision good enough to
           build steam engines, about 5-10 years
Bottlenecks: precision can only be raised one level at a time, not skipped;
             training skilled workers
Precision reachable at each level (about):
  - Hand filing, by eye: about 0.5 mm
  - Scraped surface plates, calipers: about 0.1 mm
  - Lead-screw lathe, micrometer: about 0.02 mm
  - Precision grinding, gauge blocks: about 0.002 mm (this step is very hard,
    but steam engines do not need it)
Graduation standard:
  ✓ Bolts and nuts made by two different people from the same drawing
    are interchangeable
  ✓ A cylinder of 300 mm diameter can be bored with an error under 1 mm
```

See [Precision Machine Tools and Measurement](02-precision-machine-tools-and-measurement.md); for basic hand fitting, see [Fitting and Machining](../05-metallurgy/09-bench-work-and-machining.md).

### 4.4 Stage 3: coal, coke and iron

```
Goal: go from "a few hundred kg of iron a year" to "a few t of iron a day"
Key products:
  - One small coal pit (with ventilation, drainage and roof support)
  - Coking ovens (heap coking first, then beehive ovens)
  - One small blast furnace (about 5-8 m high, about 1-5 t of pig iron a day)
  - Puddling furnace (pig iron → wrought iron), water-powered rolling mill
Prerequisites: stage 1 water-powered blowing; refractories; limestone;
               stage 2 machine-shop capability
People: coal pit 20-50, coking 10-20, blast furnace with supply and transport
        50-100, puddling and rolling 20-50
Timescale: from the first coal pit to the first coke pig iron, about 3-5 years;
           steady production about 5-10 years
Bottlenecks: mine safety; the blast furnace must run continuously (stopping it
             may freeze it; three shifts); transport
Graduation standard:
  ✓ The blast furnace can stay in blast for months
  ✓ The community has enough iron for all its farm tools, with some to spare
    for machines
```

```
Why must you change from charcoal to coke?
- A small blast furnace needs about 1-1.5 t of charcoal or more per t of pig
  iron, equal to about 5-10 t of wood
- At 2 t of pig iron a day, a year needs several thousand t of wood,
  which needs several thousand ha of rotational woodland
- Charcoal is soft; in a taller furnace it gets crushed, so the furnace cannot
  be made bigger
→ Coke is hard, has a high calorific value and comes from concentrated
  deposits; it is the precondition for scaling up iron and steel
```

See [Coal and Coke](../../../docs/11-工业革命重建/03-煤与焦炭.md) and [Scaling Up Iron and Steel](../../../docs/11-工业革命重建/04-钢铁的规模化.md); for small-scale ironmaking, see [Smelting Iron](../05-metallurgy/01-iron-smelting.md); for blowing, see [Blowing Equipment and Forges](../05-metallurgy/08-bellows-and-forges.md).

### 4.5 Stage 4: steam power

```
Goal: free power from the river so it can be built anywhere
Historical route and the recommended rebuilding route:
  Step 1  Atmospheric engine (Newcomen type): low pressure, low cylinder
          precision (it works even with gaps of a few mm), used to pump coal
          pits — coal is cheapest at the pithead, so low efficiency still pays
  Step 2  Add a separate condenser (Watt single-acting pumping engine):
          still low pressure; coal consumption drops to about 1/3
  Step 3  Double action + crank + flywheel + governor: can drive rotating
          machinery (factories, rolling mills, blowing)
  Step 4  High-pressure boiler + high-pressure engine: small and powerful,
          can be put on vehicles and ships
          — reliable boiler material, riveting and hydrostatic testing must
          come first
Key product: one rotative steam engine of 5-20 kW with its boiler, driving
             a factory
Prerequisites: stage 2 boring mill; stage 3 cast iron and wrought-iron plate; coal
People: building one engine needs moulders, fitters, turners, boilermakers and
        pattern makers, about 20-40 people for a few months to a year
Timescale: from the first atmospheric engine to a reliable rotative steam
           engine, about 5-15 years
Bottlenecks: cylinder precision; boiler safety; sealing (piston rings, packing)
Graduation standard:
  ✓ The steam engine runs 10 hours or more a day, stopping for maintenance
    no more than once a week
  ✓ The boiler passes a hydrostatic test every year and is run by a
    certified operator
```

```
On "which kind to build first":
Part 09 says "you can start directly with a double-acting steam engine with a
separate condenser" — that is right as far as design goes: the separate
condenser needs no extra precision and should be fitted from the very first
engine.
But whether you can build double-acting engines, and how much pressure you can
use, depends on your cylinder-boring precision and boiler material.
If you cannot, start honestly with a low-pressure pumping engine. There is no
shame in it.
```

See [Steam Engine Principles and Construction](../../../docs/11-工业革命重建/05-蒸汽机原理与制造.md), [Boilers and High-Pressure Steam](../../../docs/11-工业革命重建/06-锅炉与高压蒸汽.md) and [Applications of Steam Power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md); for an overview of the principles, see [Thermodynamics and Engines - History](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md#41-how-they-developed).

### 4.6 Stage 5: basic chemical industry

```
Goal: turn acids, alkalis, bleach and fertiliser from "a little now and then"
      into "supplied as needed"
Key products (in the usual order of priority):
  1. Lime, cement (most communities already have these in stage 1)
  2. Sulphuric acid (the mother of the chemical industry: storage batteries,
     fertiliser, treating metals, making other acids)
  3. Soda ash, caustic soda (glass, soap, papermaking, textiles)
  4. Bleaching powder (disinfecting drinking water, bleaching cloth and paper)
  5. Superphosphate (bone meal + sulphuric acid; raises grain yields →
     feeds more workers)
  6. Glass on a larger scale (vessels, windows, lamp bulbs)
Prerequisites: kilns, acid-resistant vessels (lead, ceramics, glass);
               sulphur or pyrite; salt
People: a small workshop of 5-20 people for each product
Timescale: sulphuric acid and bleaching powder can start within a few years if
           someone understands chemistry; demanding processes such as the
           ammonia-soda process need more than ten years of accumulated experience
Bottlenecks: corrosion-resistant materials; toxic gas leaks; pollution from
             waste solids and waste water
Graduation standard:
  ✓ Drinking water can be disinfected with bleaching powder
  ✓ There is a fixed yearly output of sulphuric acid and soda ash for other trades
```

**The chemical industry in this part is described only at the level of industrial principles and process flow.** See [Basic Chemical Industry](../../../docs/11-工业革命重建/08-基础化学工业.md); for chemistry at the laboratory level, see [Chemistry](../08-basic-science/03-chemistry.md) and [Advanced Chemistry](../09-advanced-science-and-engineering/05-advanced-chemistry.md).

### 4.7 Stage 6: electricity

```
Goal: deliver power and light to every machine and every household
Historical route and the recommended rebuilding route:
  Step 1  Batteries (copper-zinc, Daniell, lead-acid) + home-made instruments
          + electromagnets → telegraph
  Step 2  Permanent-magnet or separately excited generator driven by a water
          wheel, to charge storage batteries and light arc lamps
  Step 3  Self-excited DC generator, DC motor → machines in the factory start
          to have their own electric motors
  Step 4  Small grid (a few hundred V DC, or AC with transformers),
          incandescent lamps, electrolysis
Key product: a water- or steam-powered station of 10-50 kW, supplying lighting
             and small factories for a village or small town
Prerequisites: copper (wire drawing) and insulating materials; soft iron or
               silicon-steel sheet for cores; bearings; steady power
People: winding, assembly, line building, operation and maintenance,
        about 10-30 people
Timescale: with salvaged materials, the first generator can run within a few
           months; making everything yourself (drawing copper wire, making
           insulation, making magnets), about 5-15 years
Bottlenecks: copper and insulation; safety with high voltage
Graduation standard:
  ✓ The station supplies power continuously, with fuses and earthing
  ✓ The telegraph links neighbouring communities
```

**Worked example**: what can a 10 kW station do?

```
- Incandescent lamps (carbon filament, about 3 lm/W, very dim): about 50 W each
  → about 200 lamps
  or: electric motors driving 10 machine tools of 1 kW each
- Generating 10 hours a day = 100 kWh
- If salvaged LED lamps (about 100 lm/W) replace carbon-filament lamps, the same
  energy gives dozens of times more light
  → once again: use what already exists first
```

See [Batteries and Electromagnetism](../../../docs/11-工业革命重建/09-电池与电磁学.md), [Generators and Motors](../../../docs/11-工业革命重建/10-发电机与电动机.md) and [Power Systems and Applications](../../../docs/11-工业革命重建/11-电力系统与应用.md); for the principles, see [Electrical Engineering and Electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md).

### 4.8 Throughout: organisation

```
Every stage needs:
- Division of labour and specialists (who does what, who feeds whom)
- Standards: unified screw threads, gauges, drawing conventions, units
- Records: every heat, every machine, every accident
- Apprenticeship and schools: every skill has a successor
- Labour protection: working hours, guarding, accident investigation
- Environment and hygiene: smoke, waste water and waste solids kept away from
  water sources and homes
```

See [From Technology to Industry](../../../docs/11-工业革命重建/12-从技术到工业.md).

### 4.9 Table of realistic estimates

The table below is a rough estimate for **starting from scratch, with only the skills of the earlier parts and almost no salvageable materials**. The numbers show orders of magnitude only; in practice they can differ several-fold with resources, climate, population and luck.

| Stage | Community size | Full-time industrial workers | Typical power | Iron output per year | Timescale |
|------|---------|------------|---------|-----------|---------|
| Starting point (survival and farming stable) | A few hundred | A few | Human and animal power | A few dozen kg (mostly salvaged) | 3-10 years |
| 1 Water-powered mechanisation | A few hundred | A dozen to a few dozen | Water wheel 2-10 kW | A few hundred kg to a few t (bloomery iron) | 1-3 years |
| 2 Machine tools and measurement | A few hundred to a thousand or more | A few dozen | Water wheel | A few t | 3-10 years |
| 3 Coal, coke and iron | A few thousand | One or two hundred | Water wheels, early steam pumping | A few hundred to over a thousand t | 5-10 years |
| 4 Steam power | A few thousand to ten thousand or more | A few hundred | Steam engines 5-50 kW | Over a thousand t | 5-15 years |
| 5 Basic chemical industry | A few thousand to ten thousand or more | A few dozen to a hundred or more | As above | — | Alongside 3 and 4 |
| 6 Electricity | A few thousand or more | A few dozen | Water or steam driving generators 10-100 kW | — | 5-15 years |

```
Altogether: from scratch to "small grid + steam factories", a realistic estimate
is two or three generations (about 40-80 years)
Britain historically took about 170 years; knowing the answers we can go more
than twice as fast, but hardly faster:
- Training a skilled moulder, turner or boilerman takes several years
- Population grows slowly, and every stage needs more people
- Every level of precision has to be made with the tools of the level before

If the ruins still hold plenty of material (steel, copper wire, electric motors,
bearings, books):
- Stage 6 can move to the very front: a salvaged car alternator + a water wheel
  gives electricity within a few months
- Stage 2 can start from salvaged bench drills, steel and calipers, saving
  several years
- But salvaged things run out and rust; your own capacity to produce must be
  built sooner or later
```

---

## 5. Reading order for the chapters of this part

### 5.1 The chapters at a glance

| Ch. | Title | Stage | Difficulty | Risk | Main content |
|----|------|------|------|------|---------|
| 00 | Overview and Roadmap (this chapter) | All | ⭐ | — | Four elements, history, prerequisites, stages, reading order |
| 01 | [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md) | 1 | ⭐⭐⭐ | ☠️☠️ | Designing water wheels and windmills, transmission, mills, sawing, tilt hammers |
| 02 | [Precision Machine Tools and Measurement](02-precision-machine-tools-and-measurement.md) | 2 | ⭐⭐⭐⭐ | ☠️☠️ | Three plates, lathe, lead screw, boring mill, gauges |
| 03 | [Coal and Coke](../../../docs/11-工业革命重建/03-煤与焦炭.md) | 3 | ⭐⭐⭐ | ☠️☠️☠️☠️☠️ | Finding coal, small coal pits, firedamp and flooding, coking |
| 04 | [Scaling Up Iron and Steel](../../../docs/11-工业革命重建/04-钢铁的规模化.md) | 3 | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Blast furnace, puddling, rolling mill, converter and open hearth |
| 05 | [Steam Engine Principles and Construction](../../../docs/11-工业革命重建/05-蒸汽机原理与制造.md) | 4 | ⭐⭐⭐⭐ | ☠️☠️☠️ | Atmospheric engine, Watt engine, design calculations, construction |
| 06 | [Boilers and High-Pressure Steam](../../../docs/11-工业革命重建/06-锅炉与高压蒸汽.md) | 4 | ⭐⭐⭐⭐ | ☠️☠️☠️☠️☠️ | Boiler types, wall-thickness calculation, safety fittings, inspection |
| 07 | [Applications of Steam Power](../../../docs/11-工业革命重建/07-蒸汽动力的应用.md) | 4 | ⭐⭐⭐ | ☠️☠️☠️ | Line shafts and belts, textiles, mines, ships, railways |
| 08 | [Basic Chemical Industry](../../../docs/11-工业革命重建/08-基础化学工业.md) | 5 | ⭐⭐⭐⭐ | ☠️☠️☠️☠️ | Sulphuric acid, soda ash, bleaching powder, fertiliser, glass |
| 09 | [Batteries and Electromagnetism](../../../docs/11-工业革命重建/09-电池与电磁学.md) | 6 | ⭐⭐ | ☠️☠️ | Batteries, electromagnetic experiments, home-made instruments, wire, telegraph |
| 10 | [Generators and Motors](../../../docs/11-工业革命重建/10-发电机与电动机.md) | 6 | ⭐⭐⭐ | ☠️☠️☠️ | Magnets, generators, motors, transformers |
| 11 | [Power Systems and Applications](../../../docs/11-工业革命重建/11-电力系统与应用.md) | 6 | ⭐⭐⭐ | ☠️☠️☠️☠️ | Small grid, electric lighting, electrolysis, electrical safety |
| 12 | [From Technology to Industry](../../../docs/11-工业革命重建/12-从技术到工业.md) | Throughout | ⭐⭐ | ☠️ | Division of labour, standards, drawings, schools, labour protection |

Difficulty: ⭐ reading and understanding only → ⭐⭐⭐⭐⭐ needs years of experience and a large team; risk: ☠️ low → ☠️☠️☠️☠️☠️ a single mistake can kill several people.

### 5.2 Recommended reading order

```
Route A: the full route (recommended for those doing the planning)
  00 Overview → 12 From technology to industry (read organisation first,
  then technology)
  → 01 Water wheels and windmills → 02 Machine tools → 03 Coal → 04 Iron and steel
  → 05 Steam engines → 06 Boilers → 07 Applications of steam
  → 08 Chemicals → 09 Batteries and electromagnetism → 10 Generators
  → 11 Power systems

Route B: "electricity first", while the ruins still hold plenty of material
  00 → 09 Batteries and electromagnetism (measuring instruments, storage batteries)
  → 10 Generators and motors (using salvaged generators and motors)
  → 01 Water wheels and windmills (to drive the generators)
  → 11 Power systems (distribution, safety)
  → then go back to 02, 03, 04 to build your own materials and machining capacity

Route C: only for mine drainage and power
  00 → 01 → 02 (boring-mill section) → 03 → 05 → 06 → 07

Whatever the route:
⚠️ Before building a boiler, read all of the safety sections of chapter 06
⚠️ Before going down a coal pit, read all of the safety sections of chapter 03
⚠️ Before touching anything above 36 V, read all of the electrical safety
   section of chapter 11
```

```
Dependencies between the chapters of this part (arrows mean "needs first"):

01 Water wheels ──► 02 Machine tools ──► 05 Steam engines ──► 07 Steam applications
    │                   ▲                   ▲
    │                   │                   │
    ▼                   │                   │
03 Coal and coke ──► 04 Iron and steel ──► 06 Boilers
    │
    ▼
08 Chemicals ──► 09 Batteries ──► 10 Generators and motors ──► 11 Power systems
                    ▲                   ▲
                    │                   │
                    └─ 01 Water wheels ─┘ (shortcut: water power driving
                                           generators directly)

12 From technology to industry: related to every chapter; come back to it
   at any time
```

![Dependencies between the chapters of part 11 (arrows mean "needs first"), the three reading routes and the three safety requirements that must be read first](../../images/industrial-chapter-map.svg)

*Figure: the blue dashed line is the shortcut of a water wheel driving a generator directly; come back to chapter 12 at any time*

### 5.3 What you should be able to do after each chapter

- [ ] 01: from a river's fall and flow, work out the power of a water wheel and choose its type and size
- [ ] 02: explain why three plates give a true plane, and plan the bootstrapping steps of a lead-screw lathe
- [ ] 03: recognise a coal outcrop, and know the ventilation, drainage and firedamp checks a small coal pit must have
- [ ] 04: estimate the size, blast volume and daily output of a small blast furnace, and know the principle of puddling
- [ ] 05: from the power needed, work out bore, stroke and speed, and know why the atmospheric engine comes first
- [ ] 06: use the thin-walled cylinder formula to calculate boiler wall thickness, and know what each safety fitting does
- [ ] 07: work out pulley diameter ratios, design a line-shaft drive and fit its guards
- [ ] 08: explain the production principles and main dangers of sulphuric acid, soda ash and bleaching powder
- [ ] 09: make a copper-zinc cell and a galvanometer, and repeat Oersted's and Faraday's experiments
- [ ] 10: work out a generator's EMF, and know how winding, cores and commutators are made
- [ ] 11: calculate conductor cross-section and voltage drop, and give a small grid its fuses and earthing
- [ ] 12: draw up division of labour, standards, records and safety rules for a factory

---

## 6. Relation to the part 09 roadmap

The [Technology Rebuilding Roadmap](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md) is the technology tree of the whole handbook, from stage 0 (survival) to stage 7 (electronics). This part expands only **stages 2 to 5**:

| Stage in part 09 | Related chapters in part 09 (principles, overview) | This part (hands-on) | Existing content in part 05 and elsewhere |
|---------------|------------------------------|-----------------|-----------------|
| 2 Metallurgy and machinery | [Engineering Mechanics and Materials](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md) | 01 Water wheels and windmills, 02 Machine tools, 03 Coal, 04 Iron and steel | All chapters of [Metallurgy](../05-metallurgy/README.md) |
| 3 Basic chemical industry and materials | [Advanced Chemistry](../09-advanced-science-and-engineering/05-advanced-chemistry.md) | 08 Basic chemical industry | [Lime and Building Materials](../07-everyday-living-skills/16-lime-and-building-materials.md), [Pottery, Glass and Papermaking](../07-everyday-living-skills/11-pottery-glass-and-papermaking.md) |
| 4 Power | [Thermodynamics and Engines](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md) | 05 Steam engines, 06 Boilers, 07 Applications | — |
| 5 Electricity | [Electrical Engineering and Electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) | 09 Batteries and electromagnetism, 10 Generators, 11 Power systems | [Lighting and Energy](../07-everyday-living-skills/06-lighting-and-energy.md), [Household Electrical Safety](../07-everyday-living-skills/08-household-electrical-safety.md) |
| Throughout | The "people" section of the roadmap | 12 From technology to industry | [Education and Passing On Knowledge](../07-everyday-living-skills/12-education-and-knowledge-preservation.md), [Bookkeeping, Trade and Division of Labour](../07-everyday-living-skills/13-record-keeping-trade-and-division-of-labour.md) |

```
How the work is divided:
- Part 05: small-scale, hand metallurgy (bloomery iron, forging, small castings,
  fitting)
  → this part does not repeat it; it only explains how to scale it up
- Part 09: principles, formulas, the big picture (why boilers are dangerous,
  how generators work)
  → this part does not repeat the derivations; it only gives design
    calculations and construction steps
- Part 08: basic science and measurement
  → every calculation in this part uses the units rebuilt in part 08
- This part: how to take a technology from "we can make one" to
  "we can keep producing it"

Note: part 09 puts "basic chemical industry" before "power"; this part puts
chemicals after steam.
The two do not contradict each other: lime, glass and small amounts of acid and
alkali can be made in stage 1 (part 07); a chemical industry on a real scale
(sulphuric acid and soda ash in batches) has to wait until there is coal, iron
and power.
```

---

## 7. Shortcuts you can copy and steps you cannot skip

Part 09 already lists the general [shortcuts](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md#5-shortcuts-you-can-take); here are only the ones directly relevant to this part:

```
✓ Shortcuts you can copy:
1. Copy mature designs directly: the overshot water wheel, the steam engine
   with a separate condenser, the self-excited generator, standard screw
   threads — no need to grope from the most primitive version
2. Electricity before steam: with salvaged copper wire, magnets or car
   alternators, let the water wheel drive a generator directly; do not wait
   for the steam engine
3. Hot blast: invented only in 1828, but the principle is simple (preheat the
   blast); it can be used from the very first blast furnace and saves a great
   deal of fuel
4. Skip the Leblanc process: it produces large amounts of toxic waste gas and
   waste solids; where possible go straight to the ammonia-soda process
   (but the ammonia-soda process is demanding on equipment; see chapter 08)
5. Unify standards from the start: screw threads, units, drawing conventions —
   avoid the decades of every-works-its-own chaos of history
6. Safety knowledge: boilers need safety valves and hydrostatic tests; coal
   mines need ventilation and firedamp checks — historically these were bought
   with thousands upon thousands of lives; we use them directly

✗ Steps you cannot skip:
1. Precision: without surface plates there is no good lathe; without a good
   lathe you cannot bore a cylinder
2. Materials: boiler plate must be reliable wrought iron or steel plate;
   cast iron must not be used for a pressurised boiler shell
3. Skilled workers: even after understanding this book, you have to do it
   dozens of times with your own hands before you do it well
4. Scale: blast furnaces, coal pits and chemical works all have a "minimum
   economic scale"; too small does not pay
5. The first turn of the loop: the first machine can only be built by hand
   and with water power
```

```
⚠️ Traps of salvaged materials:
- Steel tanks and pipes of unknown origin must not be used directly as boilers:
  they may be thinned by corrosion, cracked, or of unknown material.
  They must be hydrostatically tested, and used derated as in chapter 06
- Salvaged electric wire may have aged, cracked insulation; inspect it before use
- Salvaged large capacitors and transformers may hold residual charge or
  contain toxic insulating oil
```

---

## 8. The most common reasons for failure

In history and in small-scale attempts, industrialisation seldom fails because people "did not understand the principles"; much more often it is one of these:

### 8.1 Reasons for failure and remedies

| # | Reason for failure | What it looks like | Remedy |
|---|---------|------|------|
| 1 | **Too many people taken away, not enough food** | The community goes hungry before industry gets anywhere | Decide numbers from the worked example in section 3; improve farming first |
| 2 | **Fuel runs out** | Forests cut bare; ironmaking and brickmaking stop; no firewood even for cooking | Rotational woodland; look for coal early; efficient furnaces; water power instead of fuel |
| 3 | **Only one person knows a skill** | He dies, falls ill or leaves, and the whole trade stops | At least 2-3 people for every skill; written operating rules; apprenticeship |
| 4 | **Skipping levels** | Trying to build a steam engine without a lathe, a grid without copper wire | Go stage by stage; reach each stage's "graduation standard" before moving up |
| 5 | **Not enough precision** | Cylinders leak steam, bearings run hot, parts will not fit | Make surface plates and gauges first; raise precision one level at a time |
| 6 | **Serious accidents** | A boiler explodes or a pit roof falls, and the most experienced people are lost | Enforce safety rules strictly; key people never enter danger areas together |
| 7 | **Scale too small** | The blast furnace starts and stops, is dried out again every time, and its iron costs more than salvaged iron | Pool resources into one that can run continuously; cooperate between communities |
| 8 | **No standards** | Every machine has different screws; when one breaks the whole machine is scrapped | Unify threads and units from the first bolt |
| 9 | **No records** | The same mistake is made ten times; when the old hands go, their experience goes with them | Write down every heat, every machine, every accident |
| 10 | **Building but not maintaining** | New machines are built and two years later all are broken, with nobody able to repair them | Maintenance and spare parts matter as much as building; a regular overhaul system |
| 11 | **Transport cannot keep up** | Coal and ore cannot get in, products cannot get out | Choose sites near waterways; build roads and boats along with the factories |
| 12 | **Pollution and disease** | Waste water fouls the water supply, smoke and dust damage lungs, workers fall ill | Factories downstream of water sources and downwind of homes; protection and working-hour rules |
| 13 | **Social conflict** | Forced labour, unfair distribution, fights over resources | Open rules and accounts; voluntary work; see chapter 12 |

### 8.2 Worked example: why "too small does not pay"

```
A small blast furnace must be dried out before every campaign, using about
5 t of charcoal or coke (just to heat the furnace)

Case A: blown out after 3 days, about 3 t of pig iron made
  Drying-out fuel per t of iron: 5 ÷ 3 ≈ 1.7 t
  plus the normal smelting fuel, and the lining has to be repaired again and again

Case B: in blast continuously for 100 days, about 200 t of pig iron made
  Drying-out fuel per t of iron: 5 ÷ 200 = 0.025 t, almost negligible

→ The same furnace, run on and off, can cost more than twice as much fuel per t
  of iron
→ Continuous production needs: a steady supply of ore, coke and limestone;
  enough people for three shifts; demand that can use that much iron
→ This is why the blast-furnace stage needs a community of several thousand
  or several communities working together
```

### 8.3 What to do after a failure

```
1. Save people first: treat the injured first; call 120 or take them to a doctor
2. Protect the scene and record: when, who was there, what was done, what was seen
3. Find the cause: material? operation? design? inspection? Do not rush to blame
   people
4. Write down the lesson, change the rules, tell everyone concerned
5. Step back: if it came from skipping a level, go back to the previous stage
   and make the foundations firm
```

---

## 9. What to do in the first year

Suppose the community has got through the survival period, food is stable, and it has decided to begin industrialising. The most important things to do in the first year:

```
Months 1-3: survey and planning
  - [ ] Count the people and their skills (a skills register)
  - [ ] Count the salvageable metal, tools, machine parts and books in the ruins
  - [ ] Survey: fall and flow of the rivers, forests, iron ore, coal, limestone,
        clay
  - [ ] Settle the community's standards of length and mass, and make copies

Months 4-6: lay the foundations
  - [ ] Choose the site of the water wheel and start building the channel and
        weir (work in the low-water season)
  - [ ] Draw up a woodland rotation plan and start burning charcoal
  - [ ] Make the smithy and carpenter's shop formally full-time, each with
        2 or more apprentices
  - [ ] Open evening classes in reading, writing and arithmetic

Months 7-12: the first water wheel
  - [ ] Finish the wheel, the drive shaft and the wooden gears; drive milling
        first (it saves a great deal of labour at once)
  - [ ] Add blowing and a tilt hammer
  - [ ] Start making the three lapped surface plates (in preparation for stage 2)
  - [ ] Set up a record system: each day's work, output and accidents

End-of-year check:
  - [ ] How many days did the wheel run? How many times did it stop? Why?
  - [ ] How much labour was saved? What did those people go on to do?
  - [ ] Will next year's food feed a few more full-time craftsmen?
```

---

## 10. Checklists

### 10.1 Checklist for planners

- [ ] Have read this chapter and the [Technology Rebuilding Roadmap](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md)
- [ ] Know which stage the community is in now, and what the next stage's "graduation standard" is
- [ ] Have worked out how many full-time workers the food can feed
- [ ] Every key skill is known by at least 2-3 people
- [ ] Unified units, screw threads and drawing conventions have been settled
- [ ] Every dangerous trade has written safety rules and someone responsible for checking them
- [ ] There are first-aiders and the means to treat burns and injuries
- [ ] Factories, coal pits and chemical workshops are built downstream of water sources and downwind of homes
- [ ] All technical documents exist in at least two copies, kept in separate places

### 10.2 Before entering each new stage

- [ ] All graduation standards of the previous stage have been met
- [ ] The people the new stage needs have been found, and the food can feed them
- [ ] The main dangers of the new stage have been read, and protective equipment is ready
- [ ] The materials and fuel the new stage needs have a steady source
- [ ] If it fails you can step back without dragging the whole community down

---

## Related chapters

- ⏭️ [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md) - stage 1, the main power before steam
- ⏭️ [From Technology to Industry](../../../docs/11-工业革命重建/12-从技术到工业.md) - planners are advised to read it next
- 🔗 [Technology Rebuilding Roadmap](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md) - the technology tree of the whole handbook; this part expands its stages 2-5
- 🔗 [Thermodynamics and Engines](../09-advanced-science-and-engineering/03-thermodynamics-and-engines.md) - principles of steam engines, water power and wind power
- 🔗 [Electrical Engineering and Electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) - principles of generation, transmission and the telegraph
- 🔗 [Engineering Mechanics and Materials](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md) - strength of materials, machine elements
- 🔗 [Metallurgy](../05-metallurgy/README.md) - small-scale ironmaking, forging, casting, fitting
- 🔗 [Firewood and Woodland Management](../04-farming-and-animal-husbandry/09-firewood-and-woodland-management.md) - fuel is the first bottleneck
- 🔗 [Rebuilding Measurement Standards](../08-basic-science/09-rebuilding-measurement-standards.md) - industry begins with unified units
- 🔗 [Long-term Collapse Survival - Rebuilding the community](../03-wilderness-survival/06-long-term-collapse-survival.md#rebuilding-the-community) - the community foundations that come before industrialisation

---

**Remember: the industrial revolution is a loop, not a machine. First make the food surplus, then set the water wheel turning, then raise precision level by level, change fuel and add power — each turn is bigger than the last, but the first turn can only be pushed by hand.**
