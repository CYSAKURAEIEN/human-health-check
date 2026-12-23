# Mathematics

> **Measuring, building, trade, calendars, engineering: the common language behind all technology**

## ⚠️ What this chapter covers

This chapter collects the mathematics that **has most shaped human society and is most used in rebuilding**, and each item says what it can be used for. It does not aim at completeness or rigorous proof; it aims to let the reader know "this tool exists, and this is how it is used".

```
Learn first (needed for everyday work):
- Place-value counting, the four operations (column methods, the times table, estimation and checking), fractions and percentages
- Proportion (mixing ingredients, mixing medicines, maps)
- Area and volume (fields, granaries, ponds)
- Pythagoras' theorem (building houses, setting out lines)

Next (engineering, astronomy, trade):
- Equations and inequalities, sequences, trigonometry (solving any triangle), exponents and logarithms, statistics and permutations and combinations
- Logic and proof

After that (advanced science and technology):
- Calculus
```

---

## 1. Numbers and counting

### 1.1 Place value and zero

```
Decimal place value: the same digit in different positions stands for
different amounts
  352 = 3×100 + 5×10 + 2×1

What "0" does: it holds a place
  The difference between 305 and 35 rests entirely on this 0

Why it matters: with place value, any large number can be written with ten
  symbols, and addition, subtraction, multiplication and division can be done
  column by column on paper. Systems without place value, such as Roman
  numerals, make multiplication and division very hard.
```

### 1.2 Fractions, decimals and percentages

```
Fraction: 1/4 means divide a whole into 4 parts and take 1
  Adding and subtracting: first find a common denominator
    1/2 + 1/3 = 3/6 + 2/6 = 5/6
  Multiplying: numerator times numerator, denominator times denominator
    2/3 × 3/4 = 6/12 = 1/2
  Dividing: multiply by the reciprocal  1/2 ÷ 1/4 = 1/2 × 4/1 = 2

Decimal: 0.25 = 25/100 = 1/4

Percentage: 25% = 25/100 = 0.25
  "Increase by 20%" = original × 1.2
  "Decrease by 20%" = original × 0.8
  ⚠️ Going up 20% and then down 20% does not bring you back to where you started:
     100 × 1.2 × 0.8 = 96
```

### 1.3 Negative numbers

```
They stand for amounts in the opposite direction: debts, temperatures below zero,
below sea level
  -3 + 5 = 2
  A negative times a negative is positive: (-2) × (-3) = 6
```

### 1.4 Scientific notation

```
Write very large or very small numbers as a × 10ⁿ (1 ≤ a < 10)
  Speed of light 300000000 m/s = 3 × 10⁸ m/s
  0.000001 = 1 × 10⁻⁶

Multiplying: multiply the front parts, add the exponents
  (2×10³) × (3×10⁴) = 6×10⁷
```


### 1.5 Addition and subtraction: column method, carrying and borrowing

```
Order for teaching a child (or anyone) arithmetic from zero:
  counting (1 to 100) → recognising "tens" and "ones" (with sticks, ten tied into a bundle)
  → addition and subtraction within 20 (making ten: 8 + 5 = 8 + 2 + 3 = 13)
  → column method for multi-digit numbers → multiplication table → long multiplication → long division
  At every step first lay it out with objects (pebbles, sticks, beans), then write it on paper

Column addition: line up the ones, add from the ones column, carry 1 to the next column when it reaches ten
      4 7 8
    + 2 5 6
    ───────
      7 3 4
  Ones 8 + 6 = 14, write 4 carry 1; tens 7 + 5 + 1 = 13, write 3 carry 1;
  hundreds 4 + 2 + 1 = 7

Column subtraction: subtract from the ones column; if it is too small, borrow 1 from the next column as 10
      5 0 3
    - 1 7 8
    ───────
      3 2 5
  Ones 3 is less than 8, borrow from the tens; the tens is 0, so borrow from the hundreds:
  hundreds 5 → 4, tens 0 → 10 → 9 left after lending to the ones, ones 3 → 13
  13 - 8 = 5, 9 - 7 = 2, 4 - 1 = 3

Check: check subtraction with addition 325 + 178 = 503 ✓
```

### 1.6 Multiplication: the times table and long multiplication

```
Learn the times table (9 × 9 table) by heart; it is the basis of all multiplication and division:
  1×1=1
  1×2=2  2×2=4
  1×3=3  2×3=6  3×3=9
  ……
  1×9=9  2×9=18 3×9=27 4×9=36 5×9=45 6×9=54 7×9=63 8×9=72 9×9=81
  (multiplication is commutative: 3×7 is the same as 7×3, so only half needs learning)

Long multiplication: multiply the top number by each digit of the bottom number, write each result shifted one place, then add
        3 4 7
      ×   2 6
      ───────
      2 0 8 2    ← 347 × 6
      6 9 4      ← 347 × 2 (written from the tens column, i.e. × 20)
      ───────
      9 0 2 2

Quick tricks:
- Multiply by 10, 100: add zeros at the end
- Multiply by 5 = multiply by 10 then divide by 2: 48 × 5 = 480 ÷ 2 = 240
- Multiply by 9 = multiply by 10 and subtract one lot: 37 × 9 = 370 - 37 = 333
- Square of a two-digit number ending in 5: 35² = 3×4 followed by 25 = 1225
```

### 1.7 Division: long division

```
Example: 9022 ÷ 26
           3 4 7
       ┌────────
    26 │ 9 0 2 2
         7 8          ← how many 26s in 90? 3, 3 × 26 = 78
         ─────
         1 2 2        ← 90 - 78 = 12, bring down 2, giving 122
         1 0 4        ← 122 contains 4 lots of 26, 4 × 26 = 104
         ─────
           1 8 2      ← 122 - 104 = 18, bring down 2, giving 182
           1 8 2      ← 7 × 26 = 182
           ─────
               0      ← remainder 0, quotient 347

Steps: estimate the digit → multiply → subtract → bring down the next digit, repeat
  Estimate when trying a digit: 26 is about 30, 90 ÷ 30 = 3
  The number left after subtracting must be smaller than the divisor, or the digit was too small

With a remainder: 100 ÷ 7 = 14 remainder 2, check 14 × 7 + 2 = 100
Dividing into decimals: add zeros after the dividend and keep dividing, 100 ÷ 8 = 12.5
```

### 1.8 Mental arithmetic, estimation and checking

```
Estimation (estimate first, then calculate; it catches big mistakes):
  387 × 52 ≈ 400 × 50 = 20000, exact value 20124
  If you get 2012 or 201240, you can see at once that it is wrong

Ways to check:
- Check addition with subtraction, subtraction with addition, multiplication with division, division with multiplication
- Casting out nines (checking multiplication): add the digits of a number, and keep adding until one digit is left
    347 → 3+4+7 = 14 → 1+4 = 5
    26  → 2+6 = 8
    5 × 8 = 40 → 4+0 = 4
    9022 → 9+0+2+2 = 13 → 1+3 = 4 ✓
  Agreement does not guarantee it is right, but disagreement means it is certainly wrong

For important calculations such as accounts, mixing medicines and mixing ingredients, have a second person work it out again
```

### 1.9 Factors, prime numbers and the least common multiple

```
Divisibility: 12 is divisible by 3; 3 is a factor of 12, 12 is a multiple of 3
Prime number: a number (greater than 1) divisible only by 1 and itself: 2, 3, 5, 7, 11, 13, 17, 19, 23 ……
Composite number: can be broken into smaller numbers multiplied together

Quick divisibility tests:
  By 2: the last digit is even
  By 3: the sum of the digits is divisible by 3 (372: 3+7+2 = 12 ✓)
  By 5: the last digit is 0 or 5
  By 9: the sum of the digits is divisible by 9
  By 4: the last two digits are divisible by 4

Prime factorisation: write a number as primes multiplied together
  360 = 2 × 2 × 2 × 3 × 3 × 5 = 2³ × 3² × 5

Greatest common divisor: multiply the shared prime factors (for large numbers use the Euclidean algorithm, see 10.2)
Least common multiple: product of the two numbers ÷ greatest common divisor
  12 and 18: greatest common divisor 6, least common multiple 12 × 18 ÷ 6 = 36
  Use: when two rotation cycles coincide —
    A takes a shift every 12 days, B every 18 days; after 36 days both are on shift the same day
  The common denominator when adding fractions is the least common multiple
```

---

## 2. Ratio and proportion

Proportion is the mathematics used most in everyday work: mixing ingredients, mixing medicines, mixing disinfectants, maps, sharing out grain by the number of people.

### 2.1 Proportion

```
a : b = c : d  is the same as  a × d = b × c

Example: 1.5 kg of rice needs 2.25 kg of water to cook;
  how much water does 2.5 kg of rice need?
  1.5 : 2.25 = 2.5 : x
  x = 2.25 × 2.5 ÷ 1.5 = 3.75 kg
```

### 2.2 Mixing ratios and dilution

```
"1:100" usually means 1 part concentrate + 100 parts water
(some sources mean 1/100 of the total; read the instructions carefully)

Dilution formula: concentration₁ × volume₁ = concentration₂ × volume₂
  Example: dilute a 5% disinfectant to 0.05%, making 1 L
  5% × V₁ = 0.05% × 1000 mL
  V₁ = 10 mL of concentrate, topped up with water to 1 L
```

For actually mixing "84" bleach (sodium hypochlorite) see [Infectious disease control at home – mixing household disinfectant](../01-first-aid-and-family-health/15-infectious-disease-at-home.md#making-household-disinfectant); for calculating concentrations chemically see [Chemistry – solutions and concentration](03-chemistry.md#5-solutions-and-concentration).

### 2.3 Map scale

```
A map scale of 1:50000 means 1 cm on the map = 50000 cm = 500 m on the ground
```

---

## 3. Algebra

Use letters for unknown numbers and write the problem as an equation to solve it.

### 3.1 Linear equations in one unknown

```
Example: a rectangular field is 20 m longer than it is wide and its perimeter
  is 200 m. How long and how wide is it?
  Let the width be x; the length is x + 20
  2 × (x + x + 20) = 200
  4x + 40 = 200
  x = 40 (40 m wide, 60 m long)

Method: adding, subtracting, multiplying or dividing both sides of an equation
  by the same number (not dividing by 0) leaves the equation true
```

### 3.2 Simultaneous linear equations in two unknowns

```
Example: chickens and rabbits in one cage, 35 heads and 94 feet in all
  x + y = 35
  2x + 4y = 94
  From the first equation x = 35 - y; substitute into the second:
  70 - 2y + 4y = 94 → y = 12, x = 23
  (23 chickens, 12 rabbits)
```

### 3.3 Quadratic equations

```
ax² + bx + c = 0 (a ≠ 0)

The quadratic formula:
       -b ± √(b² - 4ac)
  x = ─────────────────
             2a

b² - 4ac > 0: two different roots
b² - 4ac = 0: one root
b² - 4ac < 0: no real roots

Example: x² - 5x + 6 = 0 → x = (5 ± √(25-24))/2 → x = 3 or x = 2
```

### 3.4 Useful algebraic identities

```
(a + b)² = a² + 2ab + b²
(a - b)² = a² - 2ab + b²
(a + b)(a - b) = a² - b²
```


### 3.5 Inequalities

```
Symbols: < less than, > greater than, ≤ less than or equal to, ≥ greater than or equal to

The rules are the same as for equations, with one point to watch:
  when multiplying or dividing both sides by a negative number, reverse the inequality sign
  -2x > 6 → x < -3

Example: 1200 kg of stored grain, 0.6 kg per person per day, 200 kg must be kept as seed,
    and it must last a full 60 days. At most how many people can it feed?
  0.6 × 60 × n + 200 ≤ 1200
  36n ≤ 1000
  n ≤ 27.8 → at most 27 people

Use: problems with "at least", "at most", "no more than" —
  safety factors, load bearing, budgets, rations are all inequalities
```

### 3.6 Arithmetic and geometric sequences

```
Arithmetic sequence: each term is the previous one plus the same number (common difference d)
  3, 7, 11, 15, ……  d = 4
  nth term: aₙ = a₁ + (n - 1)d
  sum of the first n terms: Sₙ = n × (a₁ + aₙ) ÷ 2
  (as a child Gauss worked out 1 + 2 + …… + 100 = 100 × 101 ÷ 2 = 5050)

  Example: a stack of logs, 20 on the bottom layer, one fewer on each layer above, 1 on top. How many in total?
    20 + 19 + …… + 1 = 20 × 21 ÷ 2 = 210 logs

Geometric sequence: each term is the previous one times the same factor (common ratio q)
  2, 6, 18, 54, ……  q = 3
  nth term: aₙ = a₁ × qⁿ⁻¹
  sum of the first n terms: Sₙ = a₁ × (qⁿ - 1) ÷ (q - 1)  (q ≠ 1)

  Example: 1 grain of wheat on the first square of a chessboard, doubling on each square; the 64 squares hold
    1 + 2 + 4 + …… + 2⁶³ = 2⁶⁴ - 1 ≈ 1.8 × 10¹⁹ grains,
    far more than the whole world's wheat harvest over several centuries
  → the power of exponential growth (see 7.1)
```

### 3.7 Rules for powers and roots

```
aᵐ × aⁿ = aᵐ⁺ⁿ        2³ × 2² = 2⁵ = 32
aᵐ ÷ aⁿ = aᵐ⁻ⁿ        10⁵ ÷ 10² = 10³
(aᵐ)ⁿ = aᵐⁿ           (3²)³ = 3⁶ = 729
(ab)ⁿ = aⁿbⁿ
a⁰ = 1 (a ≠ 0)
a⁻ⁿ = 1 ÷ aⁿ          2⁻³ = 1/8
a^(1/n) = ⁿ√a         8^(1/3) = 2 (cube root)
a^(m/n) = (ⁿ√a)ᵐ      4^(3/2) = 2³ = 8

√(ab) = √a × √b       √50 = √25 × √2 = 5√2 ≈ 7.07
⚠️ √(a + b) ≠ √a + √b  √(9 + 16) = 5, not 3 + 4 = 7
```

---

## 4. Geometry

### 4.1 Pythagoras' theorem

```
In a right-angled triangle, the sum of the squares of the two shorter sides
equals the square of the hypotenuse:
  a² + b² = c²

Common whole-number sets: 3-4-5, 5-12-13, 6-8-10, 8-15-17

Uses:
- Laying out right angles (the 3-4-5 rope, see the measurement chapter)
- Finding the third side from two: a 5 m ladder with its foot 3 m from the wall
  reaches √(25-9) = 4 m high
- Checking that house foundations are square: measure the two diagonals;
  if they are equal, it is a rectangle
```

### 4.2 Angles and triangles

```
- A full turn = 360°, a straight angle = 180°, a right angle = 90°
- The angles of a triangle add up to 180°
- The angles of a polygon add up to (number of sides - 2) × 180°
- Similar triangles: same shape, different size, corresponding sides in proportion
  → measuring heights by shadows and the width of a river
    (see the measurement chapter)
```

### 4.3 Circles and π

```
π (pi) = circumference of a circle ÷ diameter ≈ 3.14159
  Zu Chongzhi's approximation 355/113 ≈ 3.1415929 is very accurate
  For rough work use 3.14 or 22/7

Circumference = 2πr = πd
Area = πr²

Measure π yourself: wrap a cord once round a cylinder (a bucket) to measure the
  circumference, measure the diameter, and divide
```

### 4.4 Area formulas

| Shape | Area | Notes |
|------|------|------|
| Rectangle | length × width | |
| Square | side² | |
| Triangle | base × height ÷ 2 | The height is the perpendicular distance from the apex to the base |
| Triangle (three sides known) | √(p(p-a)(p-b)(p-c)) | Heron's formula, p = (a+b+c)/2 |
| Parallelogram | base × height | |
| Trapezium | (top + bottom) × height ÷ 2 | |
| Circle | πr² | |
| Ellipse | πab | a and b are the two semi-axes |

```
Irregular fields: divide into several triangles, measure the three sides of each,
work out each area with Heron's formula, and add them up
```

### 4.5 Volume formulas

| Solid | Volume | Surface area |
|------|------|--------|
| Cuboid | length × width × height | 2(lw + lh + wh) |
| Cylinder | πr²h | 2πr² + 2πrh |
| Cone | πr²h ÷ 3 | |
| Pyramid | base area × height ÷ 3 | |
| Sphere | 4πr³ ÷ 3 | 4πr² |

```
Uses:
- How much a granary, pond or water jar holds: 1 m³ = 1000 L
- How much grain or sand is in a conical heap: measure the circumference
  of the base and the height,
  r = circumference ÷ 2π, volume = πr²h ÷ 3
- Timber volume, quantities of brick and stone

Note: double the dimensions and the area becomes 4 times, the volume 8 times
  (which is why a big pot loses heat more slowly than a small one, and big animals
   stand cold better than small ones)
```

![Common area and volume formulas: rectangle, triangle, parallelogram, trapezium, circle; cuboid, cylinder, cone, sphere; capacity of a water jar, a conical grain heap and scaling up](../../images/area-volume.svg)

*Figure: the "height" of a triangle, parallelogram and trapezium is always the perpendicular distance; a cone is 1/3 of a cylinder with the same base and height. Measure the dimensions in m to get m³; 1 m³ = 1000 L. For a conical grain heap, measure the base circumference C and the height h; r = C ÷ 2π*


### 4.6 Ruler-and-compass constructions: only a straightedge and compasses (or a cord and stakes)

Geometric constructions work just as well in the field: replace the compasses with a cord tied between two stakes.

```
1. Perpendicular bisector of a segment (finding the midpoint, drawing a perpendicular):
   with the ends A and B as centres, draw arcs with the same radius, more than half the length;
   the arcs cross on either side of the segment at C and D; join C and D: this is the perpendicular bisector of AB

2. Perpendicular through a point P on a line:
   with P as centre draw an arc cutting the line at A and B, then construct the perpendicular bisector of AB

3. Bisecting an angle:
   with the vertex as centre draw an arc cutting the two sides at A and B;
   with A and B as centres and the same radius draw arcs crossing at C;
   the line from the vertex to C is the angle bisector

4. Regular hexagon: the radius of a circle equals the side of the inscribed regular hexagon,
   so stepping the compasses round the circle 6 times divides it equally
   → bisect again for a regular dodecagon; two perpendicular diameters give a square

5. Finding the centre (from part of an arc, e.g. an old wheel or well mouth):
   take three points A, B, C on the arc, construct the perpendicular bisectors of AB and BC; they meet at the centre
```

For setting out lines on the ground in practice see [Surveying and mapping](08-surveying-and-mapping.md).

### 4.7 Arc length, sectors and radians

```
Arc length and sector area for a central angle θ (in degrees):
  arc length = 2πr × θ ÷ 360
  sector area = πr² × θ ÷ 360

Radian: the central angle whose arc length equals the radius is 1 radian (rad)
  180° = π rad, 1 rad ≈ 57.3°
  In radians: arc length = r × θ, sector area = r²θ ÷ 2
  → the simplest formulas; in calculus and physics angles are always in radians

Common values: 30° = π/6, 45° = π/4, 60° = π/3, 90° = π/2, 360° = 2π

Example: a wheel of radius 0.5 m turns once, the cart moves 2π × 0.5 ≈ 3.14 m
  60 turns per minute → speed ≈ 188 m/min ≈ 11.3 km/h
```

### 4.8 Similarity and congruence

```
Congruent triangles: exactly the same shape and size. Tests (any one is enough):
  three sides equal (SSS); two sides and the included angle (SAS); two angles and the included side (ASA)
  → use: for a distance you cannot measure, build a congruent triangle where you can measure

Similar triangles: corresponding angles equal, corresponding sides in proportion
  area ratio = square of the side ratio; volume ratio (similar solids) = cube of the side ratio

Example (measuring the width of a river without crossing it):
  1. Stand on the bank at point A, directly opposite a tree T on the far bank
  2. Walk 40 m along the bank (perpendicular to AT) to B and drive in a stake
  3. Carry on in the same direction 10 m to C
  4. From C walk perpendicular to the bank, away from the river, until at D the stake B and the tree T are in line
  5. Measure CD, say 7.5 m
  Triangles ABT and CBD are similar: AT ÷ AB = CD ÷ CB
  river width AT = 40 × 7.5 ÷ 10 = 30 m
```

---

## 5. Trigonometry

In a right-angled triangle, one angle and one side are enough to work out the other sides. Used in surveying, building, navigation and astronomy.

### 5.1 Definitions

```
          hypotenuse
           /|
         /  | opposite
       / θ  |
      ───────
      adjacent

sin θ = opposite / hypotenuse
cos θ = adjacent / hypotenuse
tan θ = opposite / adjacent

sin²θ + cos²θ = 1
```

### 5.2 Special angles

| Angle | sin | cos | tan |
|------|-----|-----|-----|
| 0° | 0 | 1 | 0 |
| 30° | 0.5 | 0.866 | 0.577 |
| 45° | 0.707 | 0.707 | 1 |
| 60° | 0.866 | 0.5 | 1.732 |
| 90° | 1 | 0 | undefined |

### 5.3 Uses

```
Measuring height: standing 20 m from a tree, the angle up to the top of the tree is 30°;
  tree height ≈ 20 × tan30° + eye height = 20 × 0.577 + 1.6 ≈ 13 m

Slope: gradient = height ÷ horizontal distance = tan(angle of slope)
  A 1:3 slope ≈ 18.4°; a 45° slope = 1:1

Law of sines (any triangle): a / sin A = b / sin B = c / sin C
Law of cosines (any triangle): c² = a² + b² - 2ab × cos C
  (when C = 90° this is Pythagoras' theorem)
```

A protractor can be made from a paper protractor template or a semicircular wooden board, marked every 1°.


### 5.4 Solving any triangle: using the law of sines and the law of cosines

```
What is known                          Which to use
three sides                            law of cosines for the angles: cos C = (a² + b² - c²) ÷ 2ab
two sides and the included angle       law of cosines for the third side, then law of sines for the other angles
two angles and a side                  angle sum for the third angle, law of sines for the other sides
two sides and an angle opposite one    law of sines (there may be two solutions; draw a figure to decide)

Example 1 (distance between two points across an obstacle): from point C measure 50 m to A and 70 m to B,
  angle ∠C = 60° (there is a pond between A and B, so it cannot be measured directly)
  AB² = 50² + 70² - 2 × 50 × 70 × cos60°
      = 2500 + 4900 - 3500 = 3900
  AB ≈ 62.4 m

Example 2 (a point on the far bank): baseline AB = 100 m, at A measure ∠A = 70°, at B measure ∠B = 50°,
  target C on the far bank: ∠C = 180° - 70° - 50° = 60°
  AC = AB × sin B ÷ sin C = 100 × 0.766 ÷ 0.866 ≈ 88.5 m
  → this is "triangulation"; geodetic surveying and mapmaking depend on it
```

For triangulation in the field see [Surveying and mapping](08-surveying-and-mapping.md).

### 5.5 Common trigonometric identities

```
sin²θ + cos²θ = 1
tan θ = sin θ ÷ cos θ

Sum formulas:
  sin(A + B) = sin A cos B + cos A sin B
  cos(A + B) = cos A cos B - sin A sin B
Double-angle formulas:
  sin 2θ = 2 sin θ cos θ
  cos 2θ = cos²θ - sin²θ = 1 - 2sin²θ
Half-angle (often used to get a smaller angle from a known one):
  sin²(θ/2) = (1 - cos θ) ÷ 2

Complementary: sin(90° - θ) = cos θ
Negative angle: sin(-θ) = -sin θ, cos(-θ) = cos θ

Example: find sin 15° without tables
  sin 15° = sin(45° - 30°) = sin45°cos30° - cos45°sin30°
          = 0.707 × 0.866 - 0.707 × 0.5 ≈ 0.259

Use: deriving formulas, compiling your own trigonometric tables (working out other angles step by step from known ones),
  calculations for alternating current and vibration
```

### 5.6 Getting trigonometric values without a calculator

```
1. Draw and measure: draw a large right triangle (hypotenuse 1 m), measure the opposite and adjacent sides;
   accuracy about two significant figures
2. Work out from special angles with identities: get 15° from 30° and 45°, then 7.5° with the half-angle formula ……
3. Small-angle approximation (θ in radians): sin θ ≈ θ, tan θ ≈ θ, cos θ ≈ 1 - θ²/2
   Example: sin 3° ≈ 3 × π/180 ≈ 0.0524 (true value 0.0523)
   The error is very small for θ below about 10°
4. Series: sin x = x - x³/6 + x⁵/120 - ……,
   compute as many terms as the accuracy you need (see Higher mathematics – Taylor series)
```

---

## 6. Coordinates and functions

### 6.1 Coordinates

```
Draw two number lines at right angles on a plane (horizontal axis x,
vertical axis y); any point can then be described by a pair of numbers (x, y)

Uses: drawing maps and charts, turning geometry problems into algebra
```

### 6.2 Direct proportion and straight lines

```
y = kx + b
  k: the slope (how much y increases when x increases by 1)
  b: the value of y when x = 0

Example: 150 kg of fertiliser per hectare plus a base amount of 5 kg
  → total (kg) = 150 × area (ha) + 5
```

### 6.3 Parabolas

```
The graph of y = ax² + bx + c is a parabola
  - A thrown stone or a jet of water follows roughly a parabola
  - A mirror shaped like a paraboloid concentrates sunlight on one point
    (a solar cooker)
```

### 6.4 Drawing charts

```
✓ Draw the recorded data as a chart: time on the horizontal axis,
  yield / temperature / number of cases on the vertical axis
✓ The trend can be seen at a glance; patterns are much easier to spot
  than in a column of numbers
```

---

## 7. Exponents and logarithms

### 7.1 Exponential growth

```
After each period of time the amount is multiplied by the same factor:
  N = N₀ × (1 + r)ⁿ

Examples:
- Bacteria divide once every 20 minutes; 1 bacterium becomes
  2²⁴ ≈ 16.77 million after 8 hours
  (this is why leftovers must be refrigerated: food-poisoning bacteria
   multiply extremely fast)
- Population growth, the rise in cases early in an epidemic
- Compound interest: borrow 50 kg of grain at 10% interest a year;
  after 10 years you owe 50 × 1.1¹⁰ ≈ 130 kg

The "rule of 70": growing at r% per period, the amount doubles in about 70 ÷ r periods
  Growth of 7% a year → doubles in about 10 years
```

### 7.2 Exponential decay and half-life

```
After each period of time the amount halves:
  N = N₀ × (1/2)^(t ÷ T), where T is the half-life

Example: iodine-131 has a half-life of about 8 days;
  after 80 days (1/2)¹⁰ ≈ one thousandth is left
```

For protection from nuclear radiation see [Man-made disasters](../02-disaster-response/05-man-made-disasters.md).

### 7.3 Logarithms

```
The logarithm is the inverse of the exponent: if 10³ = 1000, then lg 1000 = 3
(lg is the logarithm to base 10)

Properties (they turn multiplication and division into addition and subtraction):
  log(a × b) = log a + log b
  log(a ÷ b) = log a - log b
  log(aⁿ) = n × log a

Useful values: lg 2 ≈ 0.301, lg 3 ≈ 0.477, lg 10 = 1

The natural logarithm ln has base e ≈ 2.71828;
change of base: logₐ b = ln b ÷ ln a

Historical importance: before computers, astronomers and engineers used
  log tables and slide rules to turn heavy multiplication and division
  into looking up tables and adding
```

---

## 8. The basic ideas of calculus

Calculus is the foundation of modern physics and engineering. Only the ideas and the most basic formulas are given here.

### 8.1 Derivatives: how fast something changes

```
Derivative = rate of change at an instant
  - The derivative of position with respect to time = velocity
  - The derivative of velocity with respect to time = acceleration
  - The derivative at a point on a curve = the slope of the tangent at that point

Basic formulas:
  (constant)' = 0
  (xⁿ)' = n × xⁿ⁻¹
  (eˣ)' = eˣ
  (ln x)' = 1/x
  (sin x)' = cos x
  (cos x)' = -sin x

Use: finding maximums and minimums (where the derivative equals 0)
  Example: the rectangle of greatest area that a given length of fence
  can enclose → a square
```

### 8.2 Integrals: how much has accumulated

```
Integral = adding up a great many very small parts
  - Velocity integrated over time = distance travelled
  - The area under a curve

Basic formula: ∫ xⁿ dx = xⁿ⁺¹ ÷ (n+1) + C (n ≠ -1)

The fundamental theorem of calculus: integration and differentiation
  are inverse operations

Approximate method (when there is no formula): cut the area into many narrow strips,
  treat each as a trapezium, work out its area and add them up (the trapezium rule)
```

---

## 9. Probability and statistics

Deciding whether a medicine, a seed or a method "really works" depends on statistics.

### 9.1 Describing data

```
Mean: total ÷ number of values
Median: the middle value when they are put in order (not affected by extreme values)
  Example: 5 households hold 50, 60, 65, 75 and 1000 kg of grain
  Mean 250 kg (pulled up by one big household), median 65 kg
  (more typical of an ordinary household)

Standard deviation: how spread out the data are
  s = √[ Σ(each value - mean)² ÷ (number of values - 1) ]
```

### 9.2 The normal distribution

```
Many natural measurements (height, yield, measurement error) follow
a "bell-shaped" distribution:
  - About 68% of values lie within mean ± 1 standard deviation
  - About 95% lie within ± 2 standard deviations
  - About 99.7% lie within ± 3 standard deviations
```

### 9.3 Probability

```
Probability = number of favourable outcomes ÷ number of all possible outcomes
(when every outcome is equally likely)

Two events that do not affect each other both happening: multiply the probabilities
  Two coins both heads = 1/2 × 1/2 = 1/4
One or other of two events that cannot happen together: add the probabilities

Expected value = Σ(each outcome × its probability)
  Used to compare the average return of different choices
```

### 9.4 Common mistakes

```
❌ Sample too small: one person getting better after taking a herb does not
   show that the herb works
❌ Correlation is not causation: ice-cream sales and drownings rise together;
   the cause is summer
❌ Survivorship bias: you only hear from the people who say "this method worked";
   those for whom it failed never get to speak
❌ No control group: many illnesses get better on their own
```

For designing controlled experiments see [Measurement and scientific method – the scientific method](00-measurement-and-scientific-method.md#1-the-scientific-method).


### 9.5 Permutations and combinations

```
Multiplication principle: if a task has several steps, each with a number of ways, total ways = product of the ways for each step
  Example: 3 staple foods × 4 vegetables = 12 combinations

Permutations (order matters): choose k of n and arrange them in a row
  A(n, k) = n × (n-1) × …… × (n-k+1)
  Example: choose a leader and a deputy from 10 people: 10 × 9 = 90 ways

Factorial: n! = n × (n-1) × …… × 1, 0! = 1
  5 people in a queue: 5! = 120 ways

Combinations (order does not matter): choose k of n
  C(n, k) = n! ÷ (k! × (n-k)!)
  Example: choose a group of 3 from 10 people: 10 × 9 × 8 ÷ (3 × 2 × 1) = 120 ways

Use: estimating how many possibilities there are, whether a draw is fair, how hard a password is to guess
  4-digit numeric code: 10⁴ = 10000 possibilities; 6 digits: 1 million
```

### 9.6 Conditional probability: how to read a test result

```
A disease affects 1% of a population; the test's accuracy:
  probability that a sick person tests positive 90% (10% missed)
  probability that a healthy person tests positive 5% (5% false positives)
Someone tests positive. How likely is it that they really have the disease?

Take 1000 people:
  10 sick → 9 positive
  990 healthy → 990 × 5% ≈ 50 positive
  about 59 positive in total, only 9 really sick
  → probability that a positive person is really sick ≈ 9 ÷ 59 ≈ 15%

Conclusions:
- When a disease is rare, most positives are false alarms even if the test is "fairly accurate"
- So a positive screening result must be retested and judged together with symptoms, not on one result alone
- This is the idea of "Bayes' theorem": a conclusion must take into account both the test's accuracy and how common the thing was to begin with
```

---

## 10. Practical algorithms

### 10.1 Square roots by hand (the Babylonian method)

```
To find √a: first guess any number x, then calculate again and again
  new x = (x + a ÷ x) ÷ 2

Example: √10, guess x = 3
  (3 + 10/3) ÷ 2 = 3.1667
  (3.1667 + 10/3.1667) ÷ 2 = 3.1623
  Already very close to the true value 3.16228
```

### 10.2 Greatest common divisor (Euclid's algorithm)

```
Finding the greatest common divisor of 48 and 18:
  48 ÷ 18 = 2 remainder 12
  18 ÷ 12 = 1 remainder 6
  12 ÷ 6 = 2 remainder 0 → the greatest common divisor is 6

Uses: simplifying fractions, sharing out in proportion
```

### 10.3 Finding primes (the sieve)

```
1. Write out 2 to 100
2. 2 is prime; cross out every multiple of 2
3. The next number not crossed out, 3, is prime; cross out every multiple of 3
4. Repeat; the numbers left are all prime
```

### 10.4 Binary

```
Count using only 0 and 1, carrying at two:
  1 = 1, 2 = 10, 3 = 11, 4 = 100, 13 = 1101 (8+4+1)

Importance: a switch or a circuit has only two states, "on" and "off";
  binary is the basis of every computer
```

---

## 11. Logic and proof

The biggest difference between mathematics and other knowledge: its conclusions are **proved**, not believed after a few observations. Learning how proofs work is also learning how to check whether a piece of reasoning is sound.

### 11.1 Propositions and reasoning

```
Proposition: a statement that can be judged true or false. "All primes are odd" is false (2 is prime)

"If P, then Q":
  Statement: if it rains, the ground is wet               (true)
  Converse: if the ground is wet, it has rained           (not necessarily; water may have been spilt)
  Inverse: if it does not rain, the ground is not wet     (not necessarily)
  Contrapositive: if the ground is not wet, it did not rain (true)
  → a statement and its contrapositive are true or false together; do not assume the converse is true

Counterexample: to overturn "all …… are ……", one counterexample is enough
  to prove "all …… are ……", no number of examples is enough; it must be proved
```

### 11.2 Methods of proof

```
1. Direct proof: reason step by step from known facts to the conclusion
   Example: the sum of two odd numbers is even
   Odd numbers can be written 2p + 1 and 2q + 1; sum = 2p + 2q + 2 = 2(p + q + 1), which is even

2. Proof by contradiction: assume the conclusion is false and derive a contradiction
   Example: there are infinitely many primes (Euclid)
   Suppose there are only finitely many primes: p₁, p₂, ……, pₖ
   Let N = p₁ × p₂ × …… × pₖ + 1
   N divided by any pᵢ leaves remainder 1, so N's prime factors are not among these primes → contradiction

   Example: √2 cannot be written as a fraction
   Suppose √2 = a/b (in lowest terms); then a² = 2b², so a is even;
   let a = 2c, then b² = 2c², so b is even too → contradicts "lowest terms"

3. Mathematical induction: proving something for all positive integers
   (1) prove it holds for n = 1
   (2) prove: if it holds for n = k, it also holds for n = k + 1
   → like pushing over the first domino, all the rest fall
   Example: 1 + 2 + …… + n = n(n + 1)/2
   For n = 1, 1 = 1 ✓; assume it holds for k, add k + 1:
   k(k+1)/2 + (k+1) = (k+1)(k+2)/2 ✓
```

### 11.3 The axiomatic method: Euclid's Elements

```
Around 300 BC Euclid started from a few self-evident axioms
(such as "a straight line can be drawn between any two points", "all right angles are equal"),
derived several hundred geometric theorems, and wrote them up as the Elements, used as a textbook for over two thousand years

Significance:
- Accept a small number of premises and everything else can be derived; nothing needs memorising by rote
- Every step of reasoning can be checked, so errors can be found
- This method of "start from premises, proceed rigorously step by step" was later applied by Newton to physics,
  and was also used to write laws and constitutions

China's ancient Nine Chapters on the Mathematical Art (compiled around the 1st century AD) took another path:
  arranged by practical problems (fields, grain, engineering works, taxes), giving algorithms;
  its method for solving systems of equations (fangcheng) and its use of negative numbers came many years before Europe
→ the two traditions each have strengths: one stresses proof, the other algorithms
```

For arguments, fallacies, syllogisms, truth tables and how to find causes see [Logic](10-logic.md); for where the thinking tools came from see [Evolution of thought and political institutions – thinking tools](../09-advanced-science-and-engineering/10-evolution-of-thought-and-political-institutions.md#13-thinking-tools-how-to-tell-right-from-wrong).

---

## Related chapters

- ⏮️ [Measurement and scientific method](00-measurement-and-scientific-method.md) - units, measuring, controlled experiments
- ⏭️ [Physics](02-physics.md) - mathematics applied to mechanics, heat and electricity
- ⏭️ [Chemistry](03-chemistry.md) - chemical calculations, concentration
- 🔗 [Long-term Shelter](../07-everyday-living-skills/05-long-term-shelter.md) - measuring and calculating when building a house
- 🔗 [Surveying and mapping](08-surveying-and-mapping.md) - triangulation, setting out lines
- 🔗 [Higher mathematics](../09-advanced-science-and-engineering/04-higher-mathematics.md) - calculus, analytic geometry and vectors, linear algebra, statistical inference
- 🔗 [Education and knowledge preservation](../07-everyday-living-skills/12-education-and-knowledge-preservation.md) - how to teach children reading and arithmetic

---

**Remember: mathematics is the one kind of knowledge that does not change with time or place. Once you have learned it, you can work out other knowledge again anywhere.**
