# Precision Machine Tools and Measurement

> **Steam engines, textile machines and generators all come down in the end to "parts made accurately enough". Machine tools are the machines that make machines — without them, the industrial revolution stays on paper**

## ⚠️ What this chapter is for, and safety

This chapter carries on upwards from [Fitting and Machining](../05-metallurgy/09-bench-work-and-machining.md). That chapter covers hand sawing, filing, drilling, tapping, scraping and the basic operation of a lathe; this chapter covers **how to start from handwork and make, level by level, surface plates, straightedges, lead screws, lathes, boring mills, planers, milling machines and measuring instruments**, so that parts can be made accurately and interchangeably.

```
Be realistic:
- If the ruins yield even one sound lathe, one micrometer and one set of taps
  and dies, that is decades faster than the from-scratch methods of this
  chapter → find, repair and maintain first
- Bootstrapping a metal lathe with a lead screw from nothing presupposes that
  you can already cast iron, forge steel and make hardened cutting tools
  reliably; it takes about 3-5 skilled workers half a year to a year
- A machine shop able to build steam engines (lathes, boring, planing,
  drilling, a full set of gauges), starting from a repair shop of 5-15 people:
  surface plates and lathe about 1-3 years; precision good enough for steam
  engines about 5-10 years (including training skilled workers)
- Precision is climbed one level at a time; each level must use the tools made
  at the level below; you cannot skip
```

### Dangers of the machine shop

- ⚙️ **Being caught in machinery is the machine shop's number one killer**: turning spindles, chucks, belts, line shafts and gears can drag in a cuff, glove, long hair or scarf in an instant, causing a torn-off arm, a scalped head, or death → no gloves, cuffs fastened, long hair tied up under a cap, every gear and belt guarded
- 🛑 **Every machine must be able to stop at once**: in a shop driven by a line shaft, each machine has its own clutch or fast-and-loose pulley; the main power (water wheel, steam engine) must have a main stop whose position everyone knows
- 🔧 Remove chuck keys and driver bars as soon as you have used them; glance before starting
- 👁️ Flying chips and grinding-wheel fragments injure eyes: wear goggles; guard against cast-iron dust and chips too
- 💥 **Grinding wheels and grindstones can burst**: a wheel that is cracked, damp or overspeeded can fly apart when running, and the fragments can go through a board → fit a guard, never exceed the rated speed, stand to one side when starting
- 🏋️ Cast-iron surface plates, lathe beds and cylinders easily weigh several hundred kg: move them with crowbars, rollers, shear legs and chain blocks, with feet kept out from under
- 🩸 Chips are hot and sharp: never wipe them away with your hand; use a hook and brush

For bleeding wounds, see [Basic First Aid - How to stop bleeding](../01-first-aid-and-family-health/00-basic-first-aid.md#stopping-bleeding); for iron chips in the eye, see [Foreign Bodies - Foreign bodies in the eye](../01-first-aid-and-family-health/04-foreign-bodies-and-choking.md#foreign-bodies-in-the-eye). If someone is caught in machinery, loses a limb or bleeds heavily, stop the machine at once, stop the bleeding and call 120.

---

## 1. Why machine tools are "mother machines"

### 1.1 The copying principle: a machine can only make things about as accurate as itself

```
How round and straight a shaft turned on a lathe is depends on how round the
lathe spindle is and how straight its ways are
→ a lathe whose ways are bent by 0.2 mm turns long shafts bent by about 0.2 mm

This is the "copying principle": the parts made inherit the errors of the
machine tool
So the question is: who made the first machine tool, and where did its
precision come from?

The answer: a few methods can produce, "out of nothing", greater precision
than the tools themselves possess:
1. Three pieces worked against each other (surface plates, straightedges):
   errors cancel out in rotation; see section 2
2. Reversal (squares, levels): turn the instrument through 180° and measure
   again; the error shows up doubled
3. Averaging (lead screws, dividing): a long nut engages many threads at once,
   averaging out the error of any single thread
4. Lapping: two parts are rubbed together with abrasive; the high spots are
   worn away first

These four tricks are the root of all precision manufacture. None of them
needs a more accurate tool; they need only time and patience
```

### 1.2 The three pillars of precision

| Pillar | Meaning | What happens without it |
|------|------|-------------|
| Reference | Plane, straight line, right angle, circle, standard length, equal division | You do not know what "accurate" looks like and can only go by feel |
| Rigidity | Machine and work do not deflect or vibrate under load | The tool springs away as soon as it bites, turning tapers, ovals and chatter marks |
| Measurement | Able to read differences of 0.1 mm or 0.01 mm | You do not know when you have got it right, nor when you have got it wrong |

All three are essential. The usual story in history: once good measurement came, people found the machines were not rigid enough; once rigidity was added, they found the references were not accurate enough.

### 1.3 The road travelled in history

```
around 1500    Spring-pole and bow lathes turning wood; hand filing and lapping
around 1750s   Smeaton's cylinder-boring machine: the boring bar overhung at one
               end, following the rough cast bore → bore neither round nor
               straight
1774           Wilkinson's boring mill: bar supported at both ends, passing
               through the cylinder → only then could Watt's steam engine work
around 1797-1800 Maudslay's metal lathe: iron bed, slide rest, lead screw
               → able to cut accurate screw threads
around 1800s   Maudslay's bench micrometer, said to read to about 2-3 μm
1803           Portsmouth block mills: about 40 special-purpose machine tools;
               10 men did the work previously done by 110
1817           Roberts' planing machine: machines instead of files for making
               flat surfaces
around 1818    Early milling machines in American arsenals
1836           Nasmyth's shaping machine
1840s          Whitworth promotes the three-plate scraping method; in 1841
               proposes a unified screw-thread standard (55° form)
1851           Vernier calipers produced in quantity in America; micrometers
               come into general use around 1867
1862           Universal milling machine: can mill gears and twist drills
1864           A 60° thread standard is proposed in America (later developing
               into today's metric and unified threads)
around 1890-1900 Gauge blocks appear; precision enters the micrometre range
```

From Smeaton to Maudslay took only about 50 years, but it presupposed that Britain already had mature cast iron, skilled clockmakers and instrument makers, and enough demand (steam engines, the navy). Knowing the answers we can avoid many detours, but **workers' skill can only come from practice**.

### 1.4 The route through the levels of precision

| Level | Precision reachable (about) | What it relies on | What it can make | Prerequisites |
|------|----------------|--------|-----------|------|
| 0 Handwork | ±0.5 mm | Rule, scriber, file, eye | Farm tools, woodwork, simple ironwork | Forging |
| 1 Fitting + surface plates | ±0.1 mm, flatness 0.02 mm/300 mm | Scraped surface plates, straightedge, square, calipers | Water-wheel gears, pumps, bellows valves | Cast-iron surface plates |
| 2 Lathe | ±0.05 mm | Lathe with slide rest and lead screw, vernier calipers | Shafts, bearings, bolts, piston rods | Level 1 + hardened tools |
| 3 Machine shop | ±0.02 mm | Boring mill, planer, milling machine, micrometer, gauges | Steam engines, interchangeable parts, gears | Level 2 + steady power |
| 4 Precision | ±0.002 mm | Grinding machine, gauge blocks, constant-temperature room, lapping | Precision bearings, gauges, precision generator parts | Level 3 + abrasives, full-time metrology |

```
The overview takes only four numbers, one per stage: about
0.5 / 0.1 / 0.02 / 0.002 mm;
the lathe level (about 0.05 mm) is the intermediate step between 0.1 mm and
0.02 mm
Rule of thumb: each level up improves precision about 3-10 times, and the time
and labour also multiply several times
The steam engine (level 3) is the goal of this part; level 4 is not a necessity
of the first industrial revolution
```

![The ladder of precision levels: handwork about ±0.5 mm, fitting plus surface plates about ±0.1 mm, lathe about ±0.05 mm, machine shop about ±0.02 mm (the goal of this part, able to make steam engines), precision about ±0.002 mm; each level shows what it relies on and what it can make](../../images/precision-levels.svg)

*Figure: each level up improves precision about 3-10 times, and time and labour also multiply several times*

---

## 2. The reference plane: three surface plates worked against each other

### 2.1 Why there must be three

```
Two plates worked against each other: A and B are rubbed together and fit
very well
  but A may be a slightly concave sphere and B a slightly convex sphere of the
  same curvature → neither is flat, yet they fit perfectly

Three plates worked in turn: A-B, B-C, C-A
  If A is concave, B is convex; if B is convex, C is concave; if C is concave,
  A must be convex → contradicting "A is concave"
  The only shape that lets all three pairs fit is a plane

You must also guard against "twist": all three plates could be the same
saddle shape (twisted surface)
  → besides working them square on, also turn the plates through 90° and work
    them along the diagonals
```

![The principle of three surface plates: two plates, one concave and one convex, can fit perfectly; when three are worked in turn, A concave means B convex, B convex means C concave, C concave means A convex — a contradiction, so only a plane lets all three pairs fit; they must also be turned 90° and worked along the diagonals to prevent a saddle shape](../../images/three-plate-method.svg)

*Figure: the curvature is greatly exaggerated; in reality the difference is a few micrometres*

### 2.2 Material and casting of surface plates

| Material | Advantages | Drawbacks |
|------|------|------|
| Grey cast iron (first choice) | Scrapes well, graphite self-lubricates, damps vibration, does not seize easily | Must be cast; new castings have internal stresses and slowly distort |
| Granite, fine-grained slate | Does not rust, not affected by temperature, can be lapped without scraping | Hard to work, brittle, can only be lapped with abrasive |
| Thick plate glass | Available ready-made in the ruins, already quite flat (float glass) | Brittle, not wear-resistant; suitable as an inspection reference, not for working on |

```
Designing a cast-iron surface plate (300 mm × 300 mm as an example):
- Working face about 25-30 mm thick, with a grid of stiffening ribs cast on the
  back, ribs about 50-60 mm deep
  → much stiffer than a solid plate of the same weight, and uses less iron
- Cast three feet on the back (three-point support)
  → three points are always stable and do not rock; four feet will rock, and
    the plate will be twisted
  → put the feet about 2/9 of the side length in from the edges, where
    distortion under its own weight is least
- After casting, remove the runners and risers and rough-plane or rough-file
  the working face

Relieving internal stresses ("ageing"):
- Natural ageing: after roughing out, leave it outdoors in wind and sun for
  half a year to a year, then finish it
- Artificial ageing: heat it in a furnace to about 500-550°C, hold for a few
  hours, and let it cool slowly with the furnace
- Skip this step and a scraped plate will distort by itself within months,
  wasting all the work
```

For casting iron, see [Advanced Casting - Cast iron](../05-metallurgy/07-advanced-casting.md#7-cast-iron).

### 2.3 Roughing: first make the three plates "nearly flat"

```
Without a planer:
1. File the working face roughly flat, checking with a straightedge (even a
   tightly stretched fine line)
2. Rub the three plates in turn on a large stone slab or another plate with
   abrasive (quartz sand, emery) and water
   → removes the file marks and high spots; error falls from about 0.5 mm to
     about 0.05 mm
3. Then go on to scraping

A shortcut when thick glass is available:
- Lay a sheet of fine abrasive paper (or sprinkle fine abrasive) on the glass,
  put the cast-iron plate on it and rub in figures of eight
- The glass itself is already flat to about 0.01-0.02 mm/300 mm, giving a good
  starting point quickly
- Then still work the three plates against each other; the glass is only a
  starting point, not the final reference
```

### 2.4 Scraping steps

For the basic use of the scraper and marking compound, see [Fitting and Machining - Scraping](../05-metallurgy/09-bench-work-and-machining.md#7-scraping-getting-a-high-precision-flat-surface). The complete procedure for three plates is as follows:

```
Preparation:
- Scraper: tool steel about 20-25 mm wide and 3 mm thick, edge hardened and
  ground to a slight curve
  → hone the edge very sharp on an oilstone; resharpen as soon as it dulls
- Marking compound: Prussian blue or red lead mixed with machine oil; if you
  have neither, soot mixed with oil
  → the thinner it is spread, the truer the marking; too thick and it "smears"
    the high spots into patches
- Number the three plates A, B, C and stamp the numbers on their sides

Each round:
1. Use A as the reference and spread compound on it; put B face down on it,
   rub back and forth a few times, lift off
2. Scrape the bright spots (high spots) on B; at the same time scrape the spots
   rubbed bright on A
3. Change to B-C, scrape both
4. Change to C-A, scrape both
5. After each complete round, change the direction of rubbing for the next:
   square on → turned 90° → along the diagonal
   → this step removes twist; many people leave it out

Scraping technique:
- Rough scraping: long strokes of the scraper, each about 10-15 mm, removing
  large high areas
- Fine scraping: each stroke about 5-10 mm, scraping only individual contact
  spots
- Finish scraping: each stroke about 3-5 mm, breaking large contact spots into
  several small ones
- Each pass crosses the direction of the previous pass at about 45°, giving a
  fish-scale or chequerboard pattern
- After scraping, deburr lightly with an oilstone, wipe clean, and rub again
```

### 2.5 Inspection: counting contact spots

```
Lay a 25 mm × 25 mm frame on the surface (cut a square hole in a thin sheet)
and count the contact spots inside it:

| Contact spots per 25 mm × 25 mm | Use |
| 2-5      | Rough scraping, ordinary joint faces |
| 6-10     | Ordinary machine-tool ways, sliding surfaces |
| 10-16    | Precision machine-tool ways |
| 16-20 or more | Standard surface plates, inspection plates |

Counting spots is not enough: the spots must be spread evenly over the whole
plate; a blank corner means that corner is low

Another check: stand a straightedge on the plate and look at the gap against
the light
- A gap you can see light through is about 3 μm or more
- Try slipping thin paper strips or feeler gauges in at different places
```

How accurate, and how long:

```
A skilled worker scraping three 300 mm × 300 mm plates, starting from filed
cast-iron plates:
- To 8-10 spots per 25 mm × 25 mm: about two to four weeks
- Flatness about 0.005-0.01 mm, enough as a reference for machine-tool ways
A beginner may take two or three months the first time, and often has to start
again several times
```

### 2.6 Common failures

| Symptom | Cause | Remedy |
|------|------|------|
| All three plates fit in pairs, but a straightedge shows a gap | All three are the same twisted surface | Add rubbing turned 90° and along the diagonals |
| Many spots in the middle, none along the edges | Pressing on the middle while rubbing, so the middle wears more | Press evenly; keep the stroke under about 1/3 of the plate length |
| Plate goes out of flat a few months after scraping | Not aged; internal stresses released | Age before finish scraping; scrape another round |
| Spots in big patches | Marking compound too thick, or scraping too shallow | Spread compound thinly; break up large spots |
| Deep pits and tool marks | Blunt scraper, too much force | Sharpen often; drive with the wrist, do not lean your body on it |
| Readings differ between morning and afternoon | Uneven temperature, sun on one side | Work indoors in a cool shady place; let the plate reach room temperature before measuring |

---

## 3. Straightedges, squares, levels and dividing

### 3.1 Straightedges

```
With surface plates, making a straightedge is easy:
1. Cast or forge an I-section or ribbed straightedge blank (stiff and light)
   → 500-1000 mm long, scraped face about 30-40 mm wide
   → must be aged, like the surface plates
2. Rub and scrape it on the surface plate (working face down)
3. Or work three straightedges against each other, on the same principle as
   three plates
4. Check: hold two straightedges edge to edge against the light; when no light
   shows through, they are within about 3 μm

Knife-edge straightedge: grind one edge of the straightedge to a narrow knife
edge and check the straightness of work against the light — the most sensitive
```

### 3.2 Squares: the reversal method

```
How:
1. File and scrape a square; scrape both the long and short sides straight on
   the surface plate first
2. Check: lay a straightedge on the surface plate as a fence, set the square
   against it, and scribe a fine line along the long side
3. Turn the square over (through 180°), set it against the same straightedge,
   and scribe another line at the same place
4. If the square is exactly 90°, the two lines coincide;
   if it is slightly off, the two lines open apart, by twice the actual error
5. Scrape the long side until the two lines coincide

Cylindrical square (more accurate and easier to make):
- In one setting on the lathe, turn the outside and the end face of a cylinder
- End face and outside are naturally at right angles (the error depends only on
  the straightness of the lathe's cross-slide)
- Stand it end-down on the surface plate, and the outside is a standard
  vertical line
```

![The reversal test for squares: set the square against a straightedge on the surface plate and scribe a line along the long side; turn it over and scribe another at the same place; the gap between the two lines is twice the error of the square](../../images/square-reversal-test.svg)

*Figure: when the two lines coincide, the square is 90°*

### 3.3 Levels

```
A machine tool must be installed level; use a spirit level:
- Simplest: a long thin glass tube of alcohol or water, leaving one bubble,
  sealed at both ends
- A sensitive level: the glass tube must be bent very slightly into an arc
  (or its inside ground to an arc); the larger the radius of the arc, the more
  sensitive; with a radius of about 20 m, a bubble movement of 2 mm is about
  0.1 mm of tilt per metre
- Calibrate by reversal: read it at one place, turn it through 180° on the
  spot and read again; the average of the two readings is the true zero
```

Without a glass tube, use a U-shaped water tube (communicating vessels) or look at the water surface in a long trough full of water; see [Measures and Scientific Method - Finding the level](../08-basic-science/00-measurement-and-scientific-method.md#42-finding-the-level).

### 3.4 Dividing: dividing a circle into equal parts

Gears, index plates and scales all need a circle divided accurately into N parts.

```
Geometric method (starting point):
- Compasses divide a circumference exactly into 6 (the radius steps round
  exactly 6 times); halving gives 12, 24, 48 ...
- Dividing into 360: first divide into 6, then by trial (step round with the
  compasses, adjust slightly when it does not close, correct again and again)
  → the error of each step accumulates and is magnified in the trial, which
    actually makes it easy to find and correct

Large-disc method (recommended):
- Make a wooden or cast-iron disc about 1 m across and scribe dividing lines or
  drill holes round its edge
  → the larger the circle, the smaller the angular error from the same
    scribing error
- Use it as a "master index plate" to divide small work through a worm or
  index pins

Worm dividing head (the key tool of level 3):
- A 40-tooth worm wheel with a single-start worm: 40 turns of the handle turn
  the work once
- To divide into N teeth: turn the handle 40/N turns each time
  Example: 30 teeth → 40/30 = 1 1/3 turns → with an 18-hole circle, turn one
  full turn plus 6 holes each time
- Part of the pitch error of the worm wheel itself is averaged out by the
  several teeth the worm engages at once;
  first cut the worm wheel roughly using the large disc, then lap worm wheel
  and worm together with abrasive to reduce the error further
```

![Worm dividing head: a 40-tooth worm wheel with a single-start worm; 40 turns of the handle turn the work once; for 30 teeth turn 1 1/3 turns each time, using an 18-hole circle: one full turn plus 6 holes](../../images/worm-dividing-head.svg)

*Figure: for N teeth turn 40/N turns each time; the fraction of a turn is made up with holes on the hole circle*

### 3.5 Checklist for this section

- [ ] At least three numbered surface plates, aged and scraped to 8 or more spots per 25 mm × 25 mm
- [ ] One surface plate used only for inspection — nothing worked or stored on it
- [ ] A straightedge and a square (or cylindrical square), checked by reversal
- [ ] A level, its zero calibrated by reversal
- [ ] When not in use, surface plates and gauges are oiled, covered and kept somewhere with a steady temperature

---

## 4. Bootstrapping the lathe

[Fitting and Machining - The lathe](../05-metallurgy/09-bench-work-and-machining.md#9-the-lathe) has already introduced the parts of a lathe, the cutting-speed formula and tool angles, and the [spring-pole lathe](../05-metallurgy/09-bench-work-and-machining.md#94-with-no-ready-made-lathe-the-pole-lathe) is the simplest starting point. Here we cover how to build up generation by generation.

### 4.1 Three generations of lathe

| Generation | Construction | Power | What it can turn | Precision (about) |
|----|------|------|---------|---------|
| First: spring-pole/bow lathe | Wooden frame, two centres, hand-held tool | Foot, reciprocating rotation | Wood, bone, brass, lead | ±0.5 mm |
| Second: treadle crank lathe | Wooden or iron bed, crank and flywheel, hand-held tool on a rest | Foot, continuous one-way rotation | Wood, brass, small iron parts | ±0.2 mm |
| Third: metal lathe | Cast-iron bed, scraped ways, slide rest, lead screw | Line-shaft belt (water wheel, steam engine) | Iron and steel parts, threads, cylinder piston rods | ±0.02-0.05 mm |

```
Second to third generation is the biggest leap: the key is the "slide rest"
- Hand-held tool: precision depends on the steadiness of the hand; cuts are
  very shallow, and turning iron and steel is very hard work
- Slide rest: the tool is clamped in the rest, the rest runs along the ways,
  and the hand only turns the screw or handle
  → depth of cut and straightness of feed are ensured by the machine, and the
    worker can turn long shafts that are straight and round
```

### 4.2 The treadle crank lathe

```
Construction:
- Bed: two hardwood beams (about 100 mm × 150 mm, about 1.5 m long) with a gap
  between, clamped with iron bolts
- Flywheel: cast iron or stone, about 600-900 mm across, about 20-40 kg,
  mounted under the bed
- Crank + connecting rod + treadle: the foot keeps the flywheel turning
  continuously
- Several belt grooves of different diameters on the flywheel rim, matching a
  cone pulley on the spindle, to change speed
- Spindle: forged steel, running in two bronze bearing shells; threaded or
  taper-bored at the front for a chuck or driver plate
- Tailstock: slides along the bed and locks; the centre can be moved in and out

Human power: about 75-100 W continuous from the foot; can turn mild steel
  under 50 mm across with a cut of about 0.5 mm
Speed: flywheel about 60-100 r/min, stepped up by the belt to about
  200-600 r/min at the spindle
```

### 4.3 How to make the main parts of a metal lathe

```
Bed:
- Cast iron, I- or box-section, about 1.5-2 m long
- Ways: one inverted V (guiding) + one flat way (supporting), or two flat ways
  with side clamping plates
- Plane or file the way surfaces first, then scrape them using surface plate
  and straightedge as references, to 8-12 spots per 25 mm × 25 mm
- The straightness of the bed decides the taper of long shafts turned on it:
  a 1.5 m bed must be scraped to within about 0.02-0.03 mm
- Installation: on a solid foundation, levelled with a spirit level, fixed
  with foundation bolts
  → if the bed is twisted, the straightest ways are wasted

Spindle and bearings:
- Spindle: forged steel, roughed out on an old lathe, then finish-turned or
  lapped at the journals
- Bearings: cast bronze shells, split, adjustable
  → for a 40 mm spindle, the running clearance is about 0.02-0.04 mm
  → too loose: work comes out out-of-round, with chatter marks; too tight:
    heats up and seizes
- Lap the bores of the bearing shells to fit using the spindle itself (or a
  lapping bar of the same size) with abrasive
- Lubrication: drip-feed oil cups, filled every shift; if it gets too hot to
  touch, stop and check

Slide rest (carriage):
- The saddle runs lengthwise along the bed ways; on it the cross-slide runs
  across, and on that the top slide
- Scrape every sliding surface, and adjust the clearance with gib strips
- Both cross and longitudinal motions are worked by small screws, with
  graduated handwheels
  → a screw of 4 mm pitch with a handwheel of 100 divisions gives 0.04 mm per
    division (0.08 mm cut on the diameter)

Tailstock: scraped to fit the bed ways; the centre must be at the same height
  as the spindle centre
  → check: bring the two centres point to point and look with a magnifying
    glass; then turn a long test bar and measure its diameter at both ends
```

### 4.4 Bootstrapping the lead screw: where the first true thread comes from

The lead screw is the soul of the lathe: it decides whether the threads it cuts are accurate, and whether its graduations are accurate. Historically Maudslay spent about ten years repeatedly improving his lead screws.

```
Method 1: winding a paper triangle (the most primitive)
1. Cut a right-angled triangle of paper: one side about the right angle equal
   to the circumference of the rod, the other equal to the pitch
   → for several turns: base = circumference × turns, height = pitch × turns
2. Wrap the paper round the rod, and the hypotenuse draws a helix
3. Cut a groove along the line with a saw and a triangular file, then deepen
   and shape it step by step
→ precision is very low (pitch error can reach about 0.1-0.5 mm/100 mm), but
  you get your first screw

Method 2: the inclined-knife self-feed method
1. A lathe (or hand cranking) turns a rod of soft material (brass, hardwood)
2. A knife edge is set at the helix angle and pressed against the rod
3. The slant of the knife pushes the tool carrier (or the rod) forward by
   itself, cutting a thread
   Pitch p = π × d × tanα (d is the rod diameter, α the angle of the knife
   edge from the perpendicular)
   Example: d = 30 mm, p = 4 mm wanted → tanα = 4 ÷ (3.14 × 30) ≈ 0.042,
   α ≈ 2.4°
→ the pitch is fairly even; suitable for the first "master lead screw"

Method 3: cutting new lead screws with old ones, improving each generation
(the core)
1. Mount the first rough lead screw on the lathe and cut a second
2. Average errors with a long nut: make a cast-iron or bronze nut about 5-10
   times the pitch long, split lengthwise into two halves that can be
   tightened, with oil and fine abrasive inside
3. Run the nut back and forth along the screw several hundred times,
   tightening it and turning it end for end now and then
   → the nut engages many threads at once; locally oversized threads are worn
     down and the error is averaged
4. Use the lapped screw to cut the next, each generation more accurate
5. Measure the cumulative error of each generation (below)

Measuring cumulative pitch error:
- Measure the total length of N turns on the screw and compare it with a
  standard rule
  Example: 25 turns × 4 mm = 100 mm; measured 100.12 mm → 0.12 mm long per
  100 mm
- An even excess or shortfall can be compensated with change gears, or with a
  "correction bar" that turns the nut slightly
- Local errors, sometimes long, sometimes short: can only be lapped further or
  remade
```

![How to make the first screw thread: in the paper-triangle method a right-angled paper triangle is wound round the rod to draw a helix, which is then grooved; in the inclined-knife self-feed method a knife edge set at an angle presses on a turning rod of soft material, pitch p = π × d × tanα](../../images/first-screw-thread.svg)

*Figure: the first thread is crude; after that, new lead screws are cut with old ones and lapped with long nuts, each generation more accurate*

```
Targets (about):
- First generation: cumulative pitch error about 0.2 mm/300 mm; can cut
  ordinary bolts
- After two or three generations of lapping: about 0.03-0.05 mm/300 mm; can do
  everything except the screws of measuring instruments
- Short precision screw for a micrometer: only 25 mm long, lapped separately
  to within about 0.003 mm
```

### 4.5 Cutting threads with the lead screw and change gears

```
Principle: for each turn of the spindle, the lead screw moves the carriage by
one "work pitch"
Work pitch = lead-screw pitch × (driver teeth ÷ driven teeth)
(the driver is on the spindle side, the driven gear on the lead-screw side;
an idler between them does not affect the ratio)

Example: lead screw pitch 4 mm, to cut a 1.5 mm pitch:
  1.5 ÷ 4 = 3/8 = 30/80 → 30 teeth on the spindle side, 80 on the lead screw

A set of change gears (for a 4 mm lead screw): 20, 25, 30, 35, 40, 50, 60,
80 teeth
| Work pitch | Ratio | Driver/driven |
| 1.0 mm  | 1/4  | 20/80 |
| 1.25 mm | 5/16 | 25/80 |
| 1.5 mm  | 3/8  | 30/80 |
| 1.75 mm | 7/16 | 35/80 |
| 2.0 mm  | 1/2  | 40/80 |
| 2.5 mm  | 5/8  | 50/80 |
| 3.0 mm  | 3/4  | 60/80 |

Key points of operation:
1. Run slowly (turn the spindle by hand or use the lowest speed); grind the tool
   to the same angle as the thread form (60° for metric)
2. Set the tool point at centre height, and square it to the work with a
   thread gauge
3. Cut about 0.1-0.2 mm deep each pass, the last few passes 0.02-0.05 mm
4. Once the half-nut is engaged, do not open it to withdraw (when there is no
   thread-dial indicator); reverse the spindle to run back
5. Try a nut or thread ring gauge on it until the fit is right
6. Lubricate with lard or rapeseed oil when threading steel; cut cast iron dry
```

### 4.6 Standard threads: settle them first, uniform across the community

```
The lesson of history: before Whitworth, every works in Britain had different
threads; a lost bolt had to be made to match the original, and repairing
machines was very slow. A unified thread is the first step to
interchangeability.

The recommendation is to adopt today's metric coarse thread (60° form)
directly, because:
- Most bolts, nuts, taps and dies in the ruins use it, and can serve directly
  as standard parts and patterns
- The form is simple and regular: thread angle 60°, thread depth about
  0.61 × pitch

Common sizes (nominal diameter × pitch):
  M6 × 1.0    M8 × 1.25    M10 × 1.5    M12 × 1.75
  M16 × 2.0   M20 × 2.5    M24 × 3.0
→ make only three or four of them in the first batch (e.g. M8, M12, M16, M20);
  enough is enough

Standards to make:
- For each size, a pair of thread plug gauges (for internal threads) and ring
  gauges (for external threads), one go and one no-go each
- A change-gear table posted by the lathe
- A set of hardened taps and dies as working tools
```

For the mechanics of threads and fasteners, see [Engineering Mechanics and Materials - Threads and fasteners](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#116-threads-and-fasteners); for the principle of unifying sizes within a community, see [Fitting and Machining - A unified thread standard](../05-metallurgy/09-bench-work-and-machining.md#63-standardise-your-threads).

### 4.7 Tool material decides how fast a lathe can work

| Tool material | Source | Cutting speed on mild steel (about) | Notes |
|---------|------|------------------|------|
| Carbon tool steel | Your own high-carbon steel, hardened and tempered at low temperature | 5-10 m/min | Tempers soft at about 200-250°C; must be run slowly with coolant |
| High-speed steel | Salvaged from the ruins (lathe tools, drills, saw blades) | 20-30 m/min | Does not soften even red hot; extremely precious — keep it even when ground short |
| Cemented carbide | Salvaged inserts | 80-150 m/min | Needs a very rigid machine, or the edge chips |

```
Example: turning 50 mm mild steel with carbon tool steel at 8 m/min
  Speed = 1000 × 8 ÷ (3.14 × 50) ≈ 50 r/min
  → about three times slower than with high-speed steel. This is how workshops
    of the early 19th century worked

Coolant: soapy water or oil-and-water when turning steel, dripped on the tool
point; cast iron is turned dry
```

For heat treatment of tool steel, see [Metalworking Techniques - Tempering](../05-metallurgy/04-metalworking.md#3-tempering); for where crucible steel and other tool steels come from, see [Scaling Up Iron and Steel](04-scaling-up-iron-and-steel.md).

### 4.8 Lathe trials and inspection

```
Once a new lathe is installed, check in turn:
1. Bed level (lengthwise and across), with a spirit level
2. Spindle radial run-out: grip a ground test bar, turn the spindle by hand and
   measure with a dial indicator; should be less than about 0.01-0.02 mm
3. Turn a test bar about 300 mm long (without the tailstock centre) and measure
   the diameter at both ends
   → the difference is taper, coming from the spindle axis not being parallel
     to the ways
4. Face an end and check it with a straightedge: it should be very slightly
   concave (low in the middle), never convex
5. Cut a thread, measure the length of N threads, and check the pitch error
6. Cut at full load for 1 hour and feel the spindle bearings: if too hot to
   touch (above about 60°C), adjust
```

---

## 5. The boring mill: key to the steam-engine cylinder

### 5.1 Why Watt needed Wilkinson

```
A steam-engine cylinder must fit its piston; if steam leaks, there is no power
- Smeaton's cylinder-boring machine: the cutter head was on a long bar overhung
  at one end; the bar sagged under its own weight and followed the rough cast
  bore → the bore was neither round nor straight, errors reaching about 10 mm
- Wilkinson's boring mill (1774): the boring bar was a thick solid iron bar
  supported in bearings at both ends, passing through the fixed cylinder, with
  the cutter head moving along the bar → the straightness of the bore was set
  by the bar, unaffected by the rough bore
- Watt said that a cylinder about 1.27 m across was out by "not more than the
  thickness of a worn shilling" (about 1 mm)
  → very coarse by today's standards, but enough for a low-pressure engine
    sealed with hemp and grease packing
```

### 5.2 Work it out: why support at both ends matters so much

```
Steel boring bar d = 120 mm, span between supports L = 1.5 m
Second moment of area I = π × d⁴ ÷ 64 ≈ 1.0 × 10⁻⁵ m⁴; for steel E ≈ 200 GPa

Cutting force: specific cutting force of cast iron about 1100 N/mm²
  Depth of cut 2 mm × feed 0.4 mm per turn = 0.8 mm² → F ≈ 900 N

Supported at both ends, load in the middle: deflection = F × L³ ÷ (48 × E × I)
  = 900 × 3.4 ÷ (48 × 2.0 × 10⁶) ≈ 0.03 mm
Overhung at one end (cantilever): deflection = F × L³ ÷ (3 × E × I) ≈ 0.5 mm,
  16 times as much
  Add the sag under its own weight, and an overhung bar simply cannot bore
  accurately

Conclusion: the bar must be thick (about 1/3-1/2 of the bore), short, and
supported at both ends
```

For beam deflection and sections, see [Engineering Mechanics and Materials - Bending of beams](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#5-bending-of-beams).

### 5.3 Construction of the boring mill

```
- Boring bar: a solid forged-steel or cast-iron bar, turned straight, with a
  keyway or helical groove cut along it
- End bearings: fixed on a solid stone foundation or cast-iron base, aligned
  with the cylinder axis
- Cutter head: a cast-iron disc on the bar with 2-4 tools round its edge;
  slides along the keyway and turns with the bar
- Feed: a fine screw down the centre of the bar (or a rack outside it); each
  turn of the bar advances the head about 0.3-0.5 mm
- Cylinder: fixed to the base with wedges and clamps; does not turn
- Power: water wheel or steam engine, geared well down

```

![Wilkinson-type boring mill: a thick solid boring bar supported in bearings at both ends passes through the cylinder, which is fixed to the base with wedges and clamps; the cutter head turns with the bar and feeds along it, about 0.3-0.5 mm per turn](../../images/cylinder-boring-mill.svg)

*Figure: supported at both ends, the bar deflects only about 1/16 as much as a cantilever*

### 5.4 Worked example: boring a cylinder of 300 mm bore

```
Conditions: grey cast-iron cylinder, bore 300 mm, length 600 mm; carbon tool
steel tools
Take a cutting speed of 8 m/min
  Speed = 1000 × 8 ÷ (3.14 × 300) ≈ 8.5 r/min

Feed 0.4 mm per turn, boring 600 mm long:
  Turns = 600 ÷ 0.4 = 1500 → 1500 ÷ 8.5 ≈ 176 minutes, about 3 hours a cut
  2-3 roughing cuts + 1 finishing cut → about a day to a day and a half

Power:
  Each tool F ≈ 900 N, speed 8 m/min ≈ 0.13 m/s → about 120 W
  Two tools cutting at once → about 0.25 kW; allowing for transmission losses,
  provide 0.5-1 kW
  → a small water wheel can drive it
```

For water-wheel power and transmission, see [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md).

### 5.5 Operating steps

```
1. Age the cylinder casting first, and check it for sand holes and blowholes
   (tap it and listen: defects sound dull)
2. Set up: mark the centre at each end of the bore and adjust the wedges so the
   bar is roughly concentric with the bore at both ends
   → if the rough bore is far off centre, take more off one side first, so the
     last cut removes metal all round
3. Rough boring: cut 2-3 mm deep, feed 0.4-0.5 mm per turn
4. Stop and let the cylinder cool to room temperature (cutting warms and
   expands it; uneven heat bores a taper)
5. Finish boring: cut about 0.2-0.3 mm deep, feed 0.2-0.3 mm per turn, freshly
   ground tools
6. During the finishing cut do not stop or change tools; take it all in one pass
   → stopping halfway leaves a step in the bore
7. Measure (below); if needed take one more very light finishing cut
8. Finally a lap of cork or lead blocks, coated with fine abrasive and oil, can
   be worked back and forth to remove the tool marks
```

### 5.6 Inspecting the cylinder

```
- With inside calipers or a bore gauge with a probe, measure each section in
  four directions: 0°, 45°, 90°, 135°
  → the difference between largest and smallest is the out-of-roundness
- Measure at three sections — the mouth, the middle and the bottom; the
  difference is the taper
- Low-pressure atmospheric engine (Newcomen type): within about 1 mm is enough
  (sealed by packing)
  → a bore of about 300 mm with an error under 1 mm is the pass mark for the
    stage of "able to build steam engines"
- High-pressure engine with piston rings: roundness and taper within about
  0.05-0.1 mm
- No sand holes allowed in the bore; an occasional small one can be drilled,
  tapped, plugged with cast iron and bored flush
```

For the design dimensions of the cylinder, the piston and the packing, see [Steam Engine Principles and Construction](05-steam-engine-principles-and-construction.md); for casting large pieces, see [Scaling Up Iron and Steel](04-scaling-up-iron-and-steel.md).

### 5.7 Horizontal boring machines, and boring on the lathe

```
Small bores (under about 100 mm) do not need a special boring machine:
- The work is held in the lathe chuck or on the faceplate and turns, and the
  boring bar is clamped in the tool post and traverses
- Or the bar is held between centres and the work is clamped to the saddle and
  traverses (the lathe turned into a boring machine)
Larger workshops later developed the horizontal boring machine: the bar turns
and the table moves the work lengthwise and across; it can bore bearing holes
in machine frames
```

---

## 6. Planers, milling machines, drills and grinders

### 6.1 The planer: machines instead of files for flat surfaces

```
Why it matters: lathe beds, ways, steam-engine slide-valve faces and frame joint
faces are all large flat surfaces
Making a 1 m way with file and scraper takes weeks; a planer can plane it to
about ±0.05 mm in a few hours, ready for scraping

Planing machine (double-housing planer):
- The work is clamped on the table, which moves back and forth on the bed ways
- The tool is in a tool box on the cross-rail and does not move along; at the
  end of each stroke the tool box moves a small step across (the feed)
- On the return stroke the tool would be dragged by the work, so the tool box
  has a "clapper box": the tool lifts automatically on the return
- Drive: rack and pinion, or a long screw, reversed by belts

Shaping machine (for small pieces):
- The work stays still; the tool is on a reciprocating "ram"
- The ram is driven by a slotted-lever mechanism: slow on the cutting stroke,
  fast on the return, ratio about 1.5-2
- Stroke about 300-600 mm; suited to small machine parts, keyways and dovetails

Cutting data (carbon tool steel tools, cast iron):
- Cutting speed about 6-10 m/min, depth 1-3 mm, cross feed 0.3-1 mm per stroke
- Planing a 1 m × 0.3 m face with a cross feed of 0.5 mm → about 600 strokes,
  about 1.5-3 hours
```

![The motions of the planing machine and the shaping machine compared: in the planer the table carries the work back and forth while the tool box stays put and feeds across at each stroke; in the shaper the work stays still and the tool moves with the ram, slow on the cutting stroke and fast on the return](../../images/planer-vs-shaper.svg)

*Figure: use the planer for large flat surfaces, the shaper for small parts and keyways*

```
Bootstrapping order: the bed ways of the first planer have to be scraped by hand
→ with it, plane the bed blanks of the second planer and of the lathe, then
  scrape and finish them
→ the planer makes flat surfaces, the lathe makes round ones; these two are the
  foundation of the shop
```

### 6.2 The milling machine: gears, keyways and polygons

```
Principle: a many-toothed cutter turns, the work moves slowly past on the
table, and each tooth takes off a small chip
Advantages: makes shapes the planer cannot — gears, splines, grooves, hexagon
heads; many teeth cutting at once, so it is productive

The earliest milling machines were simple:
- A cutter arbor mounted on a lathe spindle (or in its own bearings)
- A table that moves lengthwise, across and up and down, fed by hand screws
- Add a dividing head (see 3.4) and it can cut gears

Making milling cutters (the hardest step):
1. Forge tool steel into a disc and turn its outline
2. Divide the teeth with the dividing head; file or plane the tooth spaces
3. The backs of the teeth must be relieved (backed off), or they only rub and
   do not cut
4. Harden, temper, and touch up the edges on an oilstone
→ at first a single-point "fly cutter" (a lathe tool turning in a holder) can
  stand in for a many-toothed cutter; slow, but easy to make, and quite good
  enough for cutting gears

Milling gears (tooth size given by module m):
- Pitch diameter = m × number of teeth; outside diameter = m × (teeth + 2)
  Example: m = 3 mm, 30 teeth → pitch diameter 90 mm, blank diameter 96 mm
- Whole depth about 2.25 × m = 6.75 mm
- Each module needs a set of form cutters (by ranges of tooth numbers); in the
  first batch make only the one or two most used modules
```

For the basic principles of gears, see [Engineering Mechanics and Materials - Gears](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#112-gears); for early wooden gears and lantern pinions, see [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md).

### 6.3 Drilling machines

```
Pillar drill (bench drill, upright drill):
- Column + spindle + handwheel or lever feed + table
- Spindle belt-driven, speed changed by cone pulleys; the cast-iron column,
  table and base must be stiff, or holes go askew
- The spindle must be square to the table: check with a square and a dial
  indicator

Drills:
- Start with flat drills (forged flat, two edges ground): easy to make, clear
  chips poorly, holes not very true
- Twist drills need milled helical flutes, which need a milling machine and
  dividing head — a level-3 product
- Salvaged twist drills are extremely precious; keep them even when ground short

Accurate holes: drill a little undersize first (leave about 0.2-0.5 mm), then
ream to size
  → the reamer itself is turned on the lathe and finished on a grinder or
    oilstone; it is part of the gauge system

Radial drill: the spindle is on a long arm that swings, for drilling many holes
in large pieces (frames, boiler plates) without moving the work
```

### 6.4 Grinding machines and lapping

```
Hardened parts (gauges, journals, tools) cannot be turned, only ground:
- Natural sandstone grindstones: about 0.6-1.5 m across, the lower part running
  in water, low surface speed (about 3-5 m/s)
- Home-made vitrified wheels: corundum or quartz sand + clay + feldspar, pressed
  to shape and fired in a kiln
  → surface speed no more than about 15 m/s; ring-test before use; at the first
    start, run it empty for a few minutes with everyone behind a screen
- Cylindrical grinding: mount a small high-speed wheel on the lathe in place of
  the tool (a tool-post grinder), with the work turning slowly
- Lapping: not a turning wheel but a cast-iron or copper lap, with fine abrasive
  and oil, worked back and forth by hand or machine
  → gauge blocks, micrometer screws and measuring faces all depend on lapping,
    which can reach about 0.001-0.002 mm

Grading abrasives: sort by washing in water — the more slowly a grain settles,
the finer it is; keep coarse and fine abrasives strictly apart; one coarse grain
mixed into a fine lap will scratch the whole workpiece
```

For the safety checks of grinding wheels, see [Fitting and Machining - Grinding](../05-metallurgy/09-bench-work-and-machining.md#8-grinding).

### 6.5 Difficulty and risk of the various machine tools

| Machine tool | Bootstrapping difficulty | Main risk | Needs first | Problem it solves |
|------|---------|---------|---------|-----------|
| Treadle lathe | ⭐⭐ | ☠️ | Forging, carpentry | Round shafts, wooden parts, small brass parts |
| Metal lathe (with lead screw) | ⭐⭐⭐⭐ | ☠️☠️ | Cast iron, surface plates, scraping, tool steel | Shafts, threads, every round part |
| Boring mill | ⭐⭐⭐ | ☠️☠️ | Large castings, steady power | Cylinders, pump barrels |
| Planing machine | ⭐⭐⭐ | ☠️☠️ | Lathe, cast iron | Beds, ways, large flat surfaces |
| Shaping machine | ⭐⭐⭐ | ☠️☠️ | Lathe, cast iron | Small flat surfaces, keyways |
| Milling machine + dividing head | ⭐⭐⭐⭐ | ☠️☠️ | Lathe, planer, dividing | Gears, twist drills, polygons |
| Pillar drill | ⭐⭐ | ☠️☠️ | Lathe | Accurately placed holes |
| Grinder/grinding wheels | ⭐⭐⭐ | ☠️☠️☠️ | Lathe, abrasives, kiln | Hardened parts, gauges |

---

## 7. Measuring instruments

[Fitting and Machining - Reading vernier calipers](../05-metallurgy/09-bench-work-and-machining.md#22-reading-vernier-calipers) has already covered reading. Here we cover how instruments are made, how they are calibrated, and how far they can be trusted.

### 7.1 Classes of instrument

```
| Instrument | Reading (about) | Use |
| Steel rule | 0.5 mm | Marking out stock, rough measurement |
| Calipers + steel rule | 0.1-0.2 mm (down to 0.05 mm by feel) | Outside and inside diameters on the lathe |
| Vernier calipers | 0.02-0.05 mm | Ordinary machine parts |
| Micrometer | 0.01 mm | Journals, fitting dimensions |
| Dial indicator + surface plate | 0.01 mm (comparative) | Run-out, parallelism, batch inspection |
| Gauge blocks + comparator | 0.001 mm | Calibrating instruments and gauges |

Rule: an instrument should read to about 1/10 of the tolerance being measured
→ to make parts to ±0.05 mm, the instrument must read to at least 0.01 mm
```

### 7.2 Calipers: the first to make and the most used

```
Outside and inside calipers: two curved legs riveted together, with the right
stiffness of joint
- Use: slide the calipers gently over the work, judging by a very slight drag
  ("just brushing"), then read them off a steel rule or a standard piece
- A skilled worker can feel differences of about 0.02-0.05 mm
- Spring calipers: add a spring and an adjusting nut so the setting cannot be
  knocked

A trick: when measuring a shaft to fit a bore, do not read numbers — measure the
bore with inside calipers, "match" the outside calipers to the inside calipers,
then measure the shaft → this is "transferring a size", more accurate than
reading a scale
```

### 7.3 Ruling lines: engraving a standard scale with the lead screw

```
With an accurate lead screw you can engrave an accurate rule (a dividing
engine):
1. Fix the rule blank (brass or steel strip) on the lathe saddle or a special
   table
2. A ruling knife is mounted on a frame that can only move across
3. Turn the lead screw a set angle, rule a line, and repeat
   Example: lead screw pitch 4 mm, a quarter turn each time → 1 mm per division
4. Rule long lines every 5 and 10 divisions and stamp numbers
5. When finished, compare with the standard metre rule (a copy of the
   prototype) and record the overall error

Ruling a vernier: 50 divisions over a length of 49 mm, each 0.98 mm
  The difference between the main scale's 1 mm and the vernier's 0.98 mm,
  0.02 mm, is the reading
```

For where the standard metre comes from, see [Rebuilding Measurement Standards - Length standards in the ruins (the most realistic)](../08-basic-science/09-rebuilding-measurement-standards.md#33-length-standards-in-the-ruins-the-most-realistic).

### 7.4 The micrometer

```
Principle: a precision screw of 0.5 mm pitch advances 0.5 mm per turn;
the thimble is divided into 50 round its circumference, each division
0.5 ÷ 50 = 0.01 mm

Key points in making one:
1. Frame: forged steel or cast iron, U-shaped; must be stiff (any deflection
   when gripped is read straight into the result); the grip can be covered
   with wood or leather to keep the heat of the hand out
2. Measuring screw: tool steel, threaded on the lathe with an allowance left,
   then hardened and tempered
3. Lapping: lap it repeatedly in an adjustable split brass or cast-iron nut with
   very fine abrasive and oil, only over the 25 mm working length in the middle
4. Measuring faces: after hardening, lap the anvil and spindle faces flat on a
   cast-iron plate; the two faces must be parallel
5. Add a ratchet or friction thimble: the measuring force is the same every time
   (about 5-10 N), so that different people get the same result
6. Zeroing: close the two faces and set the scale to zero; check several points
   — 5, 10, 15, 20, 25 mm — with gauge blocks or standard bars

Reading: whole and half millimetres on the sleeve, plus the number of 0.01 mm
divisions on the thimble
  Example: 12.5 mm showing on the sleeve, thimble division 23 on the datum line
  → 12.5 + 0.23 = 12.73 mm
```

![The construction and reading of a micrometer: frame, anvil, spindle, sleeve, thimble and ratchet; reading example: 12.5 mm showing on the sleeve, thimble division 23 on the datum line, reading 12.73 mm](../../images/micrometer-reading.svg)

*Figure: screw pitch 0.5 mm, thimble 50 divisions, 0.01 mm each*

### 7.5 Indicators and comparative measurement

```
Instead of reading absolute size, compare "how much this part differs from a
standard" — precision can be far higher

Lever indicator (home-made):
- A lever with a short arm of about 5 mm and a long arm of about 250 mm,
  magnifying 50 times
- The probe touches the work, and the pointer at the end of the long arm moves
  over a scale
  → a difference of 0.01 mm in the work moves the pointer 0.5 mm, clearly
    visible to the eye
- Two levers in series can magnify about 500 times, but friction and play make
  the reading unsteady

Use:
- Mount the indicator on a stand on the surface plate
- Zero it on a standard (gauge block, standard bar), then put the work in its
  place and read the difference
- Measuring spindle run-out: the probe touches the turning shaft; turn it once
  by hand and read the difference between maximum and minimum
```

### 7.6 Gauge blocks

```
Gauge blocks: steel blocks whose two measuring faces are extremely flat and
parallel; the distance between them is the standard size
- A set includes 1, 2, 5, 10, 20, 25, 50, 100 mm and so on, which can be
  combined
- Clean, well-lapped blocks "wring" together (pressed together, they cannot be
  pulled apart); combinations have very small errors

Bootstrapping (simplified):
1. Harden and temper tool-steel blocks and age them thoroughly (leave them for
   months, or cycle them hot and cold repeatedly)
2. Lap both measuring faces on a cast-iron lapping plate; check flatness with
   an optical flat or a standard surface plate
3. Compare with a comparator against whatever standard you have (even one gauge
   block or one micrometer found in the ruins), lapping again and again until
   the difference is within about 0.001-0.002 mm
4. Number each block and record its measured deviation (it need not be perfect;
   knowing the deviation makes it usable)

Reality: making a full high-precision set of gauge blocks yourself is level-4
work. A set of gauge blocks or a good micrometer found in the ruins should be
protected as the whole community's length prototype
```

### 7.7 Temperature: the hidden enemy of precision

```
The linear expansion coefficient of steel is about 11-12 μm/(m·°C), of brass
about 19 μm/(m·°C)

Example: a steel part 100 mm long, warmed 10°C by the hand
  Expansion = 100 mm × 11.5 × 10⁻⁶ × 10 ≈ 0.012 mm
  → already more than a micrometer division; it can make a good part measure
    as scrap

Rules:
- One reference temperature, 20°C (the same as the measurement standards);
  do precision measurement in a room with a steady temperature
- Work just machined is warm; let it cool to room temperature before measuring
- Keep instruments and work together until they are at the same temperature;
  do not hold instruments and gauge blocks in your hand for long
- A brass rule measuring steel has a systematic error when the temperature is
  away from 20°C; correct for it, or measure at about 20°C
```

For grading instruments, storing them and checking them against each other regularly, see [Rebuilding Measurement Standards - Making and keeping standards](../08-basic-science/09-rebuilding-measurement-standards.md#8-making-and-keeping-standards).

---

## 8. Tolerances, fits and interchangeability

### 8.1 Tolerance: not aiming for "exact", only for "within limits"

```
No part is absolutely exact. "Diameter 25 mm" on a drawing means nothing; you
must say how far from 25 mm is allowed:
  Example: 25 (+0.02/0) means anything from 25.00 to 25.02 mm passes

Set tolerances by use; the tighter, the dearer:
- Where ±0.1 mm will do, do not ask for ±0.01 mm; it can take ten times the work
- Only "fitting" dimensions need to be tight; relax outlines and non-fitting
  faces

The larger the size, the larger the tolerance at the same grade (roughly in
proportion to the cube root of the diameter):
  Example: at the same grade, 25 mm allows about 0.02 mm, 250 mm about 0.045 mm
```

### 8.2 Fits: shafts and holes

| Fit | Meaning | Examples | Shaft compared with hole at 25 mm (about) |
|------|------|------|----------------------|
| Clearance fit (running fit) | Turns and slides freely | Shaft in bearing shell, piston rod in guide | 0.02-0.06 mm smaller |
| Transition fit | Pushed in by hand or with a mallet, no shake | Gear on a shaft (with a key) | From 0.01 smaller to 0.01 mm larger |
| Interference fit (force fit) | Pressed in or shrunk on, will not come loose | Wheel on an axle, bearing bush | 0.02-0.04 mm larger |

```
"Hole basis": holes are reamed with standard reamers, so their size is fixed;
different fits are obtained by changing the shaft size
→ holes are hard to make and shafts easy, so the hole is the reference; the
  whole community needs only a few standard reamers and plug gauges

Shrink fitting worked example:
- Take an interference of about 1/1000 of the diameter: for a 100 mm shaft,
  the hole about 0.1 mm smaller than the shaft
- Temperature rise needed = interference ÷ (expansion coefficient × diameter)
  = 0.1 ÷ (11.5 × 10⁻⁶ × 100) ≈ 87°C
- In practice heat to about 150-200°C (allowing time for assembly and some
  clearance), fit it while hot, and it grips as it cools
- Do not heat to redness (above about 400°C the structure and hardness of the
  steel change)
```

![Tolerance zones of clearance, transition and interference fits (25 mm diameter, hole basis): the hole stays at 25.00-25.02 mm; in a clearance fit the shaft is about 0.02-0.06 mm smaller than the hole, in a transition fit about ±0.01 mm, in an interference fit about 0.02-0.04 mm larger](../../images/fit-tolerance-zones.svg)

*Figure: holes are hard to make and shafts easy, so the hole is the reference and different fits come from changing the shaft size*

### 8.3 Gauges: not measuring the size, only judging pass or fail

```
Go/no-go gauges (plug gauges for holes, ring or snap gauges for shafts):
Example: a hole required to be 25.00-25.03 mm
- Go gauge 25.00 mm: must go in
- No-go gauge 25.03 mm: must not go in
- Both satisfied → pass; no reading needed; even an apprentice can inspect,
  and quickly

Accuracy of the gauges themselves:
- About 1/10 of the part tolerance: with a tolerance of 0.03 mm as above, the
  gauge must be made to about 0.003 mm
- Go gauges wear; make them slightly inside the tolerance zone (a wear
  allowance) and recheck them regularly with a micrometer

Three grades of gauge:
- Reference gauges: the most accurate, used only to check the other two
  grades, kept locked away
- Inspection gauges: used by inspectors
- Working gauges: used by workers at the machine; when worn, scrap them and
  remake them to the reference gauges
```

### 8.4 Interchangeability: is it worth it?

```
History:
- In the 1780s Blanc in France already made interchangeable gun locks, but the
  cost was too high and it did not spread
- American arsenals spent about 40 years before gun parts were truly
  interchangeable
- Early "interchangeable" parts were often far dearer than hand-fitted ones;
  they became cheap only with large output and specialised machine tools

Advice for a small community, step by step:
1. First unify the fewest things: thread sizes, series of shaft and hole
   diameters, pulley bores, pipe fittings
   → being able to rob one machine to repair another is already the biggest gain
2. For ordinary parts, "fit to match": make the hole first, then turn the shaft
   to fit it; use them as a pair, stamped with matching marks
3. Only high-volume parts that wear out (bolts, pins, bearing shells,
   ploughshares) get gauges and interchangeability
4. For each standard part, draw a drawing, state the tolerances, provide a set
   of gauges, and keep them in a common place

Selective assembly (grouped assembly): when precision is not enough, measure all
the shafts and holes and match large shafts to large holes, small to small
  → a precise fit from imprecise machines, but the parts are no longer freely
    interchangeable
```

For organising standardisation, drawings and division of labour in the factory, see [From Technology to Industry](12-from-technology-to-industry.md); [Fitting and Machining - Precision and interchangeability](../05-metallurgy/09-bench-work-and-machining.md#10-accuracy-and-interchangeability) gives an introduction to go/no-go gauges.

---

## 9. From nothing to a machine shop: order and time

### 9.1 Recommended order

```
Prerequisites: able to cast iron reliably (pieces of several hundred kg), forge
steel, and make hardened and tempered tool steel; water-wheel or animal power

Step 1 Flat surfaces and references (about 2-4 months)
  Three cast-iron surface plates → ageing → scraping; straightedge, square,
  level; calipers
Step 2 The first lathe (about 3-6 months)
  Treadle crank lathe (wooden bed) → turn the spindle, lead-screw blank and
  handwheels the iron lathe needs
  Make the first lead screw by the paper-triangle or inclined-knife method
Step 3 Metal lathe with an iron bed (about 6-12 months)
  Cast-iron bed → scrape the ways by hand → fit spindle, carriage, lead screw
  → trials
  Use it to cut a second-generation lead screw, lap it and fit it
Step 4 Planer and drill (about 6-12 months)
  Make the planer's screws and gears on the lathe; scrape the planer bed by hand
  Then plane the bed of a second lathe on the planer (more accurate than the
  first)
Step 5 Measuring instruments (alongside step 4)
  Dividing engine → vernier calipers; short precision screw → micrometer;
  lever indicator; first go/no-go gauges
Step 6 Boring mill and dividing head (about 6-12 months)
  Boring mill to prepare for steam engines; dividing head + milling machine to
  start making gears

If the steps follow on smoothly, about 3-5 years in all; counting the training
of skilled workers, rework and building the foundry, about 5-10 years in
practice. With ready-made lathes and instruments from the ruins it can be
shortened to 1-2 years
```

### 9.2 How many people are needed

```
| Stage | Skilled workers | Apprentices/helpers | Other support needed |
| Surface plates, straightedges, first lathe | 2-3 | 2-4 | 1-2 founders and 1-2 smiths |
| Iron lathe + planer | 3-5 | 4-6 | Foundry, pattern makers |
| Complete machine shop | 8-12 | 10-20 | Foundry, forge, power, 1 metrologist |

Key person: a "master fitter" who understands scraping and gauges is more
valuable than any machine; take on apprentices and keep records from the
first day
```

For apprenticeship, technical records and workshop organisation, see [From Technology to Industry](12-from-technology-to-industry.md).

### 9.3 Shortcuts

```
✓ Lathes, milling machines and drills in the ruins: even rusted solid or with
  parts missing, the bed and ways are the hardest parts to make
  → derusting, cleaning, new bearing shells and a repaired lead screw are ten
    times faster than building new
✓ Ready-made precision parts in the ruins: ground shafts (printers, car
  shock-absorber piston rods), linear guides, ball bearings, lead screws, gauge
  blocks, micrometers, dial indicators, taps and dies, drills, reamers
✓ Thick plate glass as a starting point for surface plates; granite worktops
  as inspection plates
✓ Keep metric threads as they are; no need to reinvent the standard
✓ Once you have one accurate lathe, the first job is to turn the key parts of
  the other machine tools (spindles, lead screws, handwheels), not to make
  products
```

---

## 10. Common faults and troubleshooting

| Symptom | Possible cause | Check and remedy |
|------|---------|-----------|
| Long shaft turned thicker at one end | Spindle axis not parallel to the ways; tailstock offset; tool wear | Turn a test bar to find the taper; adjust the tailstock; change tool and recut |
| Shaft thicker in the middle than at the ends | Long thin work pushed away by the tool | Use a travelling steady or fixed steady; take lighter cuts |
| Regular ripples on the surface (chatter marks) | Tool sticking out too far; loose spindle bearings; wrong speed | Shorten the tool overhang; tighten the bearing shells; lower or change the speed |
| Turned shaft not round | Spindle bearing shells worn or too much clearance | Re-lap the bearing shells; adjust the clearance |
| Thread gets more and more ragged | Half-nut opened and closed again during cutting, missing the original thread | Do not open the half-nut; reverse to run back; or make a thread-dial indicator |
| Thread pitch accumulatively long or short | Lead-screw error; change gears worked out wrongly | Measure the lead screw; check the change gears; fit a corrected lead screw |
| Bored cylinder larger at one end | Bar not coaxial with the bore; tool wear during the cut; work heating up | Set up again; change tools before finish boring; finish-bore after cooling |
| Step in the bore | Stopping or changing tools during the finishing cut | Take the finishing cut in one pass |
| Planed surface not flat | Worn ways; work distorted by the clamps | Scrape the ways; clamp evenly, release the clamps and remeasure |
| Uneven tooth spacing on milled gears | Wrong hole circle on the dividing head; backlash in the worm | Always turn the handle the same way to take up backlash; check the hole count |
| Micrometer readings vary | Inconsistent measuring force; warm hands; dirty faces | Use the ratchet; wear gloves or hold the insulated part; wipe the faces clean |
| Newly scraped plate goes out of flat after a few months | Internal stresses in the casting | Age first; scrape again |
| Tool dulls quickly and turns blue | Carbon tool steel overheated by too high a speed | Lower the speed, add coolant, sharpen often |

---

## 11. Checklists

### Before starting work

- [ ] Are the guards on all line shafts, belts and gears in place?
- [ ] Do the main stop and each machine's clutch work, and does everyone know where they are?
- [ ] No gloves, cuffs fastened, long hair tied up, goggles on
- [ ] Have chuck keys and driver bars been removed from the machine?
- [ ] Is the grinding wheel free of cracks, is its guard in place, and is the speed within its limit?
- [ ] Have the spindle, ways and bearing shells been oiled?

### The precision system

- [ ] Surface plates are used only as references, and the three are checked against each other regularly (e.g. every six months)
- [ ] Instruments are graded "reference → inspection → working", checked against each other regularly, and the results recorded
- [ ] Instruments and work are measured at the same temperature
- [ ] Every standard thread and standard hole has a drawing, tolerances and a set of go/no-go gauges
- [ ] The trial records of every machine tool (taper, run-out, pitch error) are filed

### Training people

- [ ] Every skilled worker takes on at least one or two apprentices
- [ ] Scraping, tool grinding and the use of instruments are written up as illustrated work instructions
- [ ] Failed parts and their causes are recorded, not only successes

---

## Related chapters

- ⏮️ [Water Wheels, Windmills and Early Mechanisation](01-water-wheels-windmills-and-early-mechanisation.md) - the power source for machine tools
- ⏭️ [Coal and Coke](03-coal-and-coke.md)
- 🔗 [Overview and Roadmap](00-overview-and-roadmap.md) - where machine tools stand in the two industrial revolutions
- 🔗 [Fitting and Machining](../05-metallurgy/09-bench-work-and-machining.md) - sawing, filing, drilling, tapping, scraping, an introduction to the lathe
- 🔗 [Advanced Casting](../05-metallurgy/07-advanced-casting.md) - casting surface plates, beds and cylinders
- 🔗 [Scaling Up Iron and Steel](04-scaling-up-iron-and-steel.md) - large castings and tool steel
- 🔗 [Steam Engine Principles and Construction](05-steam-engine-principles-and-construction.md) - machining requirements for cylinders, pistons and slide valves
- 🔗 [From Technology to Industry](12-from-technology-to-industry.md) - organising standardisation, drawings and interchangeable parts
- 🔗 [Engineering Mechanics and Materials - Machine elements](../09-advanced-science-and-engineering/01-engineering-mechanics-and-materials.md#11-machine-elements) - bearings, gears, threads
- 🔗 [Technology Rebuilding Roadmap - Precision machining](../09-advanced-science-and-engineering/00-technology-rebuilding-roadmap.md#32-precision-machining-the-mother-machine-of-machines) - why precision machining is the bottleneck
- 🔗 [Rebuilding Measurement Standards](../08-basic-science/09-rebuilding-measurement-standards.md) - where the metre and the kilogram come from
- 🔗 [Clocks and Timekeeping](15-clocks-and-timekeeping.md) - the first precision machine, made with files and a dividing plate

---

**Remember: precision is not bought, it is ground out. Three surface plates, one lead screw, one micrometer — only with them come steam engines, and only then industry.**
