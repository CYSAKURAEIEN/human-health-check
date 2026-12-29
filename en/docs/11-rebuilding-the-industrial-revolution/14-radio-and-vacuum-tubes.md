# Radio and Vacuum Tubes

> **A long wire, a coil and a piece of galena let you hear voices from hundreds of km away without any battery. First learn to listen, then to amplify, and only last of all to transmit. The vacuum tube was the first time people used a very small current to control a large one, and every later electronic device starts here**

## ⚠️ Safety first

**This chapter is only for the collapse of civilisation, when communications have failed.** In normal times listening to broadcasts needs no permit; **transmitting needs a licence under the law**. Careless transmission interferes with aviation, shipping and rescue communications, and is illegal.

- 🌩️ **Lightning**: an outdoor antenna leads lightning indoors. Before a storm connect the antenna straight to earth, disconnect the set and move away. Never touch the antenna in a thunderstorm; see [Weather disasters – Lightning](../02-disaster-response/02-weather-disasters.md#lightning)
- ⚡ **Putting up an antenna can touch power lines**: put it only where the antenna, stays and poles, if they fall, cannot reach any power line. Treat lines as live even if the power seems to be off
- ⚡ **High voltage in tubes**: the plate needs direct current at 45 V to several hundred V, and capacitors hold their charge after switching off. Switch off and discharge first, work with one hand, have someone beside you
- 🪜 **Falls**: two people for any work on roofs or trees, with a safety rope; not in strong wind or rain
- 💥 **Imploding glass**: evacuated glass tubes can shatter; wear goggles and hold them in cloth
- ☠️ **Poisonous materials**: galena contains lead: wash your hands after handling, do not break it in the kitchen; old tubes may contain barium, thorium or mercury: do not pick up broken ones by hand, do not grind them
- 🔥 **Radio-frequency burns**: when transmitting, antenna and coils burn the skin; do not touch, keep away

For electric shock see [Acute symptoms – Electric shock](../01-first-aid-and-family-health/05-acute-symptoms.md#electric-shock-injuries); for the dangers of lead see [Chemistry – Heavy metals](../08-basic-science/03-chemistry.md#93-heavy-metals).

For voltage, coils, batteries and wire telegraphs see [Batteries and electromagnetism](09-batteries-and-electromagnetism.md); for the basic ideas of electromagnetic waves see [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md).

---

## 1. How far you can get

### 1.1 Five steps

| Step | What you do | What you need | Difficulty |
|------|--------|--------|------|
| 0 | Repair and use existing radios and walkie-talkies | Batteries, solar panels | ⭐ |
| 1 | Crystal set: no power, receive only | Wire, galena or a diode, headphones | ⭐⭐ |
| 2 | Amplify with salvaged transistors and tubes | Salvaged parts, soldering iron | ⭐⭐⭐ |
| 3 | Send and receive Morse on a continuous wave | Step 2, a licensed person | ⭐⭐⭐⭐ |
| 4 | Make your own vacuum tubes | Glassworking, high-vacuum pump, tungsten wire | ⭐⭐⭐⭐⭐ |

```
To talk between two villages, think first of a wire telegraph or telephone:
one iron wire over tens of km, no licence, nobody else listening, faults easy to find.
The strengths of radio: no line to build, one speaks and many hear, it reaches people and
boats on the move
```

### 1.2 The road history took

```
Dates are approximate, to show the order of events

1865    Maxwell derives from his equations that electromagnetic waves exist and travel
        at the speed of light
Around 1887  Hertz sends and receives electromagnetic waves in the laboratory with sparks
1890s   Marconi, Popov and others use them for communication
1901    First radio signal across the Atlantic
1904    Fleming's diode: lets current pass in one direction only
1906    Crystal detector; de Forest adds a third electrode, making the triode
1912    The Titanic sinks; from then on sea-going ships must keep a radio watch day and night
Around 1913  High-vacuum triodes amplify steadily and reliably
Around 1920  Regular broadcasting begins
1947    The transistor
```

---

## 2. Principles

### 2.1 Wavelength and antenna

```
wavelength = 300 ÷ frequency (MHz)     in m

1 MHz (medium wave)  → 300 m
10 MHz (short wave)  → 30 m
100 MHz (FM)         → 3 m

The best antenna length is a quarter of the wavelength:
  1 MHz → 75 m: too long, so a shorter antenna is made up with a coil
  100 MHz → 0.75 m
```

### 2.2 How the waves travel

![Three ways radio waves travel: medium wave follows the ground, short wave is reflected far away by the ionosphere, VHF goes straight and is blocked by hills](../../images/radio-wave-paths.svg)

*Figure: medium wave follows the ground, short wave is reflected by the ionosphere, VHF goes nearly straight. To reach far on VHF, raise the antenna*

| Band | Frequency | How it travels | How far (approx.) | Use |
|------|------|--------|-------------|------|
| Medium wave | 0.5-1.6 MHz | Along the ground by day; also reflected by the ionosphere at night | 100-300 km by day, over 1000 km at night | Broadcasting |
| Short wave | 3-30 MHz | Reflected by the ionosphere 80-300 km up | Hundreds to over 10000 km, changing with day and night | Long-distance traffic, international broadcasting |
| VHF | 30-300 MHz | Almost straight | Depends on antenna height | FM broadcasting, walkie-talkies |

```
How far VHF reaches (km) ≈ 4.1 × (√h₁ + √h₂)
  h₁, h₂: height of the two antennas above ground (m)

Two people standing on level ground, antennas 1.7 m up:
  4.1 × (1.3 + 1.3) ≈ 11 km (with no houses or hills between)
  in practice a 0.5 W walkie-talkie in town often manages only about 1 km
One antenna raised to 10 m:
  4.1 × (3.2 + 1.3) ≈ 18 km
→ raising the antenna does more than raising the power
```

### 2.3 How to pick out one station

```
An antenna receives every station at once. A coil (L) and a capacitor (C) joined in parallel
"resonate" at only one frequency, as a swing swings only at its own rhythm:

  f = 1 ÷ (2π × √(L × C))
  f in Hz, L in H, C in F

Change L or C and you change station
```

### 2.4 How to put sound on a wave

```
Continuous-wave telegraphy: key down sends, key up stops → simplest, reaches farthest for the power
Amplitude modulation (AM): sound changes the strength → a single diode recovers the sound
Frequency modulation (FM): sound changes the frequency → good quality, complicated circuit
Single sideband: sends only half of AM → saves power, common for short-wave speech
```

---

## 3. Use what exists first

### 3.1 What to look for

| Item | What it is good for |
|------|---------|
| Radios with short wave, wind-up radios | Hearing distant broadcasts; look for these first |
| Car radios | Sensitive; run on a 12 V battery |
| Walkie-talkies | Contact within 1-5 km, on the same frequency |
| Motors, transformers | Enamelled wire |
| Old radios | Variable capacitors, ferrite-rod coils, diodes, headphones, loudspeakers |
| Telephone receivers, piezo buzzers | As headphones |
| Old circuit boards | Diodes, transistors, capacitors, resistors |
| Coaxial cable, copper wire | Antennas |

```
Rules for stripping parts:
- Disconnect the power first; discharge large capacitors through a resistor of a few kΩ
  on leads with insulated handles
- Label every part: which machine it came from, type, tested or not
- Do not strip television sets with picture tubes: high voltage stays for a long time and
  the tube can implode
```

### 3.2 Power supply

```
Radios use little power: four times a day, 15 minutes each, and a few batteries last months
- Match the voltage: connect batteries in series up to the rated voltage, never reversed
- Small solar panel + storage battery, see Lighting and energy
- Take batteries out when not in use: leakage corrodes the set
- ⚠️ Keep the set in a metal box in a dry place, with a spare
```

### 3.3 Listening at fixed times

```
With no network after a disaster, radio is the most reliable source of news:
1. Listen at fixed times, such as the first 15 minutes of the hour; saves power, misses nothing
2. Medium and short wave reach farthest at night
3. One person keeps the record: date, time, frequency, content, how clearly heard
4. Hear important news at least twice, write the exact words, then announce it
5. Do not take messages of unknown origin as true
```

For checking a message see [Logic – When you hear a claim](../08-basic-science/10-logic.md#141-when-you-hear-a-claim); for using walkie-talkies see [Emergency communication and finding family – Walkie-talkies](../02-disaster-response/06-emergency-communication-and-family-reunification.md#walkie-talkies).

---

## 4. The crystal set

### 4.1 Overall layout

![Wiring of a crystal set: the antenna goes to the top of the coil, coil and variable capacitor are in parallel, then galena and cat's whisker to the headphones, with the lower side earthed](../../images/crystal-set.svg)

*Figure: crystal set. Antenna, coil, variable capacitor, detector, headphones, earth: six things and no battery*

```
1. The antenna collects the signals of all stations
2. Coil and capacitor pick out one
3. The detector lets current pass one way only, separating the sound from the high frequency
4. The headphones sound
All the energy that moves the headphones comes from the station's wave, so the sound is faint
and there must be a medium-wave station on the air nearby
```

### 4.2 The coil

```
Formula for a single-layer coil (sizes in cm, L in μH):

  L = 0.394 × r² × N² ÷ (9r + 10l)
  r: radius of the coil; N: turns; l: length of the winding

Example: a stiff cardboard tube 8 cm across, 50 turns of 0.5 mm enamelled wire, close wound
  r = 4, l = 50 × 0.055 ≈ 2.75
  L = 0.394 × 16 × 2500 ÷ (36 + 27.5) ≈ 250 μH
  about 13 m of wire

With a 40-365 pF variable capacitor:
  C = 365 pF → about 530 kHz
  C = 40 pF  → about 1600 kHz
→ covers exactly the medium-wave broadcast band
```

```
Method:
1. Dry the tube by heat and coat it with shellac or wax against damp
2. Fix the wire end through small holes; wind turn against turn, tight, no overlaps
3. Every 10 turns twist a small loop and scrape off the enamel: a tapping
   → the antenna can go to different tappings; find the one that is loudest without
     stations overlapping
4. When finished, another thin coat of wax
No enamelled wire: use cotton-covered copper wire, with a small gap between turns
```

### 4.3 The variable capacitor

```
C = 8.85 × εr × A ÷ d      in pF
  A: overlapping area (m²); d: gap (m); εr: air 1, waxed paper about 2.5

Home-made (two sheets of foil with waxed paper 0.1 mm thick between):
  4 cm × 4 cm: 8.85 × 2.5 × 0.0016 ÷ 0.0001 ≈ 354 pF
→ fix one sheet and let the other slide; changing the overlap changes the station
```

### 4.4 The detector

| What to use | Result | Notes |
|--------|------|------|
| Germanium diode (small glass tube in old radios) | Best | Conducts at a low voltage, about 0.2-0.3 V |
| Schottky diode | Good | Common on power supply boards |
| Galena + fine copper wire (the "cat's whisker") | Works with patience | See below |
| Iron pyrites + fine copper wire | Poorer | Pyrites is commoner than galena |
| Ordinary silicon diode | Poor | Needs about 0.6 V to conduct; weak signals do not get through |

```
Galena: lead-grey, very heavy, breaks into shining little cubes
1. Take a small piece with a fresh bright face; do not touch the face (grease spoils it)
2. Hold one end in low-melting alloy or a copper clip
3. A thin springy copper wire, its tip resting lightly on the bright face
4. With the headphones on, move the tip little by little until the sound is loudest
   → a knock on the table may lose the spot, and you must search again
```

### 4.5 Antenna, earth and headphones

```
Antenna: 10-30 m of copper wire, 5-10 m above ground, porcelain or glass insulators at both ends
      ✓ higher and longer means louder
      ❌ never over or under power lines, never tied to power poles
Earth: an iron pipe over 1 m long driven into damp soil, or a buried metal water pipe
      ❌ never a gas pipe
      → with a poor earth, more than half the sound is lost
Headphones: high impedance (over about 2000 Ω), or a piezo earpiece
      ordinary 8-32 Ω headphones need a small audio transformer
Lightning: a knife switch where the antenna enters the house; switch it to earth when not listening
```

### 4.6 When there is no sound

```
Check in order:
1. Is there a medium-wave station nearby? Confirm the frequency with an ordinary radio
2. Are the headphones good? Touch the two ends to a 1.5 V cell: they should click
3. Detector: try a diode instead
4. Is the antenna or earth broken, has the enamel been scraped off properly?
5. Are the two sheets of the capacitor touching?
6. Try again at night: medium wave travels farther then
Two stations on top of each other → move the antenna to a tapping with fewer turns
```

---

## 5. Vacuum tubes

### 5.1 The diode: a one-way street

```
When a metal is very hot, electrons "evaporate" from its surface.
Put a hot filament (cathode) and a metal plate (anode) in an evacuated glass tube:
- plate positive: it attracts electrons and current flows
- plate negative: it repels electrons and no current flows
→ conducts one way only: it can detect signals and turn alternating into direct current
```

### 5.2 The triode: a small current controls a large one

![Construction and working of a triode: a hot filament gives off electrons, and the small voltage on the grid controls how many reach the plate](../../images/triode-principle.svg)

*Figure: triode. The grid is like a blind: make it slightly more negative and far fewer electrons get through, so a small signal controls a large current*

```
Put a fine wire mesh (the grid) between filament and plate.
The grid is close to the filament: a small change of its voltage changes the plate current greatly.

Estimating the gain:
  gain = μ × R ÷ (R + rp)
  μ: amplification factor of the tube; rp: its internal resistance; R: resistor in the plate circuit

Example (the TM type of the First World War): μ = 10, rp ≈ 25 kΩ, R = 60 kΩ
  gain = 10 × 60 ÷ 85 ≈ 7 times
two stages in a row ≈ 50 times: a sound too faint for a crystal set can drive a loudspeaker
```

### 5.3 Why making your own is so hard

| Part | Requirement | Where the difficulty lies |
|------|------|---------|
| Filament | Pure tungsten about 2200°C; oxide coating about 750-850°C | Tungsten wire needs powder metallurgy; the coating cannot stand air |
| Plate | Sheet nickel, molybdenum or iron, first heated red in a vacuum | Gas hidden in the metal must be driven out |
| Grid | Fine wire wound in a spiral, about 1-2 mm from the filament | Uneven spacing spoils the characteristics |
| Lead-in seals | Dumet wire (copper-coated nickel-iron) or platinum | Must expand and shrink with the glass, or it cracks and leaks |
| Vacuum | About 0.01 Pa at sealing, brought to about 0.0001 Pa by the getter | Needs a diffusion pump |
| Getter | Barium or magnesium, evaporated onto the glass after sealing (the silver patch) | Useless once it meets air; barium is poisonous |

```
Why such a high vacuum: electrons must not hit air molecules
  0.1 Pa (vacuum of a good lamp): a molecule travels about 7 cm between collisions
                                  → about the size of the tube; not enough
  0.0001 Pa: about 70 m between collisions → good enough
→ a vacuum tube needs a vacuum over a thousand times better than a carbon-filament lamp;
  a rotary vane pump is not enough, a diffusion pump must follow it
```

For sealing and pumping carbon-filament lamps see [Power systems and applications](11-power-systems-and-applications.md); make lamps reliably before thinking of tubes. Do not use mercury in the diffusion pump; use an oil of low vapour pressure.

### 5.4 What the first tubes should look like

```
Model them on the triodes mass-produced in the First World War (the French TM, the British R):
- Filament: one straight tungsten wire, 4 V, 0.7 A, as bright as a small lamp
- Grid: a spiral of molybdenum wire round the filament
- Plate: a cylinder of thin nickel sheet round both
- All three on one axis, lying horizontally; simple enough for batches in a workshop
The price: hungry (about 2.8 W each), the filament burns out, only good below 1 MHz
```

```
Steps (outline):
1. Clean the metal parts and drive out gas at red heat in vacuum or hydrogen
   (hydrogen explodes; only in a proper furnace)
2. Seal the leads into the glass stem; mount filament, grid and plate
3. Slip on the bulb, seal it and anneal slowly
4. While pumping, bake the whole tube at about 350-400°C for several hours
5. Light the filament, put voltage on the plate until it glows red, keep pumping
6. Seal off, evaporate the getter
7. Ageing: run for tens of hours, so that bad ones fail in the workshop
One good tube in ten in the first batch counts as success
```

### 5.5 Testing a tube

```
1. Is the filament whole? Very low resistance, even colour when lit
2. Does it leak? Silver getter turned white → scrap it;
   purple or blue glow inside → poor vacuum
3. Does it amplify? 45 V on the plate, change the grid from 0 to −2 V:
   a clear drop in plate current means it is good
4. Number every tube and note voltage, current and date
```

### 5.6 Why not go straight to transistors

```
Transistors are small, thrifty and need no vacuum, but:
- they need germanium or silicon over 99.9999% pure, then doped with a few parts per million
- a single crystal must be grown and contacts made under a microscope
→ they came 40 years after the vacuum tube

In rebuilding: salvaged transistors will serve for decades first;
vacuum tubes can be made on the basis of glass, vacuum and wire-drawing
```

For the principle of semiconductors see [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md).

---

## 6. From amplification to oscillation

```
Amplify: one tube (or transistor) makes a weak signal larger
Regenerate: feed a little of the amplified signal back to the input, just making up the losses
      → one tube does the work of several, far more sensitive
Oscillate: feed back a little more and it sounds by itself with no input
      → this is how a transmitter makes its high frequency
```

```
The regenerative receiver: fewest parts and greatest sensitivity; used for many years
- A small "feedback coil" beside the main coil, adjusted by distance
- Bring it closer slowly: most sensitive just before it starts to howl
⚠️ When it howls it is itself transmitting and disturbs the neighbours → back off a little
```

---

## 7. Transmitting

### 7.1 The law first

```
China: to set up and use an amateur station you must first obtain a licence and have the
      matching operating skill (Administrative Measures for Amateur Radio Stations,
      in force since 1 March 2024)
Emergencies: when public safety is endangered and in similar emergencies, a station may be used
      temporarily without approval, but it must be reported to the radio authority within
      48 hours and shut down as soon as the emergency is over
Public walkie-talkies (409 MHz, up to 0.5 W) need no licence

→ Getting a licence in normal times is the best preparation:
  you can operate, you have equipment, and you know people who can communicate
```

### 7.2 Why Morse first

```
The narrower the band used, the farther the same power reaches:
  Morse about 150 Hz; single sideband about 2700 Hz; AM about 6000 Hz

Morse is about 18 times narrower than single sideband, like having over ten times the power.
A Morse transmitter of a few W can reach over 1000 km at the right time;
the equipment is also the simplest: one oscillator stage, one amplifier stage, a key
```

For learning Morse code see [Batteries and electromagnetism – The telegraph](09-batteries-and-electromagnetism.md#9-the-telegraph).

### 7.3 Parts of a transmitter

```
oscillator → buffer amplifier → power amplifier → filter and matching → antenna
(frequency set by a quartz crystal or LC)         (removes harmonics, so as not to disturb others)

Key points:
- The frequency must be steady: use salvaged quartz crystals; LC oscillators drift with temperature
- Always filter: an unfiltered transmitter sends on several frequencies at once
- Match the antenna: otherwise power is reflected and burns out the last stage
- Adjust on a dummy load (a resistor) first, then connect the antenna
```

### 7.4 Do not use a spark transmitter

```
The first radios used sparks, and they look the easiest to make: induction coil, spark gap, antenna.
But one spark occupies a very wide range of frequencies and nobody nearby can hear anything else;
from the 1920s countries banned them one after another.
→ it would drown other people's calls for help; never build one
```

---

## 8. Building a communication network

```
1. Agree a timetable: such as 7:00 and 19:00 daily, 10 minutes each; saves power, misses nothing
2. Agree a main and a spare frequency; change if there is no contact on the main one in 5 minutes
3. One control station calls the roll; stations answer in turn and stay silent until called
4. Listen before you speak; press the key and wait 1 second before talking
5. Short sentences, one subject at a time; read figures one by one
6. The other side repeats important messages; only when confirmed do they count as received
7. Emergencies first: when someone calls "emergency", everyone else stops at once
8. Keep a log: time, frequency, station, content, operator
9. Anyone can hear radio: never mention grain stocks, number of guards or patients' names
```

```
When calling for help, say in this order:
  who I am → where → what has happened → how many injured → what is needed → when we call again
```

---

## 9. Difficulty, risk and labour

| Item | Difficulty | Risk | Prerequisites |
|------|------|------|------|
| Listening and recording | ⭐ | ☠️ | Radio, batteries |
| Crystal set | ⭐⭐ | ☠️☠️ (putting up the antenna, lightning) | Copper wire, detector, a station nearby |
| Transistor amplifier | ⭐⭐⭐ | ☠️ | Salvaged parts, multimeter |
| Morse transmitter-receiver | ⭐⭐⭐⭐ | ☠️☠️ | Quartz crystal, licensed person |
| Home-made vacuum tubes | ⭐⭐⭐⭐⭐ | ☠️☠️☠️ | Glassworking, diffusion pump, tungsten wire, getter |

```
Bottlenecks in order: trained operators → copper wire → detector → headphones → vacuum → tungsten wire
Labour: at least 3 trained operators in shifts for one station;
      a small tube workshop needs about 10-20 people, and another 3-5 years after lamps are
      being made reliably
```

---

## 10. Checklists

### Putting up an antenna

- [ ] Antenna and poles cannot touch power lines if they fall
- [ ] Two people, safety rope, no strong wind or thunderstorm
- [ ] A lightning switch connected to earth

### Listening

- [ ] Fixed timetable and logbook
- [ ] Spare batteries and spare radio in a dry metal box
- [ ] At least 3 people can use it

### Experiments with tubes

- [ ] Hands in only after switching off and discharging
- [ ] Goggles; glass tubes covered with cloth or mesh
- [ ] Someone beside you who knows where the main switch is

---

## Related chapters

- ⏮️ [Internal combustion engines and petroleum](13-internal-combustion-engines-and-petroleum.md) - Engines and fuel
- ⏭️ [Clocks and timekeeping](15-clocks-and-timekeeping.md) - What keeps the agreed listening times right
- 🔗 [From technology to industry](12-from-technology-to-industry.md) - Division of labour, standards, drawings and apprentices
- 🔗 [Batteries and electromagnetism](09-batteries-and-electromagnetism.md) - Batteries, coils, galvanometers, wire telegraph
- 🔗 [Power systems and applications](11-power-systems-and-applications.md) - Carbon-filament lamps, glass seals, pumping, telephones
- 🔗 [Electrical engineering and electronics](../09-advanced-science-and-engineering/02-electrical-engineering-and-electronics.md) - Oscillating circuits, modulation, diodes, transistors
- 🔗 [Emergency communication and finding family](../02-disaster-response/06-emergency-communication-and-family-reunification.md) - Text messages, walkie-talkies, arrangements if separated
- 🔗 [Computing and information](../09-advanced-science-and-engineering/08-computing-and-information.md) - How tubes and transistors become computers
- 🔗 [Pottery, glass and papermaking](../07-everyday-living-skills/11-pottery-glass-and-papermaking.md) - Melting and annealing glass
- 🔗 [Lighting and energy – Small-scale solar power](../07-everyday-living-skills/06-lighting-and-energy.md#small-scale-solar-power) - Powering a radio

---

**Remember: listen before you speak, and earth the antenna when there is thunder. A copper wire and a stone let you hear the world; only a group of people who keep to agreed times can let the world hear you.**
