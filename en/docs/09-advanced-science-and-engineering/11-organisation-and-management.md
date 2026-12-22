# Organisation and Management

> **What one person can do, ten people may not manage; what ten people can manage, a thousand may turn into chaos. Management means getting a group of people to head the same way, with limited means, and get the job done on time — and do it better next time**

## ⚠️ What this chapter covers

```
This chapter covers:
1. Planning: breaking a goal into tasks, scheduling them, finding the critical path
2. Decisions: how to choose between options, how to avoid common traps of judgement
3. Organisation: how many people one person manages, how many levels, who is responsible, who approves
4. Leadership and motivation, communication and meetings, quality management, risk management, conflict and negotiation
5. A short history of management thought: from ancient engineering works to scientific management and the Toyota Production System

This chapter is not:
✗ A handbook for helping a few people control the many more easily
✗ A textbook of business, marketing or financial statements
✗ A universal formula: every method in a book has to be adjusted to the size and real situation of the community

Please note:
- The numbers in this chapter (span of control, risk levels, control limits) are common rules of thumb, not laws
- Management methods do not replace safety measures. No plan, however good, justifies putting people at unnecessary risk
- Every kind of management power must be supervised, and must be correctable and replaceable (see The Evolution of Thought and Political Institutions)
- As long as existing laws and public order still function, the management of communities and organisations must obey local law
```

How this chapter divides the work with others: for the practical details of bookkeeping, stock, rationing, skills registers, rotas and "keep the keys and the ledger apart" see [Record-keeping, Trade and Division of Labour](../07-everyday-living-skills/13-record-keeping-trade-and-division-of-labour.md); for division of labour in a factory, bottleneck operations, standardisation, process cards and labour protection see [From technology to industry](../11-rebuilding-the-industrial-revolution/12-from-technology-to-industry.md); for how a community deliberates and how to prevent abuse of power see [The Evolution of Thought and Political Institutions – basic procedure for community meetings](10-evolution-of-thought-and-political-institutions.md#123-basic-procedure-for-community-meetings). **Those chapters say what to manage in each case; this chapter gives the general methods, useful whether you are running a vegetable garden, a brick kiln or a disaster relief effort.**

---

## 1. What management is

### 1.1 The problems management has to solve

```
Whatever the task, as soon as more than one person is involved you meet these five problems:

1. Goal: what exactly are we trying to achieve? How far must it go to count as finished?
2. People: who does which part? Who has the final say? Who do you go to when something goes wrong?
3. Resources: is there enough food, material, tools and fuel? Who gets them first?
4. Time: what comes first and what comes later? When must it be finished (e.g. before the frost)?
5. Information: does everyone know the current progress and problems? Can bad news get up the line in time?

Signs of good management:
✓ Things get done on time, with little waste
✓ Problems are found and corrected quickly
✓ Everyone knows what they should be doing, and is willing to do it
✓ If a key person falls ill or leaves, the work carries on
```

### 1.2 The five functions of management

After decades of running coal mines, the French engineer Henri Fayol (1841-1925) summed up a manager's work as five functions:

```
Planning: set goals, methods and a timetable                         → sections 2 and 3
Organising: divide the work, set posts, levels and duties, provide people and things → section 4
Commanding: get everyone acting on the plan                          → section 5
Coordinating: make the parts work together instead of holding each other back → section 6
Controlling: check whether results match the plan, and correct any deviation → sections 7 and 8

The five form a cycle: problems found in controlling go back into the next round of planning
```

### 1.3 Size and style of management

```
Number of people   How it is managed
5-10               Everyone discusses together, one person leads; talking is enough
A few dozen        Split into several groups, each with a leader; you need a rota and simple records
About 150          One person can no longer know and understand everyone;
                   you need written rules, groups with clear duties, regular general meetings
                   (a commonly quoted estimate: the number of stable relationships one person can keep up is about 150; disputed)
Over a thousand    Several levels of organisation, full-time record-keepers and supervisors, written procedures and archives

Why must people be split into groups as numbers grow? The number of communication channels grows fast:
  number of channels between n people, pair by pair = n(n - 1) ÷ 2
  5 people: 10; 15 people: 105; 50 people: 1225
  → with many people, not everyone can consult everyone; you can only split into groups, with group leaders communicating between groups
```

---

## 2. Planning

### 2.1 From goal to tasks

```
Step 1: write the goal down clearly (a useful check, five conditions):
  Specific: "improve housing" ✗ → "build one room fit for winter for each of 8 households" ✓
  Measurable: how far it must go to count as finished, something you can count or measure
  Achievable: are there enough people, materials and time?
  Relevant: connected to the community's most pressing needs
  Time-bound: "before the frost in early November"

Step 2: break it down. Split the big goal into small tasks, and those into smaller ones,
  until each task can be given to one person or one group and finished within a few days

  Example: building a granary
  ├─ Preparation: choosing and surveying the site, drawing plans, working out materials
  ├─ Materials: felling timber, carrying stone, burning lime
  ├─ Foundations: digging the foundations, laying the foundations
  ├─ Main structure: setting up posts, building walls, making the roof
  └─ Finishing: making the door and rat guards, fitting, inspection

Step 3: for each task write down: what is to be done, who is responsible, how many days it takes, what materials it needs,
  and which tasks must be finished before it can start
```

### 2.2 The Gantt chart: drawing the progress

Henry Gantt (1861-1919) drew each task as a horizontal bar against a time axis, so you can see at a glance which jobs run at the same time and which are falling behind.

```
Day           1   5    10   15   20
              |   |    |    |    |
Site survey   ██
Materials       ██████████
Dig found.      ████
Lay found.          ███
Posts, walls                ██████
Roof                              ████
Door, guards                ███
Fit, inspect                          █

How to use it:
✓ Draw it on a large sheet or on a wall and put it up publicly
✓ Each day fill in the finished part; you can see at a glance who is behind
✓ When something is behind, ask why instead of just pushing: short of people? short of material? the previous task not finished?
```

### 2.3 The critical path: which jobs delay the whole project by a day for every day they slip

```
Example: tasks, durations and dependencies for building the granary
  Task                        Duration   Must come after
  A Choose and survey site    2 days     -
  B Gather materials          10 days    A
  C Dig foundations           4 days     A
  D Lay foundations           3 days     C
  E Set up posts and walls    6 days     B, D
  F Make the roof             4 days     E
  G Make door and rat guards  3 days     B
  H Fit and inspect           1 day      F, G

Work forwards to find the earliest finish of each task:
  A: starts day 0, finishes day 2
  B: 2 → 12        C: 2 → 6        D: 6 → 9
  E: must wait for both B (12) and D (9); take the later, 12 → 18
  F: 18 → 22       G: 12 → 15
  H: must wait for F (22) and G (15); take 22 → 23
  → the fastest possible completion is 23 days

Critical path: A → B → E → F → H (2 + 10 + 6 + 4 + 1 = 23 days)
  a delay of one day to any task on the critical path delays the whole project by one day

Slack in the other tasks (how long they can slip without affecting the total):
  C and D: E only starts on day 12, so D need only finish by day 12 → 3 days slack
  G: H only starts on day 22 → 7 days slack

Conclusions:
✓ To finish earlier, put more people and materials on the critical path (e.g. send more people to gather materials)
✗ Putting more people on digging the foundations will not bring the project forward by a single day
✓ Tasks with slack can lend people to the critical path
✓ Recalculate as the work goes on: a non-critical task that slips too far becomes critical too
```

![Order of the jobs in building a granary, with the critical path](../../images/critical-path.svg)

*Figure: the critical path A → B → E → F → H is in red, 23 days in all; the jobs in blue have slack*

### 2.4 Estimating durations and leaving a margin

```
People's estimates of how long a job will take are almost always too short (the planning fallacy): they think only of things going smoothly,
not of rain, illness, broken tools or substandard materials

Three-point estimate: ask someone who has done the job for three numbers
  optimistic a (everything goes well), most likely m, pessimistic b (things go badly)
  estimated duration ≈ (a + 4 × m + b) ÷ 6
  Example: a = 4 days, m = 6 days, b = 14 days → (4 + 24 + 14) ÷ 6 = 7 days

Other rules of thumb:
✓ Use past records: how many days and how many people did the same kind of house take last time?
  → which is why the actual time used must be recorded every time (see 6.3)
✓ For a job done for the first time, allow at least 1.5 times the estimate
✓ For jobs with a hard deadline (frost, rainy season, sowing time), keep the margin at the end;
   better to finish early than to gamble on luck
```

### 2.5 The year's plan: following the seasons

```
In a rebuilding community most work is bound by the seasons:
  Spring: sowing, raising seedlings, repairing irrigation      Summer: field work, flood prevention, drying and storing
  Autumn: harvest, storage, saving seed, laying in firewood    Winter: mending tools, gathering building materials, study and training, planning the next year

After each autumn harvest hold a general meeting to plan the next year:
1. Stocktake: how much food, seed, fuel and tools are left (see the stocktaking in the bookkeeping chapter)
2. Review: what was planned this year, what was actually done, where it fell short
3. First schedule what must be done: food, seed, fuel, housing, disease prevention
4. Then schedule what you would like to do: a new workshop, road repairs, a school
5. For each item write down the person responsible, the labour needed and the season
6. Check whether total labour is enough; if not, cut or postpone the "would like" items, never the "must do" items
```

---

## 3. Decisions

### 3.1 Steps in making a decision

```
1. State the problem clearly: what exactly is to be decided? What happens if nothing is decided?
2. Gather facts: use records and measurements wherever possible, not just impressions
3. List at least two or three options (including "keep things as they are")
4. Fix the criteria for comparing them: what matters most?
5. Compare the options (methods in 3.2 and 3.3)
6. Decide and write it down: what was decided, why, and who is responsible for carrying it out
7. Check the result after a while; if it was wrong, change it

Leave time for objections on major decisions; urgent matters (fire, flood)
are decided on the spot by a leader appointed in advance, who explains to everyone afterwards
```

### 3.2 The weighted decision table

When several options each have strengths and weaknesses, turn "gut feeling" into arithmetic that can be checked and discussed.

```
Example: the community needs a new main water source, and there are three options:
  A: a spring on the hill; good water, but far from the village
  B: the river; plenty of water and close, but there is a village upstream and the water is poor
  C: dig a well at the edge of the village; takes a good deal of labour

1. Fix criteria and weights (the weights add up to 1, decided by discussion):
   water quality 0.4, reliability of supply 0.25, distance and labour 0.2, security (hard to pollute or damage) 0.15
2. Score each option on each criterion (1 to 5):

            Quality(0.4) Supply(0.25) Distance(0.2) Security(0.15)  Weighted total
  A spring      5            3             2              4              3.75
  B river       2            5             5              3              3.50
  C well        4            4             4              5              4.15

  A: 5×0.4 + 3×0.25 + 2×0.2 + 4×0.15 = 2.0 + 0.75 + 0.4 + 0.6 = 3.75

3. Check whether the conclusion is robust: change the weights a little (e.g. distance to 0.3, quality to 0.3)
   and see whether the winner changes. If a small change in weights changes the result, the options are about equal
   and you need more facts

Uses:
✓ Disagreement focuses on "which criterion matters more" rather than on blaming each other
✓ The reasons for the decision are on paper and can be reviewed later
✗ The scores are given by people; a table does not replace judgement. An option with one unacceptable point (e.g. poisonous water)
   is ruled out directly and not scored
```

### 3.3 Expected value and the worst case

```
Expected value = each outcome × its probability, added together

Example: two crops for the same field (yields are for the whole field)
  Crop A (reliable): 3000 kg in a good year, 2500 kg in a bad year
  Crop B (high-yielding but drought-sensitive): 5000 kg in a good year, 1000 kg in a bad year
  Past records show about 3 bad years in 10 (probability 0.3)

  Expected yield of A = 0.7 × 3000 + 0.3 × 2500 = 2850 kg
  Expected yield of B = 0.7 × 5000 + 0.3 × 1000 = 3800 kg
  Looking only at expected value, you should sow all B

  But if the community needs at least 2000 kg to survive the winter:
  all B gives only 1000 kg in a bad year → people will starve
  70% A, 30% B:
    good year 0.7 × 3000 + 0.3 × 5000 = 3600 kg
    bad year 0.7 × 2500 + 0.3 × 1000 = 2050 kg ✓
    expected 0.7 × 3600 + 0.3 × 2050 = 3135 kg

Principles:
✓ For decisions that affect survival, first make sure you can survive the worst case,
   then use what is left to aim for a higher expected value
✓ Do not stake all the seed or all the people on one option (spread the risk)
✓ Where something can be tried on a small scale, try it first: one field, one kiln load, one season
```

### 3.4 Decisions you can reverse and decisions you cannot

```
Reversible (trying a new rota, moving where a vegetable is grown):
  decide quickly, try it, and change it if it does not work. Holding repeated meetings over such things is waste

Irreversible or very costly (eating the seed grain, felling the woodland that protects a water source, demolishing old houses,
  moving the whole community, admitting or expelling members, building a blast furnace):
  decide more slowly: gather more facts, hear the objections, discuss it with everyone, put it on record
  Can it first be made reversible? E.g. eat half first, fell one patch first, move some of the people first as a trial
```

### 3.5 Common traps of judgement

```
Trap                     What it looks like                                            Remedy
Sunk cost                "We have put so much in, we can't stop now"                   Look only at whether continuing or stopping is better from now on
Confirmation bias        Listening only to news that supports your own view            Deliberately look for the opposite evidence
Groupthink               Nobody likes to object, so a bad idea passes unanimously       Appoint someone to argue against; everyone writes down their view before discussion
Authority effect         Once the leader speaks, the others go quiet                  The leader speaks last
Overconfidence           "It'll definitely be fine"                                   Ask: how accurate was the last estimate? Let the records speak
Anchoring                The first number spoken sways everyone                       Everyone estimates independently, then take the average
Short-sightedness        Eating next year's seed to get more this year                Put the long-term consequences into the comparison criteria
Survivorship bias        "Old Wang worked ten years without gloves and was fine"       Those who were fine are the ones talking; those who were hurt are no longer there

The pre-mortem (use it before major decisions):
  Imagine that a year from now this has failed completely. Ask everyone to write down: what is the most likely reason?
  → turn each reason written down into a preventive measure
```

For methods of telling truth from falsehood and of reasoning see [The Evolution of Thought and Political Institutions – thinking tools](10-evolution-of-thought-and-political-institutions.md#13-thinking-tools-how-to-tell-right-from-wrong).

---

## 4. Organisational structure

### 4.1 Span of control: how many people one person can manage directly

```
Rule of thumb: one leader managing 3 to 8 people directly works well
  simple, uniform work, experienced people → can be more (10 to 15)
  complex or dangerous work, beginners → fewer (3 to 5)
  emergencies (disaster relief, firefighting) → ideally only about 5 per person

Estimating the number of levels: if each person manages s people, N people need about log(N) ÷ log(s) levels
  Example: 150 people, each managing 6: 6 → 36 → 216, so three levels are enough
  the more levels, the slower and more distorted information becomes; remove a level wherever you can
```

### 4.2 Some common forms of organisation

```
Line organisation: everyone has only one superior, and orders pass down level by level
  ✓ simple, clear, quick to respond    ✗ the leader has to understand everything
  Suits: small communities, disaster relief, building gangs

Functional organisation: groups by speciality (medical, food, building, records ……), each managing its own field
  ✓ specialist matters are managed by people who understand them   ✗ each group looks after itself, and cross-group matters fall through
  Suits: communities of tens to hundreds of people

Line and staff: one line of command, with specialists alongside who advise and inspect
  Example: on a building site the foreman directs the work; the safety officer and inspector can stop work but do not direct it
  Suits: factories, larger engineering works

Project team: people drawn temporarily from several groups for one job, disbanded when it is done
  Example: an autumn harvest squad, an irrigation-channel team
  ✓ flexible    ✗ the people drawn in have two superiors; agree in advance whose orders they follow

Whatever the form:
✓ Draw an organisation chart showing what each group handles and who leads it, and put it up publicly
✓ Every job has exactly one person ultimately responsible ("everyone is responsible" means no one is)
```

### 4.3 Responsibility, authority and accountability must match

```
If you make someone responsible for a job, give them the authority and resources needed to get it done;
if you give someone authority, make them answer for the results and explain them to everyone

✗ Responsibility without authority: someone is put in charge of the granary but cannot decide who may enter → they cannot manage it, and get the blame
✗ Authority without responsibility: someone can command people and goods but need not explain when things go wrong → sooner or later it is abused

Responsibility assignment table (use it to write down who does what for important matters):
  R Responsible: the person who does it      A Accountable: the person ultimately responsible who signs off (only one)
  C Consulted: people asked beforehand       I Informed: people told afterwards

  Example: using the seed grain
    Item                       Granary keeper   Farming leader   Medical leader   General meeting   All members
    Make the request             -                R                C                -                 -
    Approve                      -                C                C                A                 -
    Issue and record             R                -                -                -                 I
```

### 4.4 Delegation: how to hand a job to someone else

```
When handing over a job, say what level of authority it carries, to avoid misunderstanding:
  Level 1: do exactly as I say
  Level 2: find out and tell me; I will decide
  Level 3: propose some options and say which you recommend; I will choose
  Level 4: you decide, but tell me before you act
  Level 5: you decide, and tell me afterwards (or need not tell me)

✓ Beginners start at levels 1 and 2 and move up as they prove themselves
✓ When handing over, say clearly: what result is wanted, by when, and what limits must not be crossed (money, safety)
✓ Once a job is handed over, do not keep stepping in and changing your mind
✓ When it goes well the credit belongs to the person who did it; when it goes badly, first check whether the instructions were clear
```

### 4.5 Deputies and handovers

```
The key-person test: if someone fell ill tomorrow, what work would stop?
  → for every job that would stop, get a second person trained as soon as possible

✓ At least two people can do each key job (medical care, electrics, boilers, granary, bookkeeping)
✓ Important methods are written down (process cards, operating steps), not kept only in one person's head
✓ When people change over, hand over face to face: work in progress, keys, accounts, unresolved problems,
   signed by both; work together for a few days during the handover
✓ Leaders need deputies too: decide in advance who stands in when they are away or ill
```

For the practical details of rotas, skills registers and deputies see [Record-keeping, Trade and Division of Labour – division of labour and cooperation](../07-everyday-living-skills/13-record-keeping-trade-and-division-of-labour.md#division-of-labour-and-cooperation).

---

## 5. Leadership and motivation

### 5.1 What a leader actually does

```
✓ Makes the goal and the reasons clear: people who know why a job is done will find ways to do it well
✓ Creates the conditions for work: tools, materials, information, sorting out disputes
✓ Finds problems, makes decisions, bears the consequences
✓ Develops people: so that others can take over from them
✓ Leads by example: does first what they ask of others; eats last, and goes first into danger
✗ Does everything themselves: when the leader collapses from overwork, the whole group stops
✗ Gives orders without listening: the people at the front line are the first to know what is wrong
```

### 5.2 Why people are willing to work hard: practical conclusions from theories of motivation

```
Hierarchy of needs (Maslow, 1943):
  people first need enough to eat, warmth and safety; only then do belonging, respect and achievement matter
  → after a disaster solve food, shelter and safety first; grand speeches are useless at that stage

Hygiene factors and motivators (Herzberg, 1959):
  hygiene factors (food, shelter, working conditions, fairness, safety): their absence causes discontent,
    but having enough does not necessarily make people keener
  motivators (the sense of achievement, recognition, responsibility, learning skills): make people willing to give more
  → first make basic treatment fair, then give people a sense of achievement and chances to grow

Expectancy (Vroom, 1964): whether people are willing to make an effort depends on three links:
  Can I achieve it if I try? Will it be recognised if I do? Is what I get something I care about?
  break any link and the motivation is gone

Equity (Adams, 1963): people compare what they put in and get out with others
  → unfair distribution hurts more than receiving little; rules must be public and the same for everyone
```

### 5.3 Day-to-day practice for leading a small group

```
✓ Five minutes before work each day: what we are doing today, who does what, what dangers to watch for
✓ Praise specifically and publicly: "today you found where the leak was" is more use than "good work"
✓ Criticise privately, about the work and not the person, and say clearly what to do next time
✓ Do what you promised; if you cannot, say so early
✓ Listen carefully to complaints: they often contain real problems
✓ Watch how each person is doing: people who are overworked for long periods, sleeping badly or low in mood should change jobs and rest
✓ When someone makes a mistake, first ask "what led them to make it" (not taught? too tired? poor tools?)
```

### 5.4 Command in a crisis

```
In a fire, flood, collapse or mass casualty incident there is no time for the usual discussion; use a command method agreed in advance:

✓ Unified command: one overall leader on the scene, and everyone knows who it is
✓ Each person takes orders from only one superior
✓ Each leader directly manages only about 5 people or teams
✓ Orders are short and specific: "You and Xiao Li go to the east side and pass the buckets along to the granary door"
✓ The person receiving an order repeats it back to confirm it was heard correctly
✓ First make sure the rescuers themselves are safe; do not send anyone into a danger you are not sure of
✓ Someone keeps a record: what happened when, who went where, who was hurt
✓ Always hold a review afterwards (see 8.4) and revise the plan

This is the same method as the "incident command system" used in modern firefighting and disaster relief:
it was worked out in the 1970s while fighting large wildfires in California,
because several agencies arrived at once, each giving its own orders, with no communication between them
```

### 5.5 Preventing managers from abusing power

```
✓ Leaders are elected, have fixed terms and face regular re-election; an unfit leader can be replaced under the rules
✓ Posts handling money and goods rotate regularly, and accounts are public (see the bookkeeping chapter)
✓ Anyone may make suggestions and criticisms without fear of reprisal
✓ Leaders may not grant themselves special treatment; any special treatment (e.g. extra food on night shifts) needs general agreement and is made public
✓ Punishment follows rules published in advance, and the person concerned has the chance to speak
```

For why this matters and the lessons of history see [The Evolution of Thought and Political Institutions – lessons for rebuilding communities](10-evolution-of-thought-and-political-institutions.md#12-lessons-for-rebuilding-communities); for everyday ways of preventing mistakes see [Record-keeping, Trade and Division of Labour – preventing errors and unfairness](../07-everyday-living-skills/13-record-keeping-trade-and-division-of-labour.md#preventing-errors-and-unfairness).

---

## 6. Communication and meetings

### 6.1 Why information gets distorted

```
Messages passed on by word of mouth lose or change a part at every step
  "The north-east corner of the granary is a bit damp; it needs looking at" → after three people → "The grain in the granary has gone mouldy"

Remedies:
✓ Write important things down: orders, rules, decisions, numbers
✓ Have the receiver repeat it back
✓ The fewer levels the better; leaders tell everyone important things directly
✓ Report bad news early: the person who reports it is not blamed;
   only hiding bad news is punished (otherwise people report only good news until disaster strikes)
✓ Post the key numbers publicly at regular intervals: food stocks, firewood stocks, number of sick, progress on works
```

### 6.2 Holding a meeting that achieves something

```
Before:
✓ A clear purpose: what is this meeting to decide? (for something that is only a notice, put up a notice)
✓ Publish the agenda and the papers needed in advance
✓ Invite only those who are needed; fix the finishing time

During:
✓ The chair keeps time and gives everyone a chance to speak, not letting a few talk all the time
✓ Facts first, then discussion, then the decision
✓ Each item must end with: what was decided, who is responsible, when it is to be done
✓ Where views differ, vote according to rules agreed in advance, and record the minority view

After:
✓ Publish the minutes within a day
✓ Begin the next meeting by checking whether last time's decisions were carried out
```

For the procedure of a general community meeting see [The Evolution of Thought and Political Institutions – basic procedure for community meetings](10-evolution-of-thought-and-political-institutions.md#123-basic-procedure-for-community-meetings).

### 6.3 Format of minutes and work logs

```
Minutes
  Date, place, chair, recorder, those present
  Item 1: ……
    Decision: ……
    Responsible: ……    Deadline: ……
    Dissenting views: ……
  Item 2: ……
  Check on last meeting's decisions: done / not done (reason)

Work log (one book for each project and each workshop)
  Date | what was done | how many people, how many days | how much material was used | problems met | filled in by
  → this log is the most reliable basis for planning next time (see 2.4)
```

### 6.4 Reporting

```
✓ Conclusion first, then reasons and details: "Section three of the channel will be 5 days late because there is not enough stone; we need 4 more people"
✓ Use numbers: "food stocks will last 41 more days" is more use than "food is running low"
✓ Say clearly what you need from the other person: just to know? a decision? help?
✓ When reporting a problem, bring the solutions you have thought of
```

---

## 7. Quality management

### 7.1 Quality is built in, not inspected in

```
Inspecting only at the end: the bad products have already wasted material and labour,
  and some bad ones slip through inspection and fail only in use

Better practice:
✓ Write the standard down clearly: what a good brick is like (size, weight, the sound when struck, no cracks)
✓ Each operation checks its own work first; nothing substandard is passed on
✓ Record the number and kinds of defects, find the causes, change the process
✓ Keep samples: keep a few from each batch so that when problems appear you can trace which batch they came from
```

For process cards, standards and gauges see [From technology to industry](../11-rebuilding-the-industrial-revolution/12-from-technology-to-industry.md).

### 7.2 The plan-do-check-act cycle

```
Plan: find the problem, think of an improvement, decide how to measure it
Do: try it on a small scale first (one kiln load, one field, one work team)
Check: measure the result and see whether it really is better than before
Act: if it is better, make it the new standard, write it into the process card and spread it;
     if not, find out why and go back to planning

Example: too many defects from a brick kiln
  Plan: suspect the temperature rises too fast → fire slowly for the first 12 hours
  Do: fire the next kiln load the new way
  Check: defect rate falls from 18% to 9%
  Act: write it into the process card; look for the cause of the remaining defects and start the next round

⚠️ The result of one kiln load may be chance (weather and how dry the wood is both matter);
   try important changes several times and compare with a control (see Higher Mathematics – statistical inference)
```

### 7.3 Control charts: telling normal variation from a real problem

```
Products of the same kind always vary a little. The question is: today's brick is lighter than usual —
is that normal variation, or has something gone wrong with the process?

Method (using the weight of green bricks as an example):
1. While the process is running normally, weigh at least 20 to 25 bricks and work out the mean and standard deviation
   Example: mean 2.50 kg, standard deviation 0.05 kg
2. Draw a chart: centre line 2.50 kg;
   upper control limit = mean + 3 × standard deviation = 2.65 kg
   lower control limit = mean - 3 × standard deviation = 2.35 kg
3. From then on weigh a few bricks each shift and plot them on the chart

Any of the following means the process may have changed; stop and look for the cause:
  ✗ One point outside the control limits (in normal conditions this happens by chance only about once in 370 points)
  ✗ 7 points in a row on the same side of the centre line
  ✗ 6 points in a row steadily rising or steadily falling

When none of these appears, do not adjust the process because one or two bricks are heavy or light:
  "correcting" normal variation only makes the variation larger
```

![Control chart of green brick weight, showing normal variation, 7 points in a row on one side and one point beyond a limit](../../images/control-chart.svg)

*Figure: normal variation on the left needs no adjustment; 7 points in a row above the centre line in the middle and one point above the upper control limit on the right both mean stop and look for the cause*

The control chart was introduced by Walter Shewhart of Bell Laboratories in the United States in 1924, and rests on the normal distribution (see [Mathematics – the normal distribution](../08-basic-science/01-mathematics.md#92-the-normal-distribution)).

### 7.4 Finding the cause: five whys, the fishbone diagram and the 80/20 rule

```
Five whys: keep asking "why" about a problem until you reach a root cause you can change
  The water pump has stopped → why? The bearing has burnt out
  → why? It was not lubricated
  → why? The person who usually oils it was ill and nobody stood in
  → why? Oiling was not written into the maintenance schedule and no deputy was named
  → remedy: write a maintenance schedule with a person responsible and a deputy for each item (not just "replace the bearing")

Fishbone diagram: list the possible causes under a few main headings, so you do not fix on only one side
  people (trained? tired?), machines and tools, materials, method (process),
  measurement (is it accurate?), environment (temperature, humidity, weather)

The 80/20 rule (Pareto): most problems often come from a few causes
  Example: a month's record of defective bricks and tiles
    cracks 46, warping 22, under-fired 15, wrong size 9, other 8, total 100
    cracks and warping together make up 68%
  → concentrate first on solving cracking, then warping
```

### 7.5 Error-proofing and checklists

```
Error-proofing: make mistakes hard to make, or obvious as soon as they are made
  ✓ Make parts so that they fit only one way round
  ✓ Keep different medicines and chemicals in containers of different shapes and colours, clearly labelled
  ✓ Hang tools back on a board with their outlines drawn, so a missing one is obvious at a glance
  ✓ Count quantities with counting aids (tie in bundles of 10), not by memory

Checklist: for jobs with many steps that must not go wrong, tick off each item every time
  e.g. lighting a boiler, opening the granary to issue grain, preparing for surgery, before a long journey
  ✓ Keep checklists short, listing only the most important and most easily missed items
  ✓ The person doing the job reads out and confirms each item; it is not signed afterwards
```

---

## 8. Risk management

### 8.1 The risk register

```
List the problems that could occur, score each 1 to 5 for "likelihood" and "consequence", and multiply to get the risk level

  Likelihood: 1 rare (once in several decades) … 3 sometimes (once in a few years) … 5 often (several times a year)
  Consequence: 1 minor (a few days' work lost) … 3 serious (someone injured, a season's harvest lost)
               … 5 catastrophic (deaths, the community can hardly carry on)

Example:
  Risk                                     Likelihood  Consequence  Level   Response
  Water source polluted                       3           5          15     protected zone round the source, backup source, boil drinking water
  The only doctor falls ill or leaves         3           4          12     train a second medical worker
  Granary fire                                2           5          10     store in separate granaries, firebreaks, water tanks for firefighting
  Seed gets damp and loses viability          2           4           8     store in separate lots, germination test every year
  Everyday tools lost                         4           1           4     tool register; acceptable

  Level 15 and above: deal with it at once; 8 to 14: make a plan and name a person responsible; 7 and below: accept, but review regularly

✓ Review it with everyone once a year (or once a season), adding new risks
✓ Each high-level risk must have a person responsible
```

### 8.2 Four ways of responding

```
Avoid: do not do it, or do it another way (do not build on the river flood plain)
Reduce: lower the likelihood or the consequence (store grain in several granaries; do dangerous work in pairs)
Share: agree mutual aid with other communities (if one is struck, the other sends food and people)
Accept: when a risk is small and dealing with it would cost too much, accept it, but be ready with what to do if it happens
```

### 8.3 Emergency plans and drills

```
For high-level risks, write a plan in advance:
  when it is triggered, who is in command, what each person does,
  where to assemble, how people are alerted, where the equipment needed is kept

✓ Keep plans short enough to put up on a wall
✓ Hold a drill at least once a year (fire, flood, evacuation), and write the problems the drill shows into the plan
✓ Newcomers learn the plans first
✓ Check the plan's equipment (buckets, ropes, first aid kits) regularly and do not use it for anything else
```

For what to do in each kind of disaster see [Disaster Response](../02-disaster-response/README.md).

### 8.4 After-action review

```
After an accident, a near miss, or the completion of a large project, hold a review meeting:
1. What was planned (expected)?
2. What actually happened? (in time order, from records, not from memory)
3. Why was there a difference? (find the root cause with the methods in 7.4)
4. What will we do next time? (specific changes, a person responsible and a deadline)

✓ The purpose of a review is to improve methods, not to vent anger on someone:
   if telling the truth gets people punished, next time nobody will tell the truth
   (deliberate violations and cover-ups are another matter)
✓ Also sum up what went well and make it standard practice
✓ Put the conclusions in the archive, and read them before doing the same job again
```

---

## 9. Conflict and negotiation

### 9.1 Where conflict comes from

```
- Resources: not enough water, land, food or tools to go round
- Goals: one group wants to repair houses, another wants to repair the channel, and there are only enough people for one
- Unclear duties: two people each think the other will do it, or each thinks they have the final say
- Information: each has heard different news
- Values and personality: some want safety, some want speed
- Old grievances: past unfairness that was never dealt with

Disagreement in a community is normal; what must be prevented is disagreement turning into hatred and violence
```

### 9.2 Steps for handling a conflict

```
1. First let both sides calm down, separating them if necessary; where there is danger to anyone, ensure safety first
2. Ask someone with no stake in the matter, whom both sides trust, to chair
3. Each side speaks in turn without interruption; the chair repeats back to confirm understanding
4. Separate facts from opinions: what can be checked (ledgers, records, witnesses)
5. Find out what each side really needs (see 9.3)
6. Think up several solutions together and choose one both sides can accept
7. Write it down and have both sides sign; set a time to come back and see how it is working
8. If mediation fails, decide according to the rules the community has published in advance
```

For calming a face-to-face conflict and mediating between neighbours, see [Community Safety and Dispute Resolution](../07-everyday-living-skills/21-community-safety-and-disputes.md).

### 9.3 Negotiation: look at interests, not positions

```
Position: "the water in this river is ours"
Interest: why do you want it? "we need to irrigate; if we are short of water in summer the harvest fails"

Example: an upstream community and a downstream community quarrel over a small river
  Upstream's position: we use it first; interest: summer irrigation
  Downstream's position: upstream must not divert the water; interest: clean drinking water and enough flow for the watermill
  → arguing only over positions, neither gives way; looking at interests, there are solutions:
    an irrigation rota (upstream irrigates by day and lets the water through to the downstream mill at night),
    upstream does not graze animals or wash things above the downstream intake,
    downstream trades milling services for upstream's cooperation

Before negotiating, think through:
✓ If no agreement is reached, what is our best alternative? (the better your alternative, the less you need to accept bad terms)
✓ What is the other side's alternative if no agreement is reached?
✓ Use objective standards both sides accept: past custom, measured data, numbers of people
✓ Write down the agreement, one copy for each side, and review it regularly
✓ Keeping good long-term relations with other communities is often far more important than getting the better of one deal
```

---

## 10. A short history of management thought

### 10.1 Antiquity: great works and great organisations

```
The pyramids of ancient Egypt and China's Great Wall and Grand Canal all required organising thousands upon thousands of people,
and solving the problems of food, tools, transport, grouping and records.

Dujiangyan (3rd century BC, built under Li Bing):
  the works themselves are ingenious, but they have lasted over two thousand years because of the management system —
  every winter at low water came the "annual repair": dredging the riverbed and mending the weirs and banks,
  with officials responsible for it and maintenance maxims passed down the generations ("dredge the shoals deep, keep the weirs low")
  → writing maintenance into the system and handing it down is harder, and more important, than building in the first place

The Art of War (Sunzi, about the 5th century BC): know the enemy and know yourself, calculate before acting,
  "the side whose high and low share the same desire wins" — sayings later often applied to management beyond warfare

The Venice Arsenal (around the 16th century): hulls moved along a canal past a series of stations that fitted
  rigging, weapons and supplies in turn, with standardised parts; in an emergency it is said a warship could be fitted out in a single day
```

### 10.2 Scientific management: Taylor, Gantt and Ford

```
Frederick Taylor (1856-1915, American engineer) published The Principles of Scientific Management in 1911:
  ✓ studied every movement with a stopwatch and records to find the least tiring way
  ✓ standardised tools (e.g. shovels of different sizes designed for different materials)
  ✓ selected and trained workers, and paid by output
  Example: for workers loading pig iron, by arranging their movements and rest,
      each man's daily load rose from about 12.5 t to about 47 t (a figure often quoted, and also questioned)
  ✗ The cost: people were treated as parts of a machine; the work was monotonous and intense, provoking many strikes and much opposition

Gantt: the Gantt chart (see 2.2), and advocated bonuses for workers rather than only fines

Ford (1913): the car factory used a moving assembly line;
  final assembly time for one car fell from over ten hours to about an hour and a half, and cars became affordable to ordinary people
  ✗ The work was extremely monotonous and staff turnover was severe; Ford had to raise wages sharply
```

### 10.3 Fayol and Weber: managers and bureaucracy

```
Fayol (1916, General and Industrial Management): the five functions of management (see 1.2),
  and principles such as unity of command, matching authority and responsibility, division of labour and discipline → management can be taught and learnt

Max Weber (1864-1920, German sociologist) analysed "bureaucracy":
  working by written rules, clear division of labour, clear levels, keeping archives,
  appointing people by ability rather than by personal connection
  ✓ fairer and more predictable than "depending on the boss's mood" or "jobs for friends"
  ✗ too many rules turn into red tape: attending only to procedure, not to results
```

### 10.4 The human factor: the Hawthorne studies

```
From 1924 to 1932 an American electrical factory (the Hawthorne Works) studied the effect of lighting and rest breaks on output,
and found that changes in output had little to do with lighting, but were related to the workers receiving attention, to relations within the group,
and to feeling respected. The researchers, Elton Mayo among them, concluded that workers do not work only for wages

⚠️ Later scholars reanalysed the data and raised many doubts about the original conclusions.
   But the point that "people's feelings and group relations affect their work" has since been confirmed by a great deal of research
```

### 10.5 Drucker, Deming and the Toyota Production System

```
Peter Drucker (1909-2005), The Practice of Management, 1954:
  management by objectives: superiors and staff set goals together, and work is checked against goals rather than orders;
  the manager's task is to enable ordinary people to achieve extraordinary results

W. Edwards Deming (1900-1993, American statistician):
  from 1950 taught in Japan how to manage quality with statistical methods (control charts, the plan-do-check-act cycle)
  ✓ most quality problems lie in the system and the process, not in workers not trying hard enough
  ✓ argued for driving out fear so that people dare to report problems

The Toyota Production System (Taiichi Ohno and others, 1950s-1970s):
  ✓ just-in-time: make only as much as is needed, without piling up stock; stock hides problems
  ✓ kanban: cards pass on "how much the next operation needs", and the previous operation produces to the cards
  ✓ any worker who sees something abnormal can pull a cord and stop the line, and the problem is solved on the spot
  ✓ five whys (see 7.4), continuous small improvements
  ⚠️ Just-in-time requires reliable supply. In a rebuilding period transport and supply are both unreliable;
     things vital to survival such as food, seed, fuel and medicines must be held in reserve, and "zero stock" must not be copied
```

### 10.6 Lessons from history

```
1. First study how things are done now and how much is used, then talk about improvement (both Taylor and Deming started by measuring)
2. Most problems lie in the system and methods; blame only individuals and the same problem will happen again and again
3. People are not machines: respect, fairness, a sense of achievement and safety also determine efficiency
4. Rules exist to get things done; when rules get in the way, change the rules
5. Maintenance and handing on are harder than building, and must be written into the system (Dujiangyan)
6. Letting the people who find problems dare to speak, and be able to, is the precondition for all improvement
```

---

## 11. Common failures and troubleshooting

| Symptom | Possible causes | Checks and remedies |
|------|-----------|-----------|
| Projects always run late | Estimates too optimistic; critical path not identified; work started before earlier tasks were finished | Estimate durations from records, use three-point estimates (2.4); work out the critical path and put people on critical tasks (2.3) |
| Many meetings, no progress | Meetings make no decisions; decisions have no person responsible and no deadline | Every decision gets a person responsible and a deadline; check at the next meeting (6.2) |
| The leader collapses from overwork and everything stops | Does everything themselves; no deputies | Delegate (4.4); at least two people can do each key job (4.5) |
| Two groups pass the buck to each other | Unclear duties; nobody handles cross-group matters | Draw an organisation chart; use a responsibility assignment table for important matters (4.3) |
| Bad news is always the last to be heard | People who report bad news get scolded | Reporting bad news is not blamed; only hiding it is punished (6.1) |
| The same defects and accidents keep happening | Only parts replaced and people blamed; root cause never found | Five whys, fishbone diagram (7.4); change the process and the system |
| The process keeps being adjusted and quality gets less stable | Normal variation treated as a problem and "corrected" | Use a control chart to tell them apart (7.3) |
| People are less and less willing to work | Unfair distribution; good work not recognised; too tired | Public rules, fair distribution (5.2); specific praise (5.3); rotation and rest |
| A major decision later turns out wrong | Groupthink; only one side heard; an irreversible matter decided too fast | Appoint someone to argue against, pre-mortem (3.5); decide irreversible matters slowly (3.4) |
| Chaos when disaster strikes | No plan; no drills; several people giving orders at once | Write plans, drill every year (8.3); unified command (5.4) |
| Leaders grow more and more high-handed | No terms of office or supervision; accounts not public | Terms, re-election, rotation, openness (5.5) |

---

## 12. Difficulty and risk

| Work | Difficulty | Risk | Notes |
|------|------|------|------|
| Writing goals, breaking down tasks, drawing a Gantt chart | ⭐ | ☠️ | Paper and pen are enough; the hard part is keeping it up to date |
| Critical path and estimating durations | ⭐⭐ | ☠️☠️ | A wrong estimate can miss the farming season, or leave houses unbuilt when winter comes |
| Weighted decision tables, expected value | ⭐⭐ | ☠️☠️ | Simple methods; the hard part is scoring honestly and taking the worst case seriously |
| Organisational structure and delegation | ⭐⭐ | ☠️☠️ | Unclear duties leave key jobs unattended |
| Leadership and motivation | ⭐⭐⭐ | ☠️☠️ | No formula; it rests on long-term fairness and leading by example |
| Crisis command | ⭐⭐⭐ | ☠️☠️☠️☠️ | Without drills there will certainly be chaos on the day; command errors cost lives and injuries |
| Control charts and finding causes | ⭐⭐ | ☠️ | Anyone who can work out a mean and standard deviation can do it |
| Risk register and emergency plans | ⭐⭐ | ☠️ (done well) / ☠️☠️☠️☠️☠️ (not done) | The cost of not doing it only shows when disaster strikes |
| Mediating conflicts and negotiating | ⭐⭐⭐ | ☠️☠️☠️ | Handled badly, disagreement can turn into violence |
| Preventing abuse of power | ⭐⭐⭐ | ☠️☠️☠️☠️☠️ | Once a system escapes supervision, it is very hard to correct peacefully |

---

## 13. Checklists

### 13.1 Before starting a project

- [ ] Is the goal written down clearly? How far must it go to count as finished, and by when?
- [ ] Have tasks been broken down so that each has one person responsible and can be done in a few days?
- [ ] Have the critical path and total duration been worked out? Is there a margin?
- [ ] Are there enough people, materials, tools and food? Will it squeeze out things that must be done?
- [ ] What is most likely to go wrong? Have preventive measures and a person responsible been set?
- [ ] Is there a work log, and who keeps it?
- [ ] Have the irreversible parts been discussed by everyone and put on record?

### 13.2 Review once a quarter

- [ ] Are the organisation chart and group leaders up to date?
- [ ] Can at least two people do each key job?
- [ ] Were last quarter's decisions all carried out? If not, why not?
- [ ] Has the risk register been updated? Have the emergency plans been drilled?
- [ ] Have the records of defects, accidents and near misses been analysed? Which practices were changed?
- [ ] Is anyone overworked for long periods? Are distribution and rotas fair?
- [ ] Are the accounts and key numbers public? Have posts handling money and goods been rotated?
- [ ] Has anyone suffered reprisal for making suggestions or reporting bad news?

---

## Related chapters

- ⏮️ [The Evolution of Thought and Political Institutions](10-evolution-of-thought-and-political-institutions.md) - why power must be supervised, the procedure for community deliberation, thinking tools
- ⏮️ [Higher Mathematics](04-higher-mathematics.md) - statistical inference, sampling, optimisation
- ⏭️ [Printing and Optics](12-printing-and-optics.md) - copying knowledge, making lenses and instruments
- 🔗 [Record-keeping, Trade and Division of Labour](../07-everyday-living-skills/13-record-keeping-trade-and-division-of-labour.md) - bookkeeping, stock, rationing, skills registers, rotas, preventing mistakes and unfairness
- 🔗 [From technology to industry](../11-rebuilding-the-industrial-revolution/12-from-technology-to-industry.md) - factory division of labour, bottleneck operations, standardisation, process cards, labour protection
- 🔗 [Long-term Collapse Survival – rebuilding the community](../03-wilderness-survival/06-long-term-collapse-survival.md#rebuilding-the-community) - how to get organised in the first period after a disaster
- 🔗 [Education and Knowledge Preservation](../07-everyday-living-skills/12-education-and-knowledge-preservation.md) - training successors, preserving records
- 🔗 [Mental Health](../01-first-aid-and-family-health/10-mental-health.md) - looking after yourself and others under long-term stress
- 🔗 [Disaster Response](../02-disaster-response/README.md) - what emergency plans for each kind of disaster contain

---

**Remember: the purpose of management is not to make people obey, but to let a group of ordinary people get things done together and become better after making mistakes. Write plans down, give reasons for decisions, keep power supervised, and make sure someone dares to bring bad news.**
