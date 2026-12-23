# Logic

> **Knowledge can be copied and tools can be salvaged, but whether a conclusion really stands up is something you have to judge for yourself. Logic is the study of exactly this: what kind of reasons truly support what kind of conclusion**

## ⚠️ What this chapter covers

```
This chapter covers:
1. Arguments: how to find the premises and the conclusion, how to take a passage apart and check it
2. Language: ambiguity, vagueness and definition; common fallacies
3. Deduction: categorical propositions and syllogisms, truth tables, rules of inference, quantifiers
4. Induction: analogy, five methods for finding causes, framing and testing hypotheses, probability
5. Exercises with answers, ready to use for teaching

Please note:
- Logic only tells you "if the premises are true, does the conclusion hold?";
  whether the premises are in fact true depends on observation, measurement and experiment
- Correct reasoning is not the same as safety. Judgements about medicines, wild plants, mushrooms
  and drinking water must not rest on reasoning alone: follow the relevant chapters, and see a professional whenever you can
- Learn logic to make fewer mistakes yourself, not to win quarrels
```

**Reference book**: the scope and order of this chapter follow the framework of the textbook *Introduction to Logic* by Irving Copi, Carl Cohen and others (first published 1953, revised many times): language and arguments first, then deduction, then induction. The text and examples were written afresh for this handbook and are only a small fraction of the length of the book; **if you can find the original, keep a copy: it has a great many exercises**.

How this divides with other chapters: methods of mathematical proof (contradiction, mathematical induction, axioms) are in [Mathematics – Logic and proof](01-mathematics.md#11-logic-and-proof); carrying out logic with circuits is in [Computing and information – Logic and circuits](../09-advanced-science-and-engineering/08-computing-and-information.md#3-logic-and-circuits); how to run a controlled experiment is in [Measurement and scientific method](00-measurement-and-scientific-method.md#1-the-scientific-method).

---

## 1. Basic ideas of reasoning

### 1.1 Arguments: premises and conclusions

```
An argument = a set of statements, some of which (the premises) are used to support another (the conclusion)

Example: This well is only 10 m from the latrine, (premise 1)
         a well must be at least 30 m from a latrine, (premise 2)
         so this well is in the wrong place. (conclusion)

Words that signal a conclusion: so, therefore, thus, which shows, it follows that, then
Words that signal a premise: because, since, given that, the reason is, according to

The conclusion does not always come last:
  "We must guard against frost tonight, because it is clear and calm and it was already down to 4°C at dusk"
  → the conclusion is the first clause
```

Not every passage is an argument. A plain account, an order, a question or an exclamation does not use reasons to support anything, so there is no reasoning to be right or wrong.

```
An argument is not the same as an explanation:
- Argument: uses known facts to persuade you of something not yet certain
  "The ground is wet, so it rained last night" (you do not know whether it rained)
- Explanation: everyone already knows the thing; it says why it happened
  "The ground is wet because it rained last night" (you can already see the wet ground)
→ To tell them apart, ask: which statement does the speaker want me to believe?
```

### 1.2 Deduction and induction

| | Deduction | Induction |
|---|------|------|
| Claim | If the premises are true, the conclusion is **necessarily** true | If the premises are true, the conclusion is **probably** true |
| Judged as | Valid or invalid, nothing in between | Strong or weak, a matter of degree |
| New information | Adding premises never affects validity | One new fact may overturn the conclusion |
| Example | All animals that have suckled young are female; this sheep has suckled young; so it is female | The several dozen goats I have seen all had horns; so the next goat probably has horns too |

The everyday saying that "deduction goes from the general to the particular, induction from the particular to the general" is not accurate. The key difference is **whether the conclusion is necessary or only probable**.

### 1.3 Valid, true, sound

These are the most important ideas in logic, and the most easily confused.

```
True, false: said of a statement (a proposition)
Valid, invalid: said of the form of the reasoning
  valid = it is impossible for the premises all to be true and the conclusion false
Sound = the reasoning is valid and all the premises are true
```

| Example | Premises | Reasoning | Conclusion |
|------|------|------|------|
| All fish live in water; carp are fish; so carp live in water | True | Valid | True (sound) |
| Everything that conducts electricity is a metal; graphite conducts electricity; so graphite is a metal | First is false | **Valid** | False |
| All birds can fly; sparrows can fly; so sparrows are birds | First is false (ostriches cannot fly) | **Invalid** | True (by luck) |
| All cattle are animals; all sheep are animals; so all cattle are sheep | True | Invalid | False |

```
Three useful lessons:
1. A true conclusion does not show that the reasoning was correct (row 3)
2. Valid reasoning does not show that the conclusion is true (row 2)
3. Valid reasoning with a false conclusion → at least one premise is false
   → this is the basis for testing hypotheses (see section 12)

So checking an argument means asking two separate questions:
  ① Are the premises all true?   ② Even if they are, does the conclusion follow?
```

---

## 2. Taking a passage apart

### 2.1 Steps

```
1. Find the conclusion: what exactly does the speaker want me to believe or do?
2. Find the premises: what reasons are given? Number them
3. Supply the premises left unsaid
   Example: "He is an outsider, keep an eye on him" → leaves out "outsiders are all unreliable"
   → once it is said aloud, the problem is often found right there
4. Draw how the premises support the conclusion
5. Check whether each premise is true and whether each step of reasoning holds

Principle of charity: when a speaker's words can be taken several ways, take the most reasonable one and fill gaps accordingly.
  First state the other side's reasons more clearly than they did themselves, then argue against them
```

### 2.2 Argument maps

```
Example: "①This well is only 10 m from the latrine, while ②a well is only safe at least 30 m from a latrine.
          And ③all three families who drank from it last week have diarrhoea. So ④this well water must not be drunk as it is.
          So ⑤boil it before drinking."

① and ② support ④ only when taken together (neither is any use alone)
③ supports ④ on its own
④ then supports ⑤; an unstated premise ⑥ "boiling kills the germs in water" is left out here
```

![Argument map: ① and ② together support ④, ③ supports ④ on its own, and ④ with the unstated premise ⑥ supports ⑤](../../images/argument-map.svg)

*Figure: with premises that work together, knocking out one breaks the link; with independent premises, knocking out one leaves the others*

```
What the map is good for:
- Premises that depend on each other (①②): if one fails, that support is broken
- Independent premises (③): refute one and the rest remain
- When a dispute is going nowhere, draw the map on the board; both sides often find they are arguing over the same arrow

Note: refuting the reasons for ④ does not mean the water is clean; the reasons may fail and the conclusion still be true
```

Boiling kills the common germs but does not remove heavy metals, pesticides or toxins; see [Water sources and supply](../07-everyday-living-skills/10-water-supply.md).

---

## 3. Language and definition

### 3.1 A sentence can serve several purposes

```
Stating: "There are 2 t of wheat left in the granary"  → true or false, can be checked
Expressing feeling: "What a lazy lot!"                 → neither true nor false; only shows the speaker's mood
Directing: "Shut the door"                             → neither true nor false; only reasonable or not

The same thing in different words carries different feelings:
  storing grain / hoarding grain     sticking to principle / being stubborn     redistributing / robbing
→ Before discussing, replace loaded words with neutral ones and see how much of the reason is left
```

### 3.2 First find out whether you disagree about facts or about words

```
About facts: "Are there still 2 t of grain in the store?" → go and measure
About attitudes: everyone agrees only 2 t are left, but some want to save the seed first and others to eat first
        → no measuring will settle this; discuss aims and trade-offs
About words: "Do people staying here temporarily count as 'villagers'?"
        → the two sides agree on the facts, but define "villager" differently
        → define the word first, or simply say it another way: "Can people who have lived here 30 days share the grain?"

Ambiguity: one word has several meanings (example: a river "bank", a "bank" for money)
Vagueness: only one meaning, but no clear boundary (examples: "heavy rain", "not far", "a suitable amount")
  → in rules, prescriptions and instructions, replace vague words with numbers
```

### 3.3 What definitions are for

| Kind | What it does | Example |
|------|--------|------|
| Stipulative | Gives a meaning to a new word or symbol; neither right nor wrong | "In this table group A means households 1-15" |
| Lexical (dictionary) | Reports how people normally use the word; can be right or wrong | "Widower: a man whose wife has died" |
| Precising | Draws a boundary for a vague word | "Fever: armpit temperature of 37.3°C or above" |
| Theoretical | Uses a theory to say what something essentially is | "Acid: a substance that can give up hydrogen ions" |
| Persuasive | Uses a definition to sway attitudes; be on guard | "Tax is legalised robbery" |

### 3.4 How to make a good definition

```
The commonest method: genus + difference
  the thing defined = the larger class it belongs to + what sets it apart from others in that class
  Examples: blast furnace = a furnace for smelting iron (genus) + charged from the top and tapped continuously (difference)
            triangle = a plane figure (genus) + enclosed by three line segments joined end to end (difference)

Five tests:
1. Give essential features, not accidental ones
   ✗ "Hammer: the second tool from the left on the wall"
2. Do not go in a circle
   ✗ "Poison: a poisonous drug"
3. Neither too broad nor too narrow
   ✗ too broad: "Knife: a tool that can cut things" (so can saws and scissors)
   ✗ too narrow: "Knife: a piece of iron for cutting vegetables" (stone and ceramic knives are knives too)
4. No vague or figurative language
   ✗ "Bread: the staff of life"
5. Do not define negatively when you can define positively
   ✗ "Metal: something that is neither wood nor stone"
   (some words are negative by nature, such as "blind: unable to see"; that is not a fault)

You can also give examples or simply point, which helps with children and with people who do not share your language;
but examples are limited and people may catch the wrong point: point at a white sheep and say "sheep",
and they may think "sheep" means "white" → give several examples that differ
```

---

## 4. Common fallacies

A fallacy is reasoning that **looks convincing but does not hold**. Recognising what they look like is more useful than memorising definitions.

### 4.1 The reason has nothing to do with the conclusion

| Name | What it looks like | Example |
|------|------------|------|
| Appeal to the crowd | Everyone does it, so it is right | "The whole village pickles it this way, it will be fine" |
| Appeal to emotion | Pity or anger in place of reasons | "He works so hard, there can be no mistake in his accounts" |
| Red herring | Drags in something else | Asked why grain is missing, answers "Look how much work I did on the canal last year" |
| Straw man | Distorts what was said, then refutes that | "Test the water first" → "You just want everyone to die of thirst" |
| Personal attack | Ignores the reason, attacks the speaker | "He can't even read, what does he know about farming" |
| You do it too | Dodges by saying the other does wrong as well | "You smoke yourself, who are you to say smoking is harmful" |
| Appeal to force | Punishment in place of reasons | "Say the accounts are wrong once more and you get no grain next month" |
| Missing the point | The reasons support a different conclusion | "Many tools have gone missing, so Xiao Wang should be punished" (nothing said about what this has to do with Xiao Wang) |

```
Be clear about this:
- A speaker's character or interests can be a reason to "check a bit further",
  but cannot prove that what they say is wrong
- Whether a witness is honest and could see clearly is relevant; asking that is not a personal attack
```

### 4.2 The reason is relevant but too weak

| Name | What it looks like | Example |
|------|------------|------|
| Appeal to ignorance | Not proved false, so true (or the reverse) | "Nobody can prove this plant is poisonous, so it can be eaten" ☠️ |
| Improper authority | The person quoted does not know the field, or the field disagrees | "The best blacksmith in the village says this medicine works" |
| False cause | One thing followed another, so it was caused by it | "Three days after drinking the charm water my cold was gone, so charm water works" |
| Slippery slope | Says a first step must lead to the worst result, without giving reasons | "Lend one hoe today and tomorrow they will empty the house" |
| Hasty generalisation | Sample too small or biased | "I tried two seeds and both sprouted, so this batch is fine" |

```
Two reasonable exceptions:
- If you searched properly and ought to have found it but did not, "not found" is itself evidence
  Example: the whole granary was checked by the set method and no rat droppings or holes were found
- Where safety is at stake, the burden of proof is on whoever claims "it is safe".
  Treat unknown plants and mushrooms as poisonous, and wires that have not been checked as live
```

### 4.3 Something is hidden in the premises

| Name | What it looks like | Example |
|------|------------|------|
| Accident | Forces a general rule onto a special case | "He was promised his knife back, so he must have it even though he is raging and attacking people" |
| Complex question | The question already contains something unproved | "Where did you hide the grain you stole?" |
| Begging the question | Uses the conclusion to prove the conclusion | "What he says is true, because he never lies" |
| False dilemma | Offers only two choices when there are more | "Either you obey me or we all starve" |

### 4.4 The meaning changes along the way

| Name | What it looks like | Example |
|------|------------|------|
| Equivocation | The same word means different things in different places | "The law says people are equal; these two are not equal in strength; so the law is wrong" |
| Amphiboly | The sentence can be read two ways | "The leader of the first team and the second team came" (one person, or several?) |
| Accent | Quoting out of context or shifting the stress | Original: "Do not use without a doctor's guidance"; quoted as "a doctor's guidance … use" |
| Composition | What is true of the parts is assumed true of the whole | "Each log is light, so the log cabin is light" |
| Division | What is true of the whole is assumed true of the parts | "This village is rich, so every family in it is rich" |

```
☠️ Ambiguity is most dangerous in giving and preparing medicines:
  "three times a day, two tablets each time" and "three times a day, two tablets" may be read as different doses
  → write doses as: how many mg each time, how many hours apart, at most how many mg a day
```

---

## 5. Categorical propositions

### 5.1 Four basic forms

Aristotle found that the sentences in many arguments can be put into four standard forms, each about the relation between two classes (subject S and predicate P):

| Code | Form | Name | Example |
|------|------|------|------|
| A | All S are P | Universal affirmative | All wells are covered |
| E | No S are P | Universal negative | No wells are covered |
| I | Some S are P | Particular affirmative | Some wells are covered |
| O | Some S are not P | Particular negative | Some wells are not covered |

```
"Some" = at least one, possibly all
  "Some seeds sprouted" does not mean "some seeds did not sprout"

⚠️ "All … are not …" is easily misread; say which one you mean:
  No well is safe to drink from           → E: not a single one
  Not every well is safe to drink from    → O: at least one is not
```

![The four categorical propositions: A, E, I and O drawn with two circles; shading means nothing is there, a cross means at least one is there; diagonal pairs contradict each other](../../images/categorical-propositions.svg)

*Figure: shading = empty, cross = at least one; of the two statements on a diagonal, exactly one is true*

### 5.2 Contradiction: how to deny a statement correctly

```
A and O contradict each other, and so do E and I: exactly one of each pair is true

The denial of "all the wells have been disinfected" is:
  ✓ at least one well has not been disinfected
  ✗ none of the wells has been disinfected (this is E, which can be false together with A)

→ to overturn "all … are …", one counterexample is enough
→ to overturn "no … are …", one example is enough
→ to overturn "some … are …", you must check every single one
```

Traditional logic has three further relations: A and E cannot both be true (contraries), I and O cannot both be false (subcontraries), and if A is true then I is true (subalternation). All of them assume first that things of class S really exist. Modern logic does not assume this:

```
"Everyone who steals seed grain will be punished" does not say anyone actually stole any
→ universal statements (A, E) only say "there is no exception"; they do not promise that such things exist
→ only particular statements (I, O) say "there is at least one"
→ so modern logic keeps only the contradictions on the diagonals,
  and you cannot go straight from "all S are P" to "some S are P"
```

### 5.3 Does saying it another way change the meaning

| Operation | A All S are P | E No S are P | I Some S are P | O Some S are not P |
|------|------------|------------|------------|--------------|
| Conversion: swap subject and predicate | ✗ | ✓ No P are S | ✓ Some P are S | ✗ |
| Obversion: change the quality, make the predicate "non-P" | ✓ No S are non-P | ✓ All S are non-P | ✓ Some S are not non-P | ✓ Some S are non-P |
| Contraposition: swap and put "non-" on both | ✓ All non-P are non-S | ✗ | ✗ | ✓ Some non-P are not non-S |

```
The commonest mistake: simply converting A
  "All poisonous mushrooms are unfit to eat" is not "all mushrooms unfit to eat are poisonous"
  "All tetanus patients have a tight jaw" is not "everyone with a tight jaw has tetanus"
```

### 5.4 Distribution: does it speak of the whole class

```
If a proposition says something about every member of a class, that term is "distributed"

        Subject S        Predicate P
A       distributed      undistributed
E       distributed      distributed
I       undistributed    undistributed
O       undistributed    distributed

To remember: universals distribute the subject, negatives distribute the predicate
You need this for testing syllogisms in the next section
```

---

## 6. Syllogisms

### 6.1 Structure

```
A syllogism = two premises + one conclusion, with three terms in all, each appearing twice

  All shallow wells (M) are easily polluted sources (P)          major premise
  All hand-dug wells (S) are shallow wells (M)                   minor premise
  So all hand-dug wells (S) are easily polluted sources (P)      conclusion

  P major term: predicate of the conclusion       S minor term: subject of the conclusion
  M middle term: appears only in the premises, and links S with P
```

The position of the middle term gives four "figures"; adding the types of the three statements gives every syllogism a code. The example above is AAA in the first figure, written AAA-1.

| | Figure 1 | Figure 2 | Figure 3 | Figure 4 |
|---|--------|--------|--------|--------|
| Major premise | M — P | P — M | M — P | P — M |
| Minor premise | S — M | S — M | M — S | M — S |

### 6.2 Testing with three circles

This way of drawing was put forward by the Englishman Venn in 1880; it needs no memorised rules and children can learn it too:

```
1. Draw three overlapping circles: S, P, M
2. Draw in the two premises only, universal ones first, then particular ones
   - universal: shade the area where it says "there is nothing"
   - particular: put a cross in the area where it says "there is at least one";
     if it could fall in either of two areas, put the cross on the line between them
3. See whether the conclusion is already in the drawing
   - already there → valid
   - you would have to add something → invalid
```

![Testing syllogisms with Venn diagrams: left AAA-1 valid, middle AAA-2 invalid, right AII-1 valid](../../images/syllogism-venn.svg)

*Figure: left and right, once the two premises are drawn the conclusion is already there; in the middle one the relation of S to P is still open, so nothing follows*

```
The mistake in the middle is extremely common in life:
  Everyone with influenza has a fever
  He has a fever
  So he has influenza   ✗ (fever has many causes)
```

### 6.3 Six rules

| Rule | Name when broken | Example |
|------|--------------|------|
| 1. Exactly three terms, with the same meaning throughout | Four terms | A word changes meaning along the way |
| 2. The middle term is distributed at least once | Undistributed middle | The influenza example above |
| 3. A term distributed in the conclusion must be distributed in the premises | Illicit major or minor | All blacksmiths understand fire; no carpenters are blacksmiths; so no carpenters understand fire ✗ |
| 4. The premises must not both be negative | Exclusive premises | No fish are birds; no birds are cattle; so … nothing follows |
| 5. If one premise is negative the conclusion must be negative | Affirmative conclusion from a negative premise | No fish are birds; all carp are fish; so carp are birds ✗ |
| 6. If both premises are universal the conclusion must not be particular | Existential fallacy | Only modern logic has this rule (see 5.2) |

A syllogism that obeys all six is valid. Of the 256 combinations only these 15 are valid:

```
Figure 1: AAA  EAE  AII  EIO
Figure 2: AEE  EAE  AOO  EIO
Figure 3: AII  IAI  EIO  OAO
Figure 4: AEE  IAI  EIO

(traditional logic assumes every class has members, and accepts 9 more)
```

### 6.4 Syllogisms in everyday language

```
Enthymeme: one statement is left out
  "He has never stood night watch, he can't be watch leader"
  → leaves out "every watch leader must have stood night watch"
  → what really needs discussing is often the statement left out

Chain: several syllogisms joined end to end
  All A are B; all B are C; all C are D; so all A are D
  → if one link in the middle breaks, the whole chain breaks

Rewriting in standard form:
  "Only registered people may draw tools" → all who may draw tools are registered people
     (not "all registered people may draw tools")
  "Everyone works except the injured"     → all who are not injured must work
     (usually it also implies: the injured need not work)
  "Whoever … must …", "there is no … that is not …" → all … are …
```

### 6.5 Disjunctive and hypothetical arguments and dilemmas

```
Disjunctive syllogism: either P or Q; not P; so Q        ✓
  Example: the power is off either because the main switch tripped or because the outside line broke; the switch has not tripped; so the line is broken
  → the premise must list every possibility, otherwise it is a "false dilemma"

Hypothetical syllogism: if P then Q; if Q then R; so if P then R    ✓

Dilemma:
  If it is dry, the low fields give a crop; if it is wet, the high fields give a crop;
  this year will be either dry or wet; so there will be a crop somewhere
  Three ways to answer one:
  - "go between the horns": point out a third possibility (neither dry nor wet)
  - "take it by a horn": point out that one of the "if … then …" statements is false
  - build an opposite dilemma against it (rhetoric only; it does not prove the other side wrong)
```

---

## 7. Symbolic logic: testing with truth tables

### 7.1 Five connectives

Let one letter stand for a whole sentence, and look only at how sentences are joined:

| Symbol | Read as | When true |
|------|------|--------------|
| ¬P | not P | P is false |
| P ∧ Q | P and Q | both true |
| P ∨ Q | P or Q | at least one true (both true also counts) |
| P → Q | if P then Q | true except when "P true and Q false" |
| P ↔ Q | P if and only if Q | both true or both false |

Different books write them differently: ¬ also as ~, ∧ also as · or &, → also as ⊃, ↔ also as ≡.

| P | Q | ¬P | P ∧ Q | P ∨ Q | P → Q | P ↔ Q |
|---|---|----|-------|-------|-------|-------|
| T | T | F | T | T | T | T |
| T | F | F | F | T | F | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |

```
Why does "if P then Q" count as true when P is false?
  I say "if it rains tomorrow, I will mend the roof". It does not rain;
  whether I mend it or not, I told no lie; only if it rains and I do not mend it have I broken my word
→ "if … then …" in logic only promises that "P true and Q false" does not happen;
  it does not say that P is the cause of Q
```

### 7.2 Turning everyday speech into symbols

| Everyday wording | Symbols | Note |
|----------|------|------|
| If P then Q; P is enough for Q | P → Q | P is a sufficient condition for Q |
| Q only if P; without P there is no Q | Q → P | P is a necessary condition for Q |
| Q unless P | ¬P → Q | the same as P ∨ Q |
| If not P then Q | ¬P → Q | also the same as P ∨ Q |
| P and Q are not both the case | ¬(P ∧ Q) | |
| Neither P nor Q | ¬P ∧ ¬Q | not the same as the row above! |

```
⚠️ "If" and "only if" differ by one word and mean exactly opposite things:
  "You may eat if you wash your hands": hands washed, you may certainly eat
  "You may eat only if you wash your hands": hands not washed, you certainly may not; washed, still not certain (the meal may not be ready)
Be sure to keep them apart when writing rules
```

### 7.3 Testing a piece of reasoning

```
Method: list every possible combination of true and false and look for a row where
        "the premises are all true and the conclusion is false". Found → invalid; none → valid
```

Testing "if P then Q; Q; so P":

| P | Q | Premise 1 P → Q | Premise 2 Q | Conclusion P | |
|---|---|------|------|------|---|
| T | T | T | T | T | |
| T | F | F | F | T | |
| F | T | T | T | **F** | ← counterexample, invalid |
| F | F | T | F | F | |

```
Four forms you must remember:
✓ Affirming the antecedent (modus ponens): if P then Q; P; so Q
✓ Denying the consequent (modus tollens): if P then Q; not Q; so not P
✗ Affirming the consequent: if P then Q; Q; so P
✗ Denying the antecedent: if P then Q; not P; so not Q

Example: if the fuse has blown (P), the lamp is off (Q)
  ✓ The lamp is on, so the fuse has not blown
  ✗ The lamp is off, so the fuse has blown (the bulb may have failed, or the power may be off)
  ✗ The fuse has not blown, so the lamp will be on
```

With n letters you need 2ⁿ rows: 8 rows for 3 letters, 32 for 5. With many letters, use the methods in the next section.

### 7.4 Always true, always false, and equivalent

```
Tautology: true whatever happens       P ∨ ¬P   "Tomorrow it will rain or it will not"
  → never wrong, but tells you nothing
Contradiction: false whatever happens  P ∧ ¬P
Contingent: sometimes true, sometimes false     most useful statements

Equivalent: two statements that are true and false in exactly the same rows; either can replace the other

De Morgan's laws (most used in writing rules and tracing faults):
  ¬(P ∧ Q) equals ¬P ∨ ¬Q    "not both are up to standard" = "at least one is not up to standard"
  ¬(P ∨ Q) equals ¬P ∧ ¬Q    "neither is up to standard"   = "both are below standard"
```

---

## 8. Derivation: reaching a conclusion step by step

### 8.1 Nine rules of inference

| Rule | Form |
|------|------|
| Modus ponens | P → Q, P ⊢ Q |
| Modus tollens | P → Q, ¬Q ⊢ ¬P |
| Hypothetical syllogism | P → Q, Q → R ⊢ P → R |
| Disjunctive syllogism | P ∨ Q, ¬P ⊢ Q |
| Constructive dilemma | (P → Q) ∧ (R → S), P ∨ R ⊢ Q ∨ S |
| Absorption | P → Q ⊢ P → (P ∧ Q) |
| Simplification | P ∧ Q ⊢ P |
| Conjunction | P, Q ⊢ P ∧ Q |
| Addition | P ⊢ P ∨ Q |

(⊢ is read "therefore".)

### 8.2 Ten rules of replacement

Equivalent expressions can replace each other, in any part of a formula:

```
Double negation:   P  =  ¬¬P
Commutation:       P ∨ Q  =  Q ∨ P           P ∧ Q  =  Q ∧ P
Association:       P ∨ (Q ∨ R)  =  (P ∨ Q) ∨ R      (likewise for ∧)
Distribution:      P ∧ (Q ∨ R)  =  (P ∧ Q) ∨ (P ∧ R)
                   P ∨ (Q ∧ R)  =  (P ∨ Q) ∧ (P ∨ R)
De Morgan:         ¬(P ∧ Q)  =  ¬P ∨ ¬Q      ¬(P ∨ Q)  =  ¬P ∧ ¬Q
Transposition:     P → Q  =  ¬Q → ¬P
Implication:       P → Q  =  ¬P ∨ Q
Equivalence:       P ↔ Q  =  (P → Q) ∧ (Q → P)
Exportation:       (P ∧ Q) → R  =  P → (Q → R)
Tautology:         P  =  P ∨ P               P  =  P ∧ P
```

### 8.3 Example

```
Given:
1. If the well water is polluted, we must boil it or switch source    W → (B ∨ S)
2. If we switch source, people must be sent to carry water            S → T
3. Without fuel we cannot boil                                        ¬F → ¬B
4. The well water is polluted                                         W
5. There is no fuel                                                   ¬F
To prove: people must be sent to carry water                          T

Derivation:
6. B ∨ S      from 1, 4, modus ponens
7. ¬B         from 3, 5, modus ponens
8. S          from 6, 7, disjunctive syllogism
9. T          from 2, 8, modus ponens     proved

Every step names the lines and the rule used, so that others can check it line by line
```

### 8.4 Two labour-saving methods

```
Conditional proof: to prove "if P then Q"
  → assume P, derive Q, then drop the assumption and write P → Q

Indirect proof (reduction to absurdity): to prove P
  → assume ¬P, derive a contradiction (R ∧ ¬R), so P holds
  Example: given P → Q and P → ¬Q. Assume P: we get both Q and ¬Q, a contradiction
      → so ¬P
```

### 8.5 What if you cannot derive it

You may not have found the way, or it may be invalid to begin with. To prove it invalid, one assignment of true and false that makes "the premises all true and the conclusion false" is enough:

```
Example: if the granary leaks, the grain goes mouldy (L → M); the grain has gone mouldy (M); so the granary leaks (L)
  let L = false, M = true: both premises true, conclusion false → invalid
  (a real counterexample: the grain was not dried enough before storing)

→ giving one concrete counterexample is the quickest and most convincing rebuttal in everyday discussion
```

---

## 9. Quantifiers: writing "all" and "some" in symbols

### 9.1 Two quantifiers

The last two sections treat a whole sentence as one letter and cannot see inside it. To express "all" and "some" we need quantifiers:

```
∀x   for every x …          ∃x   there is at least one x …
Wx   x is a well            Cx   x is covered

A  All wells are covered         ∀x(Wx → Cx)
E  No wells are covered          ∀x(Wx → ¬Cx)
I  Some wells are covered        ∃x(Wx ∧ Cx)
O  Some wells are not covered    ∃x(Wx ∧ ¬Cx)

⚠️ "All" goes with →, "some" goes with ∧. Mix them up and the meaning changes:
  ∀x(Wx ∧ Cx) = everything in the world is a covered well
```

### 9.2 Negation: the quantifier flips

```
¬∀x(…)  =  ∃x ¬(…)     not every one is … = at least one is not …
¬∃x(…)  =  ∀x ¬(…)     there is none that is … = every one is not …

Example: "not everyone has been vaccinated" = "at least one person has not been vaccinated"
```

### 9.3 The order of quantifiers cannot be changed at will

```
∀x∃y (y looks after x)   every patient has someone looking after them (perhaps different people)
∃y∀x (y looks after x)   there is one person who looks after all the patients

The second implies the first; the first does not imply the second
A common mistake: "everything has a cause, so there is one cause of everything" ✗
```

### 9.4 Four extra rules for derivations

| Rule | What it does | Restriction |
|------|------|------|
| Universal instantiation | from ∀x Px get Pa | a can be anything |
| Universal generalisation | from Py get ∀x Px | y must be arbitrary, with nothing special about it used |
| Existential instantiation | from ∃x Px get Pa | a must be a new name not yet used in the derivation |
| Existential generalisation | from Pa get ∃x Px | |

```
Example: everyone who goes down a well must wear a safety rope; Lao Zhang is going down; so Lao Zhang must wear a rope
1. ∀x(Dx → Rx)      premise
2. Dz               premise (z stands for Lao Zhang)
3. Dz → Rz          from 1, universal instantiation
4. Rz               from 3, 2, modus ponens

Why must existential instantiation use a new name?
  "Someone stole grain" only says there is such a person; giving them the temporary name "X" is fine,
  but writing "Lao Zhang" straight away is accusing an innocent person
```

---

## 10. Induction 1: analogy

### 10.1 Reasoning by analogy

```
Form: a, b and c all have properties P and Q
      d also has property P
      so d probably has property Q too
Example: this wheat variety gave high yields on three sandy-loam fields in the next village; our land is sandy loam too,
    so this variety will probably do well here

Most everyday reasoning is of this kind. The conclusion is only "probable": there is no valid or invalid, only strong or weak
```

### 10.2 Six ways to judge its strength

| Look at | What makes it stronger | Wheat example |
|--------|------------|------------|
| 1. Number of cases | More is stronger | Three fields < thirty fields |
| 2. Variety among the cases | More varied is stronger | High yields on high ground, on low ground and in different years |
| 3. Number of respects in which they are alike | More is stronger | Same soil, rainfall and sowing date |
| 4. Whether the likeness is relevant | The most important one | Soil is relevant; "both village names contain 'river'" is not |
| 5. Differences | More relevant differences make it weaker | The next village can irrigate, we cannot |
| 6. How much the conclusion claims | The more cautious, the more reliable | "Better than our present variety" is safer than "certain to yield 6 t per ha" |

### 10.3 Refuting by analogy

```
When the form of someone's reasoning is wrong, build an example of exactly the same form
whose premises are clearly true and whose conclusion is clearly false:

  "He has a fever, influenza causes fever, so he has influenza"
  → "By that reasoning: cattle have four legs, tables have four legs, so tables are cattle"
```

☠️ **Never use analogy to decide whether something can be eaten**: "it looks just like the kind I know" is the commonest cause of poisoning by mushrooms and plants; see [Poisonous mushrooms and wild plants](../03-wilderness-survival/09-poisonous-mushrooms-and-wild-plants.md).

---

## 11. Induction 2: finding causes

### 11.1 "Cause" has several meanings

```
Necessary condition: without it the result does not happen
Sufficient condition: with it the result certainly happens

Example: fire needs fuel, oxygen and a high enough temperature
  each of the three is necessary; only all three together are sufficient

To get rid of something bad → find a necessary condition and remove it (putting out a fire: cut off the air, or cool it)
To bring about something good → you must assemble a sufficient condition (making a fire: all three)
```

The *Mojing* (Mohist Canon) of China's Warring States period already told the two apart: "the minor cause: having it, not necessarily so; lacking it, necessarily not so" – with it the thing may or may not happen, without it the thing certainly does not – is what we now call a necessary condition; the "major cause" is one with which the thing certainly happens.

### 11.2 Mill's five methods

In *A System of Logic* (1843) the Englishman Mill summed up five ways of finding causes:

| Method | What you do | Example |
|------|------|------|
| Agreement | The cases where the result occurs have only one factor in common | Everyone who fell ill ate the same dish |
| Difference | Two cases differ in only one factor; one has the result and the other does not | All else the same, those who did not eat it did not fall ill |
| Joint method | Use both together | All who ate it fell ill, all who did not stayed well |
| Residues | Subtract what known causes account for; the rest is due to the remaining cause | Cart and load weigh 500 kg, the empty cart 180 kg, so the load is 320 kg |
| Concomitant variation | As one factor changes, the result changes with it | More irrigation water, more yield (up to a point) |

### 11.3 Example: diarrhoea after a shared meal

| Person | Rice | Cold dressed dish | Stewed meat | Soya milk | Result |
|----|------|--------|------|------|------|
| A | ✓ | ✓ | | ✓ | Ill |
| B | ✓ | ✓ | ✓ | | Ill |
| C | | ✓ | ✓ | ✓ | Ill |
| D | ✓ | ✓ | ✓ | ✓ | Ill |
| E | ✓ | | ✓ | ✓ | Well |
| F | ✓ | | ✓ | | Well |

```
Agreement: A, B, C and D all fell ill, and the only thing all four ate was the cold dish
Difference: D and E differ only in the cold dish; D fell ill, E did not
→ the cold dish is the prime suspect

This does not settle it yet:
- Keep a sample of the leftover cold dish, sealed and dated, and have it tested if you can
- Ask others: did anyone eat it and stay well, or not eat it and fall ill?
- Find out who made it, what water it was washed in and how long it stood
☠️ Do not test it by "eating some again to see"
```

For treating the sick see [Diarrhoea](../01-first-aid-and-family-health/01-common-illnesses.md#diarrhoea) and [Poisoning](../01-first-aid-and-family-health/12-poisoning.md#general-principles-for-handling-poisoning); for keeping food samples and the basic ideas of epidemiology see [Basics of biology and medicine](04-biology-and-medical-basics.md).

### 11.4 Where it is easy to go wrong

```
When A and B are seen together there are at least five possibilities:
1. A causes B
2. B causes A (the wrong way round): "where there are many people there are many police" ≠ the police brought the people
3. Something else, C, causes both: in months when more firewood is burnt there are more colds, because it is winter
4. Chance: the sample is too small
5. Selection: you see only those who survived or succeeded and not the rest (survivorship bias)

All five methods share one weakness: if the real cause was never put in the table, it will not be found
→ so first have a hypothesis, then design a comparison (see the next section)
```

---

## 12. Induction 3: framing and testing hypotheses

### 12.1 Steps

```
1. There is a problem that needs explaining
2. Put forward several possible explanations (hypotheses), not just one
3. From each hypothesis work out "if it is right, what should we see?"
4. Go and look, or do an experiment
5. The prediction fails → the hypothesis (or an assumption made with it) is wrong   ← modus tollens, valid
   The prediction comes true → the hypothesis is supported but not proved           ← affirming the consequent, induction only
6. Among the hypotheses that pass the tests, adopt the best for now, and be ready to revise it
```

### 12.2 Example: childbed fever

In the 1840s the Vienna General Hospital had two maternity clinics. In 1841-1846 the death rate of mothers in the first clinic (attended by doctors and medical students) averaged about 10%, and in the second (attended by midwives) less than 4%. Semmelweis tested the explanations one by one:

| Hypothesis | What we should see | What was seen |
|------|--------------|----------|
| "Miasma" in the air | The two clinics should be the same | More than twice as high → ruled out |
| Overcrowding | The first clinic should be more crowded | The second was more crowded → ruled out |
| The priest passing with his bell frightened the mothers | Should improve when he changed route and rang no bell | No change → ruled out |
| Different position in labour | Should improve when made the same as in the second clinic | No change → ruled out |
| Doctors' hands carried something from dissecting corpses | Should fall when hands are washed in a chlorine solution | About 18% in April 1847; about 2% on average for more than a year after hand-washing began → supported |

```
The clue came from an accident: in 1847 a colleague was cut by a knife during a dissection,
and his symptoms before death were exactly those of childbed fever

Later he found that it could also be carried from living patients with infections,
and changed "something from corpses" to "any decaying organic matter"
→ a hypothesis is not fixed at one go; it is corrected step by step as it is tested

He could never say what the "something" was, and did not convince his colleagues;
only decades later, when bacteria were discovered, was there a full explanation
```

For how to wash hands and disinfect see [Germ theory](04-biology-and-medical-basics.md#2-germ-theory-the-insight-that-changed-human-destiny).

### 12.3 How to compare two hypotheses

```
1. Can it be tested? One that cannot say "if you see this, I am wrong" is not a scientific hypothesis
   Example: "It works if you are sincere; if it fails you were not sincere" → can never be wrong, and so says nothing
2. Does it fit with knowledge that already stands firm?
   (one that does not may still be right, but needs stronger evidence)
3. Predictive power: how many new, checkable things follow from it
4. Simplicity: the fewer assumptions the better
5. Beware of "patching": adding a special excuse every time a prediction fails

Crucial test: find a point on which the two hypotheses predict different things, and look there
  Example: the lamp is off; is the bulb dead or is there no power? → fit a bulb you know is good
```

---

## 13. Induction 4: probability

An inductive conclusion is only "very likely". Probability turns "very likely" into a number. For formulas, permutations and combinations and how to read test results see [Mathematics – Probability and statistics](01-mathematics.md#9-probability-and-statistics).

```
Basic rules:
  0 ≤ probability ≤ 1; probability of not happening = 1 - probability of happening
  both happen = P(A) × P(B given that A has happened)
    if they do not affect each other = P(A) × P(B)
  at least one happens = P(A) + P(B) - P(both happen)

Example: two pumps, each with a 10% chance of breaking down in a day
  if they do not affect each other, both break = 0.1 × 0.1 = 1%, at least one works = 99%
  ⚠️ If both use the same drum of fuel or the same power line, they do affect each other:
    bad fuel stops both together → backups should depend on different things as far as possible
```

### 13.1 The alarm has rung: is someone really there

```
The chance that someone really breaks in on a given night is about 1%. If someone comes, the alarm rings 95% of the time; if nobody comes, it still rings falsely 5% of the time.
The alarm has rung. What is the chance that someone is there?

Take 1000 nights: 10 with an intruder, about 9.5 alarms; 990 without, about 49.5 false alarms
  9.5 ÷ (9.5 + 49.5) ≈ 16%

→ most alarms are false, but this is 300 times the roughly 0.05% when it has not rung
→ always go and look when it rings, but do not assume it is a thief, still less strike out at a shadow
```

### 13.2 Common mistakes with probability

| Mistake | Example | The right way to think |
|------|------|------------|
| Gambler's fallacy | "Three girls in a row, the next must be a boy" | Each birth is independent; still about half |
| Conjunction fallacy | Feeling that "he is ill and it is poisoning" is more likely than "he is ill" | Two things together can never be more likely than one of them |
| Ignoring the base rate | Assuming a thief because the alarm rang | First ask how common the thing is normally |
| Looking at probability but not consequences | "Only a 1% chance of collapse, we can go in" | When the consequences are grave, even a small probability is unacceptable |

For deciding with probability and loss together (expected value, worst case) see [Organisation and management](../09-advanced-science-and-engineering/11-organisation-and-management.md).

---

## 14. Putting it to use

### 14.1 When you hear a claim

```
1. What is the conclusion? What does the speaker want me to believe or do?
2. What are the reasons? Which have been left unsaid?
3. What do the key words mean? Is the meaning the same throughout?
4. Are the reasons true? How is that known?
5. Even if they are true, does the conclusion follow? Can I give a counterexample?
6. Is it necessary or only probable? How sure can we be?
7. Is there another explanation?
8. If the speaker is wrong, what are the consequences? The graver they are, the stronger the evidence needed
9. If the claim is my own, what would I have to see to admit I was wrong?
```

### 14.2 In a meeting

```
✓ First write the question to be decided as one sentence
✓ Repeat the other side's reasons first; answer only when they say "yes, that is what I mean"
✓ Keep apart disagreements about facts, aims and words (see 3.2)
✓ For questions of fact send someone to check; do not go by who is loudest
✓ Deal with the matter, not the person; those who admit a mistake deserve respect
✓ When time is short, guard first against the graver outcome and go on checking meanwhile
```

### 14.3 How to teach it

```
Order (about 30 minutes each time, teaching and practising together):
 Ages 7-10       sorting games, "all" and "some", finding counterexamples, showing sets with circles
 Ages 11-13      finding premises and conclusions, common fallacies, "if" and "only if"
 Ages 14 and up  syllogisms and Venn diagrams, truth tables, Mill's methods, designing controlled experiments
 Those keen      rules of inference, quantifiers → go on to mathematical proof and how computers work

Method: take one sentence from daily life each day and pull it apart; let the children make up bad reasoning for the adults to find fault with
```

### 14.4 What logic cannot do

```
- It cannot tell you whether the premises are true
- It cannot get "what we ought to do" from facts alone: aims and values must be added
- An inductive conclusion can always be overturned by new facts
- In 1931 Gödel proved: if a set of axioms is able to express arithmetic, can be checked mechanically
  and is free of contradiction, there must be a statement it can neither prove nor disprove
  → not even mathematics can fit all truths into one set of rules
```

---

## 15. A short history of logic

| Time | People | Contribution |
|------|------|------|
| 4th century BC | Aristotle | The syllogism and a classification of fallacies; his works were later collected as the *Organon* |
| 4th-3rd century BC | The later Mohists | The *Mojing* discusses names, statements, explanations and the two kinds of "cause" |
| 3rd century BC | Chrysippus the Stoic | Studied "if … then …" and "or", the beginnings of propositional logic |
| From about the beginning of the Christian era | The Indian Nyaya school and Buddhist *hetuvidya* | The parts of an argument and its faults; in the 7th century Xuanzang translated *hetuvidya* into Chinese |
| 17th century | Leibniz | Imagined settling disputes by calculating with symbols |
| 1631 | Li Zhizao and Francisco Furtado | Translated *Mingli tan*, an early systematic introduction of Western logic to China |
| 1843 | Mill | *A System of Logic*, five methods for finding causes |
| 1847-1854 | Boole | Expressed logic as algebra |
| 1879 | Frege | *Begriffsschrift*, quantifiers and modern logic |
| 1910-1913 | Russell and Whitehead | *Principia Mathematica*, an attempt to derive mathematics from logic |
| 1931 | Gödel | The incompleteness theorems |
| 1936-1938 | Turing and Shannon | Computability; carrying out Boolean algebra with switching circuits → computers |

For the background in the history of ideas see [Evolution of thought and political institutions](../09-advanced-science-and-engineering/10-evolution-of-thought-and-political-institutions.md).

---

## 16. Exercises

```
1. Find the conclusion: "The bank must be raised, because it has rained upstream for three days and the water is rising 5 cm an hour."
2. All copper things conduct electricity; this wire conducts electricity; so it is copper. Valid?
3. If seed is bad it does not sprout; this batch did not sprout; so the seed is bad. Valid?
4. Some people who can do carpentry can do smithing; some people who can do smithing can treat the sick;
   so some people who can do carpentry can treat the sick. Valid?
5. Write the denial of "all the wells have been disinfected".
6. "Only people aged 18 or over may stand night watch. Xiao Li is 18, so he may stand night watch." Correct?
7. "You have never farmed yourself, who are you to say this field lacks fertiliser?" Which fallacy?
8. Is "P or Q; P; so not Q" valid?
9. Given P → Q, R → ¬Q and R, prove ¬P.
10. "The miracle doctor's prescriptions cured many people; his walls are covered in thank-you banners." What has been left out?
11. Write "no group has a spare key" with quantifiers.
12. The field given the new fertiliser yielded more; it was also sown with a new variety this year. Can the fertiliser take the credit?
```

```
Answers:
1. The conclusion is "the bank must be raised"; the other two clauses are the reasons
2. Invalid: the middle term "conducts electricity" is undistributed (aluminium wire conducts too)
3. Invalid: affirming the consequent. It may also be too cold, too dry or sown too deep → do a germination test first
4. Invalid: the middle term "can do smithing" is undistributed; they may be two different groups of people
5. At least one well has not been disinfected
6. No: being 18 or over is a necessary condition, not a sufficient one
7. Personal attack. Look at the reasons instead (leaf colour, soil test results)
8. "Or" in logic includes the case where both hold, so it is invalid;
   if it is stated beforehand that "only one of the two can hold", it is valid
9. From R → ¬Q and R get ¬Q (modus ponens); from P → Q and ¬Q get ¬P (modus tollens)
10. Those who were not cured send no banners (survivorship bias), and there is no comparison: would they have recovered untreated?
11. ∀x(Gx → ¬Kx), or ¬∃x(Gx ∧ Kx)
12. No: two factors changed at once and cannot be told apart. Change one at a time and leave a plot as a control
```

---

## 📝 Key points

```
1. Find the conclusion first, then the reasons, and supply the premises left unsaid
2. Whether the premises are true and whether the reasoning is correct are two questions; check them separately
3. One counterexample is enough to overturn "all …"
4. "If P then Q": you can go from P to Q and from not-Q to not-P; the other ways round do not work
5. "If" gives a sufficient condition, "only if" a necessary one
6. Before arguing, be clear whether it is about facts, aims or words
7. One thing following another is not cause and effect; finding causes needs comparison, changing one factor at a time
8. A failed prediction can overturn a hypothesis; a successful one can only support it
9. The graver the consequences, the stronger the evidence required; treat anything you do not recognise as dangerous first
10. Always be ready to admit that you were wrong
```

---

## Related chapters

- ⏮️ [Rebuilding measurement standards](09-rebuilding-measurement-standards.md) - recovering the units
- ⏮️ [Mathematics – Logic and proof](01-mathematics.md#11-logic-and-proof) - proof by contradiction, mathematical induction, axioms
- 🔗 [Measurement and scientific method](00-measurement-and-scientific-method.md#1-the-scientific-method) - running controlled experiments and keeping records
- 🔗 [Computing and information](../09-advanced-science-and-engineering/08-computing-and-information.md#3-logic-and-circuits) - Boolean logic and computers
- 🔗 [Higher mathematics](../09-advanced-science-and-engineering/04-higher-mathematics.md) - hypothesis testing, confidence intervals
- 🔗 [Evolution of thought and political institutions](../09-advanced-science-and-engineering/10-evolution-of-thought-and-political-institutions.md#13-thinking-tools-how-to-tell-right-from-wrong) - thinking tools, history of philosophy
- 🔗 [Organisation and management](../09-advanced-science-and-engineering/11-organisation-and-management.md) - decisions, traps of judgement, finding root causes
- 🔗 [Community security and settling disputes](../07-everyday-living-skills/21-community-safety-and-disputes.md) - rumours, mediation, how to establish facts
- 🔗 [Education and knowledge preservation](../07-everyday-living-skills/12-education-and-knowledge-preservation.md) - how to organise teaching

---

**Remember: logic cannot look, measure or try things for you, but it can keep others from fooling you and, more importantly, keep you from fooling yourself.**
