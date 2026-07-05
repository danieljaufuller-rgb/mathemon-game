# MATHAMON — Complete Build Specification
### A Pokémon-style battle math game built on Singapore Math problem solving · Grades 2–9

---

## 0. INSTRUCTIONS FOR THE IMPLEMENTING MODEL — READ FIRST

You are building this game **in one shot**. Follow this spec exactly. Where the spec is silent, choose the simplest option that satisfies the acceptance checklist in Section 9.

**Hard requirements:**

1. Deliver **ONE file: `index.html`**. All CSS in a `<style>` block, all JS in a `<script>` block. No build step. No external dependencies except the Google Fonts `<link>` given in Section 6.2 (game must still work if fonts fail to load).
2. **No external images, no audio files.** Creatures are emoji. Sounds are generated with the WebAudio API (Section 6.6).
3. **No frameworks.** Vanilla JS (ES6+), vanilla CSS. No React, no jQuery, no Canvas (DOM + CSS animations only).
4. All game data (creatures, moves, regions, question templates) lives in `const` objects at the top of the script, exactly as specified in Section 5 and Section 4.
5. Save/load via `localStorage` using the schema in Section 7.3.
6. Must work on desktop Chrome/Edge/Firefox and mobile Safari/Chrome. Mobile-first responsive (Section 6.7).
7. Implement **at least 12 question templates per grade** (grades 2–9 = 96+ templates minimum), following the schema in Section 4.4, the syllabus tables in Section 4.2, and the fully-worked examples in Section 4.6. Every template must include step-by-step `solution` text.
8. All math must be correct. All division-type questions must generate whole-number answers unless the grade/topic explicitly covers decimals or fractions. Multiple-choice distractors must be unique and never equal the answer.
9. Build in the order given in Section 8.5. Verify against Section 9 before finishing.

Expected size: roughly 4,000–6,000 lines total. Do not cut scope to save length.

---

## 1. GAME OVERVIEW

**Title:** MATHAMON
**Tagline:** "Solve. Battle. Catch 'em all."
**Genre:** Turn-based monster-battling RPG where math problem solving IS the combat system.
**Audience:** Kids in Grades 2–9. Grade is selected by the player and can be changed anytime in Settings.
**Pedagogy:** Singapore Math — emphasis on word problems, bar models, and problem-solving heuristics (model drawing, before–after, work backwards, guess & check, patterns), not raw drill.

**Core fantasy:** You are a Mathamon Trainer. You battle and capture math-creatures, earn badges from Gym Leaders, and become Champion. Every attack you make requires solving a math problem — harder problems power stronger moves.

**The one-sentence design pillar:** *Correct thinking is always rewarded; slow thinking is never punished.* Timers count UP and grant speed bonuses — there is no timeout and no failure from thinking too long.

---

## 2. CORE GAME LOOP

```
Pick grade → Choose starter → World map
  → Enter route node → wild battle (solve problems to attack)
  → weaken wild Mathamon → throw ball + solve capture question → catch it
  → earn XP / coins → level up → evolve (pass Evolution Challenge)
  → clear route → face Gym Leader (multi-step Singapore word problems)
  → earn badge → next region → after 4 badges → Grand Tournament → Champion
  → post-game: complete the Mathadex, hunt shinies, catch the Legendary
```

Session loop is 3–8 minutes per battle. Everything saves automatically after every battle, purchase, and capture.

---

## 3. GAME DESIGN SPEC

### 3.1 Battle system

Turn-based, 1-on-1 (each side has one active Mathamon; player may carry a team of up to 4 and switch, which costs the turn).

**Turn flow:**

1. **Player phase.** Player picks one of: a Move (up to 4 known), Ball (capture attempt, wild battles only), Bag (item), Switch, or Run (wild battles only, always succeeds).
2. If a Move is picked → a math question appears (tier determined by the move — see Moves, Section 5.3). A count-up timer starts.
   - **Correct** → the attack executes. Damage per Section 3.2, including speed/streak bonuses. Show flying attack animation + damage number.
   - **Wrong** → the attack fails ("The move fizzled!"). Show a **Learning Moment** panel: the correct answer + the template's `solution` steps. Player taps "Got it" to continue. The question (template id) is added to the missed-question pool (Section 4.5).
3. **Enemy phase.** The enemy attacks automatically (no question). Player dodge chance: `clamp(5 + (playerSPD - enemySPD)/2, 5, 25)` percent. Otherwise damage per Section 3.2 with all bonuses = 1.0.
4. Repeat until one side's HP reaches 0.

**Victory:** XP + coins (Section 3.5). **Defeat:** if all team members faint, player is returned to the region hub, team fully healed free, and loses 20% of coins (rounded down). No XP is ever lost.

**Question input:** numeric answers via `<input inputmode="decimal">` + big on-screen "ATTACK!" submit button; Enter key also submits. Some templates are multiple choice (4 big tappable buttons). Fractions are answered as text `a/b` and parsed (accept equivalent forms: `6/8` counts for `3/4`; also accept decimal equivalent when it terminates within 2 dp). Decimal answers accepted within ±0.01.

### 3.2 Damage formula

```
damage = floor( ( (2 * attackerLevel / 5 + 2) * movePower * ATK / DEF ) / 50 + 2 )
         * typeMult * speedMult * streakMult * badgeMult )
```

- `typeMult`: 2.0 super effective, 1.0 neutral, 0.5 not very effective (chart in Section 5.1). Show "It's SUPER effective!" / "Not very effective..." text.
- `speedMult` (player only, based on answer time vs the tier's par time — Section 4.3): under 1/3 of par → **1.5 "CRITICAL THINKING!"** (special gold flash); under par → 1.2; over par → 1.0. Never below 1.0.
- `streakMult` (player only, consecutive correct answers across the whole session): 3+ → 1.1, 5+ → 1.25, 10+ → 1.5. Streak flame UI in Section 6.4. Wrong answer resets streak to 0.
- `badgeMult`: 1 + 0.05 × badges earned (player only).
- Minimum damage 1.

### 3.3 Capture system

Only wild Mathamon can be captured. Flow: pick Ball → a **capture question** appears (always tier 2 for the current grade) →

- **Wrong** → ball is consumed, "It broke free!", enemy phase proceeds.
- **Correct** → roll capture: `chance = baseRate * ballMult * (1 - 0.7 * currentHP/maxHP)`, clamped to [0.05, 0.95].
  - `baseRate` by rarity: common 0.60, uncommon 0.40, rare 0.25, legendary 0.10.
  - `ballMult`: Prime Ball 1.0, Great Ball 1.5, Ultra Ball 2.0.
  - Animate the ball: 3 wobbles (CSS keyframes, ~0.7 s each) then success (confetti + "Gotcha!") or break-out. **Near-miss:** if the roll failed by less than 0.10, wobble 3 times before breaking out (this near-miss is deliberate — it drives "one more try").
- Captured Mathamon join the team (if <4) or are recorded in the Mathadex as owned (auto-boxed; a simple "PC" list in the Team screen lets the player swap boxed ↔ team members outside battle).

### 3.4 Leveling, evolution, stats

- **XP on win:** `20 + 8 * enemyLevel`, split nothing — full XP to the active Mathamon. Capture also grants full XP.
- **XP to next level:** `xpNeeded(level) = 10 * level * level` (cumulative per level).
- **Stats at level L:** `stat = floor(base * (1 + 0.08 * (L - 1)))`; HP: `floor(baseHP * (1 + 0.10 * (L - 1)))`. Heal to full HP on level up.
- **Evolution:** at the species' evolution level (roster, Section 5.2), an **Evolution Challenge** triggers after the battle: 3 questions at tier 3. Get all 3 correct → evolution plays (white glow pulse → emoji swaps → name reveal → stat gains shown). Any wrong → "Not yet! [Name] needs more training" and the challenge re-offers at next level-up. Evolution keeps level and moves, upgrades base stats to the evolved species.
- **Moves:** learned automatically by level from the species' type pool (Section 5.3). Max 4; when learning a 5th, player picks one to forget.

### 3.5 Economy and items

Coins: win = `10 + 2 * enemyLevel`; capture bonus +15; gym victory +100; daily streak bonus (Section 3.6).

Shop (at each region hub):

| Item | Price | Effect |
|---|---|---|
| Prime Ball | 20 | capture, mult 1.0 |
| Great Ball | 50 | capture, mult 1.5 |
| Ultra Ball | 120 | capture, mult 2.0 |
| Potion | 25 | heal 50% max HP |
| Super Potion | 60 | heal 100% |
| Revive | 80 | revive fainted at 50% HP |

Player starts with 5 Prime Balls, 2 Potions, 100 coins.

### 3.6 Retention mechanics (the "addictive" layer — implement ALL of these)

1. **Collection drive:** Mathadex shows all 24 species; unseen = "???" gray silhouette (emoji with `filter: brightness(0)`), seen-not-caught = emoji + name only, caught = full stats card. Completion % is shown prominently on the map screen.
2. **Shiny variants:** every wild spawn has a 5% chance to be shiny — gold glow (`filter: drop-shadow(0 0 12px gold)`), ✨ next to its name, 1.2× stats, marked with a star in the Mathadex. Shinies are pure flex/collection value.
3. **Streak fire:** the correct-answer streak counter with 🔥 that grows (Section 6.4). Losing a 10+ streak must feel dramatic (screen desaturates 0.5 s).
4. **Daily play streak:** on load, compare saved date to today. Consecutive day → `dailyStreak+1`, banner "Day N streak! +X coins" where `X = min(10 * dailyStreak, 50)`. Missed a day → reset to 1.
5. **Near-miss captures** (Section 3.3) and evolution reveals as celebration moments (full-screen flash + confetti + sound fanfare).
6. **Badges as permanent power:** each of the 4 badges gives a visible, permanent +5% damage — displayed as badge icons on the map header.
7. **Progress bars everywhere:** XP bar always visible under the active Mathamon; route clear progress (e.g., "2/3 trainers defeated"); Mathadex %.
8. **Mastery stars:** per-topic mastery (Section 4.3) shown as 0–3 stars in a "Report Card" tab of Settings — parents/kids can see topic strength.

### 3.7 Anti-frustration rules

- No hard timers, ever. Timer counts up; bonuses only.
- Wrong answers always show the full worked solution (Learning Moment) before play continues.
- Defeat costs only 20% coins. Never XP, never captures, never progress.
- Question difficulty adapts DOWN quickly (Section 4.3) — three misses in a topic drops the tier.
- "Run" always works in wild battles.
- Free full heal at every region hub ("Math Center").

### 3.8 World structure

4 regions, each = 2 route nodes + 1 gym node, then the finale. Linear unlock (clear all 3 wild battles of a route to open the next node; beat the gym to open the next region).

| Region | Theme / type | Route wild levels | Gym Leader | Leader team (species @ level) | Badge |
|---|---|---|---|---|---|
| 1. Counting Meadows | Numbra | 3–6 | **Captain Ada** | Countbee @7, Addlepup-line mid @9 | Tally Badge |
| 2. Fraction Falls | Fracta | 8–12 | **Chef Rio** | Piecey @12, Wholepie @14 | Slice Badge |
| 3. Shape Canyon | Geomo / Measure | 13–18 | **Ranger Geo** | Pebblet @16, Rulerworm @16, Boulderoid @19 | Angle Badge |
| 4. Puzzle Peaks | Algebra / Data | 19–25 | **Professor X. Ponent** | Datamouse @21, Xolt @23, Variabull @26 | Sigma Badge |
| Finale: Grand Math Tournament | mixed | — | 3 rivals @ 24/26/28 then **Champion Prima** (team of 3 @ 30, incl. Primehorn) | — | Champion title |
| Post-game | — | wilds 28–35 rove all routes | Legendary **Eulerion** appears on Puzzle Peaks after Champion | — | — |

Each region maps to question topic tags (used by the question picker, Section 4.5):

- R1 → `["number","operations","money"]`
- R2 → `["fractions","decimals","ratio","percentage"]`
- R3 → `["geometry","measurement","speed"]`
- R4 → `["algebra","data","probability","mixed"]`
- Tournament/post-game → all tags.

If the selected grade has no templates for a region's tags, fall back to the full grade pool. Gym Leader and Tournament questions are always tier 3 (multi-step word problems); route wilds use the adaptive tier (Section 4.3).

Wild spawns per region: pick from the roster (Section 5.2) matching the region's types, weighted by rarity: common 60%, uncommon 30%, rare 10%. Legendary never spawns randomly.

---

## 4. MATH ENGINE (the heart of the game)

### 4.1 Singapore Math principles to honor

- **Word problems over naked drill.** Tier 2 and tier 3 questions are contextual word problems. Tier 1 may be fluency drill.
- **Bar models (model drawing)** rendered visually for part-whole, comparison, and before–after problems (renderer spec in Section 4.7). Grades 2–6 templates should use bar models wherever the topic fits; grades 7–9 shift to algebraic representation.
- **Heuristics** explicitly used and NAMED in solutions: *draw a model, work backwards, before–after, guess & check, look for patterns, units & parts (ratio)*. The Learning Moment shows the heuristic name as a chip, e.g. `💡 Heuristic: Work Backwards`.
- **CPA progression:** concrete contexts (objects, money, food) → pictorial (bar model shown) → abstract (pure equation) as tiers rise.

### 4.2 Grade → topic syllabus map (Singapore-aligned)

Each grade's templates MUST cover at least the topics listed. `tags` given in brackets are the machine tags used by templates.

**Grade 2 (Primary 2):** addition/subtraction within 1000 with regrouping [number, operations]; multiplication & division tables of 2,3,4,5,10 [operations]; length (m/cm) and mass (kg/g) [measurement]; money — dollars and cents, making amounts, change [money]; 1–2-step word problems using part-whole and comparison bar models [operations].

**Grade 3 (Primary 3):** ×/÷ tables 6,7,8,9; two-step ×/+ problems [operations]; money to $10 000 [money]; equivalent & comparing fractions, fraction of a set [fractions]; time (h/min, duration) [measurement]; area & perimeter of squares/rectangles [geometry]; two-step bar-model word problems [operations].

**Grade 4 (Primary 4):** factors & multiples [number]; mixed numbers & improper fractions, add/subtract like & related fractions [fractions]; decimals to 2 dp, +/−/×/÷ by 1-digit [decimals]; angles (degrees), perpendicular/parallel [geometry]; area/perimeter composite rectangles [geometry]; tables & bar graphs [data]; 2–3-step word problems [operations].

**Grade 5 (Primary 5):** four operations with fractions, fraction × whole, fraction of remainder [fractions]; ratio — equivalent ratios, dividing a quantity in a ratio [ratio]; percentage of a quantity [percentage]; average [data]; area of triangle [geometry]; volume of cuboids [measurement]; classic before–after and units-and-parts bar model problems [ratio, fractions].

**Grade 6 (Primary 6):** divide fractions [fractions]; ratio & changing ratios [ratio]; percentage increase/decrease, discount, GST-style problems [percentage]; speed = distance/time [speed]; circles — area & circumference (use π ≈ 3.14) [geometry]; pie charts [data]; simple algebra — evaluate expressions with one unknown [algebra].

**Grade 7 (Secondary 1):** negative numbers & integer operations [number]; algebraic expressions — simplify, evaluate [algebra]; linear equations in one variable [algebra]; rate, ratio, percentage applications (reverse percentage) [percentage, ratio]; perimeter/area of composite figures [geometry]; approximation & estimation, significant figures [number].

**Grade 8 (Secondary 2):** linear equations & simple inequalities [algebra]; simultaneous linear equations (sum/difference and substitution forms) [algebra]; expansion & factorisation of ax²+bx+c with a=1 [algebra]; Pythagoras' theorem [geometry]; direct & inverse proportion [ratio]; probability of single events [probability].

**Grade 9 (Secondary 3):** quadratic equations solvable by factorisation [algebra]; laws of indices [number]; congruence & similarity — scale factors, similar triangle side lengths [geometry]; trigonometry of right triangles (sin/cos/tan, 2 dp answers) [geometry]; coordinate geometry — gradient & distance between points [algebra].

### 4.3 Difficulty tiers and adaptive logic

Three tiers per grade. Every template declares its tier.

| Tier | Nature | Par time | Used by |
|---|---|---|---|
| 1 | one-step fluency / recall | 20 s | weak moves (power ≤ 50), capture fallback |
| 2 | one/two-step word problem, often bar model | 45 s | standard moves (power 55–80), capture questions |
| 3 | multi-step Singapore word problem, heuristic required | 90 s | strong moves (power ≥ 90), gyms, evolution challenges |

**Adaptive rule (per topic tag, per save):** keep `mastery[tag]` integer starting 0. Correct → +1 (cap 10), wrong → −2 (floor −4). When the question picker selects a template of a requested tier: if `mastery < 0`, downgrade tier by 1 (min 1); if `mastery ≥ 6`, one tier-1 request in three upgrades to tier 2. Gym/evolution questions never downgrade.

**Speed par** is the tier's par time above; the `speedMult` in Section 3.2 uses it.

### 4.4 Question template schema

```js
// Every template is an object in the QUESTION_TEMPLATES array:
{
  id: "g5-ratio-02",          // unique, "g{grade}-{topic}-{nn}"
  grade: 5,                   // 2..9
  tags: ["ratio"],            // topic tags from Section 4.2
  tier: 2,                    // 1 | 2 | 3
  kind: "input",              // "input" (numeric/fraction text) or "mc" (4 options)
  heuristic: "Units & Parts", // named heuristic or null
  generate() {                // returns a fresh randomized instance
    // use rnd(a,b) inclusive-integer helper; enforce constraints so the
    // answer is clean (whole number unless topic is decimals/fractions)
    return {
      text: "...",            // the question, values interpolated
      answer: 42,             // number, or string "3/4" for fraction answers
      accept: null,           // optional array of extra accepted answers
      options: null,          // for kind:"mc": array of 4 {label, correct} shuffled
      barModel: null,         // optional bar model object (Section 4.7)
      solution: [             // ordered steps, shown in Learning Moment
        "Total units = 3 + 5 = 8",
        "8 units = 96, so 1 unit = 96 ÷ 8 = 12",
        "Ben has 5 units = 5 × 12 = 60"
      ]
    };
  }
}
```

**Answer checking:** trim input; integers exact; decimals within ±0.01; fraction strings parsed and compared as values (so `6/8` = `3/4` = `0.75` all pass when answer is `"3/4"`). Reject empty input (shake the input, don't count as wrong).

**MC distractors:** must be plausible error patterns (swapped operation, one-step-short result, off-by-unit), unique, and shuffled.

### 4.5 Question picker

```
pickQuestion(grade, wantedTier, regionTags):
  1. 30% chance AND missedPool not empty → pick a template id from missedPool
     (remove it), regenerate with fresh numbers.  // spaced re-practice
  2. Else filter QUESTION_TEMPLATES by grade, tier (after adaptive
     adjustment per Section 4.3), and tags ∩ regionTags (fallback: grade+tier
     only; final fallback: grade only).
  3. Random pick, call generate(), return instance + template ref.
```

`missedPool` (max 20 ids, FIFO) persists in the save.

### 4.6 Fully-worked example templates (implement these EXACTLY, then follow their pattern for the rest)

At least 12 templates per grade, distributed ≈ 5× tier 1, 5× tier 2, 2× tier 3, covering every topic in that grade's Section 4.2 list at least once. The examples below count toward the quota.

```js
// ---------- GRADE 2 ----------
{ id:"g2-operations-01", grade:2, tags:["operations"], tier:1, kind:"input", heuristic:null,
  generate(){ const a=rnd(120,480), b=rnd(110,499);
    return { text:`${a} + ${b} = ?`, answer:a+b,
      solution:[`Add the ones, tens, then hundreds.`, `${a} + ${b} = ${a+b}`] }; } },

{ id:"g2-operations-02", grade:2, tags:["operations"], tier:2, kind:"input", heuristic:"Draw a Model",
  generate(){ const a=rnd(15,48), b=rnd(6,25);
    return { text:`Ali has ${a} stickers. Ben has ${b} more stickers than Ali. How many stickers do they have altogether?`,
      answer:a+(a+b),
      barModel:{ kind:"comparison", rows:[
        {label:"Ali", units:1, unitLabel:`${a}`},
        {label:"Ben", units:1, unitLabel:`${a}`, extra:`${b}`} ],
        brace:{ label:"?" } },
      solution:[`Ben has ${a} + ${b} = ${a+b} stickers.`,
                `Altogether: ${a} + ${a+b} = ${a+(a+b)} stickers.`] }; } },

{ id:"g2-money-01", grade:2, tags:["money"], tier:2, kind:"input", heuristic:"Work Backwards",
  generate(){ const price=rnd(2,8)*10+5, paid=100; // cents logic in dollars: $x.x5
    return { text:`A toy costs $${(price/10).toFixed(2)}. You pay with a $10 note. How much change do you get? (answer in dollars, e.g. 3.50)`,
      answer:+(10-price/10).toFixed(2),
      solution:[`Change = $10.00 − $${(price/10).toFixed(2)} = $${(10-price/10).toFixed(2)}`] }; } },

// ---------- GRADE 3 ----------
{ id:"g3-operations-01", grade:3, tags:["operations"], tier:1, kind:"input", heuristic:null,
  generate(){ const b=rnd(6,9), k=rnd(3,9), a=b*k;
    return { text:`${a} cookies are packed equally into ${b} boxes. How many cookies are in each box?`,
      answer:k, solution:[`${a} ÷ ${b} = ${k} cookies per box.`] }; } },

{ id:"g3-operations-02", grade:3, tags:["operations"], tier:2, kind:"input", heuristic:"Draw a Model",
  generate(){ const a=rnd(4,12), m=rnd(2,5);
    return { text:`A toy car costs $${a}. A toy plane costs ${m} times as much as the car. How much do the car and the plane cost altogether?`,
      answer:a+m*a,
      barModel:{ kind:"comparison", rows:[
        {label:"Car", units:1, unitLabel:`$${a}`},
        {label:"Plane", units:m} ], brace:{ label:"?" } },
      solution:[`Plane costs ${m} × $${a} = $${m*a}.`,
                `Altogether: $${a} + $${m*a} = $${a+m*a}.`] }; } },

{ id:"g3-fractions-01", grade:3, tags:["fractions"], tier:2, kind:"mc", heuristic:null,
  generate(){ const d=[6,8,10,12][rnd(0,3)], n=rnd(1,d-1);
    // equivalent fraction of n/d simplified vs distractors
    const g=gcd(n,d), ans=`${n/g}/${d/g}`;
    const opts=shuffle([ans, `${n}/${d+2}`, `${n+1}/${d}`, `${d}/${n}`].filter(uniq).slice(0,4));
    return { text:`Which fraction is equal to ${n}/${d} in its simplest form?`,
      answer:ans, options:opts,
      solution:[`Divide top and bottom by ${g}: ${n}/${d} = ${ans}.`] }; } },

// ---------- GRADE 4 ----------
{ id:"g4-decimals-01", grade:4, tags:["decimals","money"], tier:2, kind:"input", heuristic:"Work Backwards",
  generate(){ const p=+(rnd(150,450)/100).toFixed(2), paid=20;
    return { text:`Emma buys 3 books. Each book costs $${p.toFixed(2)}. She pays with a $20 note. How much change does she get?`,
      answer:+(paid-3*p).toFixed(2),
      solution:[`3 books cost 3 × $${p.toFixed(2)} = $${(3*p).toFixed(2)}.`,
                `Change = $20.00 − $${(3*p).toFixed(2)} = $${(paid-3*p).toFixed(2)}.`] }; } },

{ id:"g4-number-01", grade:4, tags:["number"], tier:1, kind:"mc", heuristic:null,
  generate(){ const k=rnd(4,9), wrong=[k*rnd(2,5)+1, k+1, k*2+1];
    const mult=k*rnd(6,9);
    return { text:`Which of these is a multiple of ${k}?`,
      answer:String(mult), options:shuffle([String(mult),...wrong.map(String)]),
      solution:[`${mult} = ${k} × ${mult/k}, so ${mult} is a multiple of ${k}.`] }; } },

// ---------- GRADE 5 ----------
{ id:"g5-ratio-01", grade:5, tags:["ratio"], tier:2, kind:"input", heuristic:"Units & Parts",
  generate(){ const a=rnd(2,5), b=rnd(2,7); if(a===b) return this.generate();
    const u=rnd(4,12), total=(a+b)*u;
    return { text:`The ratio of Ali's marbles to Ben's marbles is ${a} : ${b}. They have ${total} marbles altogether. How many marbles does Ben have?`,
      answer:b*u,
      barModel:{ kind:"comparison", rows:[
        {label:"Ali", units:a}, {label:"Ben", units:b} ],
        brace:{ label:String(total) } },
      solution:[`Total units = ${a} + ${b} = ${a+b}.`,
                `${a+b} units = ${total}, so 1 unit = ${total} ÷ ${a+b} = ${u}.`,
                `Ben = ${b} units = ${b} × ${u} = ${b*u} marbles.`] }; } },

{ id:"g5-fractions-02", grade:5, tags:["fractions"], tier:3, kind:"input", heuristic:"Work Backwards",
  generate(){ const x=rnd(4,12)*5, left=x*3/5;
    return { text:`Sam spent 2/5 of his money on a game. He had $${left} left. How much money did Sam have at first?`,
      answer:x,
      barModel:{ kind:"partwhole", parts:[
        {units:2, label:"spent"}, {units:3, label:`$${left}`} ], brace:{label:"?"} },
      solution:[`Money left = 3/5 of the total = $${left}.`,
                `1/5 = $${left} ÷ 3 = $${left/3}.`,
                `Total = 5 × $${left/3} = $${x}.`] }; } },

// ---------- GRADE 6 ----------
{ id:"g6-percentage-01", grade:6, tags:["percentage"], tier:2, kind:"input", heuristic:null,
  generate(){ const p=rnd(2,10)*20, r=[5,10,15,20,25,50][rnd(0,5)];
    return { text:`A bag costs $${p}. Its price goes up by ${r}%. What is the new price in dollars?`,
      answer:+(p*(1+r/100)).toFixed(2),
      solution:[`${r}% of $${p} = $${(p*r/100).toFixed(2)}.`,
                `New price = $${p} + $${(p*r/100).toFixed(2)} = $${(p*(1+r/100)).toFixed(2)}.`] }; } },

{ id:"g6-speed-01", grade:6, tags:["speed"], tier:2, kind:"input", heuristic:null,
  generate(){ const s=rnd(40,90), t=rnd(2,5), d=s*t;
    return { text:`A car travels ${d} km in ${t} hours. What is its average speed in km/h?`,
      answer:s, solution:[`Speed = Distance ÷ Time = ${d} ÷ ${t} = ${s} km/h.`] }; } },

// ---------- GRADE 7 ----------
{ id:"g7-number-01", grade:7, tags:["number"], tier:1, kind:"input", heuristic:null,
  generate(){ const a=rnd(-5,10), b=rnd(6,20);
    return { text:`The temperature was ${a}°C. It dropped by ${b}°C. What is the new temperature? (use − for negative)`,
      answer:a-b, solution:[`${a} − ${b} = ${a-b}°C.`] }; } },

{ id:"g7-algebra-01", grade:7, tags:["algebra"], tier:2, kind:"input", heuristic:"Work Backwards",
  generate(){ const x=rnd(2,12), a=rnd(2,9), b=rnd(1,20), c=a*x+b;
    return { text:`Solve for x:  ${a}x + ${b} = ${c}`,
      answer:x,
      solution:[`${a}x = ${c} − ${b} = ${c-b}.`, `x = ${c-b} ÷ ${a} = ${x}.`] }; } },

// ---------- GRADE 8 ----------
{ id:"g8-algebra-02", grade:8, tags:["algebra"], tier:3, kind:"input", heuristic:"Units & Parts",
  generate(){ let s=rnd(20,60), d=rnd(2,16); if((s+d)%2) s++;
    return { text:`The sum of two numbers is ${s} and their difference is ${d}. What is the larger number?`,
      answer:(s+d)/2,
      solution:[`Larger + Smaller = ${s}; Larger − Smaller = ${d}.`,
                `Adding both equations: 2 × Larger = ${s+d}.`,
                `Larger = ${(s+d)/2}.`] }; } },

{ id:"g8-geometry-01", grade:8, tags:["geometry"], tier:2, kind:"input", heuristic:"Draw a Model",
  generate(){ const t=[[3,4,5],[5,12,13],[8,15,17],[7,24,25]][rnd(0,3)], k=rnd(1,3);
    const [a,b,c]=t.map(v=>v*k);
    return { text:`A ladder leans against a wall. Its foot is ${a} m from the wall and its top touches the wall ${b} m above the ground. How long is the ladder in metres?`,
      answer:c,
      solution:[`By Pythagoras: ladder² = ${a}² + ${b}² = ${a*a} + ${b*b} = ${a*a+b*b}.`,
                `Ladder = √${a*a+b*b} = ${c} m.`] }; } },

// ---------- GRADE 9 ----------
{ id:"g9-algebra-01", grade:9, tags:["algebra"], tier:3, kind:"input", heuristic:"Guess & Check",
  generate(){ const r1=rnd(2,9); let r2=rnd(2,9); if(r2===r1) r2=r1+1;
    const s=r1+r2, p=r1*r2;
    return { text:`Solve x² − ${s}x + ${p} = 0. Give the LARGER root.`,
      answer:Math.max(r1,r2),
      solution:[`Find two numbers that multiply to ${p} and add to ${s}: ${r1} and ${r2}.`,
                `(x − ${r1})(x − ${r2}) = 0, so x = ${r1} or x = ${r2}.`,
                `Larger root = ${Math.max(r1,r2)}.`] }; } },

{ id:"g9-algebra-02", grade:9, tags:["algebra"], tier:2, kind:"input", heuristic:null,
  generate(){ const x1=rnd(-4,4), y1=rnd(-4,4), m=rnd(-3,3)||2, run=rnd(1,4);
    const x2=x1+run, y2=y1+m*run;
    return { text:`Find the gradient of the line through (${x1}, ${y1}) and (${x2}, ${y2}).`,
      answer:m,
      solution:[`Gradient = (y₂ − y₁) ÷ (x₂ − x₁) = (${y2} − ${y1}) ÷ (${x2} − ${x1}) = ${m}.`] }; } },
```

**Gym-boss example (multi-step, always tier 3; write 2+ per grade in this style):**

```js
{ id:"g5-gym-ratio-01", grade:5, tags:["ratio","mixed"], tier:3, kind:"input", heuristic:"Before–After",
  generate(){ const u=rnd(3,8), give=2*u; // Ali 5u→3u, Ben 3u→5u pattern with transfer
    const aliStart=5*u+give, benStart=3*u;
    return { text:`Ali had $${aliStart} and Ben had $${benStart}. After Ali gave Ben $${give}, they had the same amount of money. How much did each have in the end?`,
      answer:(aliStart+benStart)/2,
      solution:[`Total money stays the same: $${aliStart} + $${benStart} = $${aliStart+benStart}.`,
                `They end equal, so each has $${aliStart+benStart} ÷ 2 = $${(aliStart+benStart)/2}.`,
                `Check: Ali ${aliStart} − ${give} = ${aliStart-give} ✓`] }; } },
```

Helper functions required: `rnd(a,b)` inclusive int, `gcd(a,b)`, `shuffle(arr)`, `uniq` filter. All generators must be pure (no state) and never return impossible/negative-nonsense values — re-roll internally if constraints fail.

### 4.7 Bar model renderer

A function `renderBarModel(bm)` returns an HTML string. Two kinds:

**`kind: "comparison"`** — one bar per row. Each row: label on the left (60 px, right-aligned, bold), then `units` equal boxes (each 34 px wide, 30 px tall, 2 px solid `#2D3142`, filled with the row's color — row 0 `#FFD23F`, row 1 `#4D96FF`, row 2 `#6BCB77`). Optional `unitLabel` text centered in each box; optional `extra` renders one extra dashed box appended with its label. If `brace` present, draw a right-side vertical brace (border-left + serifs, CSS) spanning all rows with the brace label.

**`kind: "partwhole"`** — a single bar of segments from `parts[]`, each with `units` proportional widths and a centered `label`. Brace on top spanning the whole bar with `brace.label`.

Bars must render inside the question panel, max-width 100%, horizontally scrollable if overflowing on small screens. Keep it simple — rectangles, borders, labels. No SVG needed.

---

## 5. CONTENT DATA (copy these tables into code verbatim)

### 5.1 Types and type chart

| Type | Color | Strong vs (2×) | Weak vs (0.5×) |
|---|---|---|---|
| NUMBRA | `#FF6B35` | FRACTA | GEOMO |
| FRACTA | `#4D96FF` | GEOMO | NUMBRA |
| GEOMO | `#6BCB77` | NUMBRA | FRACTA |
| ALGEBRA | `#A06CD5` | DATA | MEASURE |
| DATA | `#FFD23F` | MEASURE | ALGEBRA |
| MEASURE | `#4ECDC4` | ALGEBRA | DATA |

All other matchups 1×. Show a type chip (colored pill) next to every creature name.

### 5.2 Creature roster (all 24 — names, emoji, and numbers are final)

| # | Name | Emoji | Type | HP | ATK | DEF | SPD | Rarity | Evolves to (@level) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Addlepup | 🐶 | NUMBRA | 44 | 48 | 40 | 45 | starter | Multihound @12 |
| 2 | Multihound | 🐕 | NUMBRA | 58 | 63 | 52 | 58 | — | Infinifang @24 |
| 3 | Infinifang | 🐺 | NUMBRA | 76 | 82 | 68 | 74 | — | — |
| 4 | Halfin | 🐟 | FRACTA | 46 | 44 | 44 | 43 | starter | Quartle @12 |
| 5 | Quartle | 🐢 | FRACTA | 62 | 56 | 60 | 50 | — | Fractopus @24 |
| 6 | Fractopus | 🐙 | FRACTA | 80 | 74 | 78 | 62 | — | — |
| 7 | Trianglet | 🦎 | GEOMO | 42 | 46 | 46 | 42 | starter | Polygator @12 |
| 8 | Polygator | 🐊 | GEOMO | 56 | 62 | 60 | 48 | — | Dodecadragon @24 |
| 9 | Dodecadragon | 🐉 | GEOMO | 74 | 84 | 76 | 58 | — | — |
| 10 | Countbee | 🐝 | NUMBRA | 38 | 42 | 34 | 52 | common | Tallyfly @14 |
| 11 | Tallyfly | 🦋 | NUMBRA | 52 | 58 | 46 | 68 | — | — |
| 12 | Pebblet | 🪨 | GEOMO | 46 | 38 | 55 | 28 | common | Boulderoid @16 |
| 13 | Boulderoid | 🗿 | GEOMO | 66 | 54 | 78 | 32 | — | — |
| 14 | Piecey | 🍕 | FRACTA | 40 | 44 | 38 | 46 | common | Wholepie @15 |
| 15 | Wholepie | 🥧 | FRACTA | 60 | 60 | 56 | 52 | — | — |
| 16 | Datamouse | 🐭 | DATA | 36 | 40 | 34 | 58 | common | Chartrat @15 |
| 17 | Chartrat | 🐀 | DATA | 52 | 58 | 48 | 72 | — | — |
| 18 | Rulerworm | 🪱 | MEASURE | 40 | 36 | 44 | 40 | common | Yardsnake @16 |
| 19 | Yardsnake | 🐍 | MEASURE | 58 | 56 | 60 | 54 | — | — |
| 20 | Xolt | 🦊 | ALGEBRA | 42 | 50 | 38 | 56 | uncommon | Variabull @20 |
| 21 | Variabull | 🐂 | ALGEBRA | 64 | 74 | 58 | 60 | — | — |
| 22 | Primehorn | 🦏 | NUMBRA | 70 | 76 | 72 | 40 | rare | — |
| 23 | Probowl | 🦉 | DATA | 58 | 64 | 54 | 66 | rare | — |
| 24 | Eulerion | 🦅 | ALGEBRA | 90 | 92 | 80 | 88 | legendary | — |

Starters offered at game start: Addlepup, Halfin, Trianglet (pick 1). Wild spawn pools per region follow region types (Section 3.8); evolved forms (11, 13, 15, 17, 19, 21) may spawn as "uncommon" in regions 3–4 and post-game.

### 5.3 Moves (shared pool, keyed by type + tier)

Every species knows: its type's T1 move + "Number Nudge" at Lv 1; learns its type's T2 move at Lv 8; its type's T3 move at Lv 18. (Max 4 known — that's exactly 4, no forgetting needed unless you add more.)

| Type | Tier 1 (power 45) | Tier 2 (power 70) | Tier 3 (power 105) |
|---|---|---|---|
| NUMBRA | Quick Count | Number Crunch | Infinity Beam |
| FRACTA | Slice | Half Splash | Denominator Storm |
| GEOMO | Angle Jab | Perimeter Punch | Tessellate Slam |
| ALGEBRA | X Factor | Variable Strike | Quadratic Quake |
| DATA | Tally Tap | Chart Smash | Probability Pulse |
| MEASURE | Unit Poke | Meter Whip | Kilogram Crush |

Generic: **Number Nudge** — NUMBRA-typeless (always 1× type mult), power 40, tier 1. A move's tier = the question tier asked when the player uses it. Higher tier = harder question = bigger hit. Display each move button with its type color, power, and difficulty stars (★ / ★★ / ★★★).

Enemy AI: random known move, weighted 50% T1 / 35% T2 / 15% T3 (tier only affects its power; enemies answer no questions).

### 5.4 Gym Leader dialogue (short, characterful; show before battle)

- Ada: "Numbers are my crew! Count carefully or walk the plank!"
- Rio: "Every great dish is a fraction of genius. Show me your slices!"
- Geo: "The canyon carved these shapes over a million years. Solve them in minutes!"
- X. Ponent: "Let x = your skill. Today we find its true value!"
- Prima (Champion): "Only problem solvers stand here. Show me a beautiful solution!"

---

## 6. UI / DESIGN SPEC

### 6.1 Design language

Kid-friendly, chunky, vibrant, rounded. Big tap targets (min 48 px). Cartoonish depth via solid bottom-borders on buttons (4 px darker shade), NOT drop shadows everywhere. Everything animates briefly (0.15–0.3 s) but nothing blocks input longer than 1.5 s except celebrations.

### 6.2 Palette & typography

```css
--bg:        #EAF6FF;   /* page background, soft sky */
--panel:     #FFFFFF;   /* cards/panels */
--ink:       #2D3142;   /* primary text */
--ink-soft:  #6B7280;   /* secondary text */
--primary:   #FF6B35;   /* main CTA orange */
--primary-d: #E04E1B;   /* CTA bottom border */
--good:      #22C55E;   /* correct, HP high */
--warn:      #FACC15;   /* HP mid */
--bad:       #EF4444;   /* wrong, HP low */
--gold:      #FFD700;   /* crits, shinies, coins */
/* plus the 6 type colors from Section 5.1 */
```

Fonts (single link tag, with fallbacks):
`<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@400;700;800&display=swap" rel="stylesheet">`
Fredoka → headings, buttons, creature names, damage numbers. Nunito → body, question text. Question text ≥ 18 px, line-height 1.5. Fallback stack: `system-ui, sans-serif`.

Panels: `border-radius: 20px`, 1 px border `#D8E3F0`, subtle shadow `0 4px 0 #D8E3F0`.

### 6.3 Screens (implement all; one `<div class="screen">` each, toggled by game state)

1. **TITLE** — big "MATHAMON" logo text (Fredoka 800, letter gradient via `background-clip:text` orange→purple), bouncing starter emoji trio, buttons: Continue (if save exists) / New Game.
2. **GRADE SELECT** — 8 big cards "Grade 2" … "Grade 9" each with a one-line topic teaser (e.g., "×÷ tables · money · bar models"). Warning modal on New Game over an existing save.
3. **STARTER SELECT** — 3 cards with emoji (72 px), name, type chip, base stats bars; confirm dialog "Choose Halfin?".
4. **MAP** — header: player name "Trainer", coins 🪙, daily streak 🔥, badges (4 slots), Mathadex % . Vertical scrolling path of nodes (circles connected by a dotted line): Route nodes (🌿, show `cleared/3`), Gym nodes (🏛️ + leader emoji face 🧑‍✈️👨‍🍳🧑‍🌾🧑‍🔬), Hub nodes (🏥 heal + 🛒 shop), Tournament (🏆), locked nodes grayed with 🔒. Bottom nav bar: Map · Team · Mathadex · Shop · Settings.
5. **BATTLE** — the core screen, layout:

```
┌──────────────────────────────────────┐
│  Wild Tallyfly ✨ Lv12   [NUMBRA]    │   enemy name bar + HP bar
│                          🦋 (96px)   │   enemy sprite, right side
│   🐢 (128px)                         │   player sprite, left, larger
│  Quartle Lv14  [FRACTA]              │   player name bar + HP + XP bar
├──────────────────────────────────────┤
│  message log line ("What will        │
│   Quartle do?")                      │
├──────────────────────────────────────┤
│ [Half Splash ★★] [Slice ★]           │   2×2 move grid (type-colored)
│ [Quick Count ★]  [Number Nudge ★]    │
│ [🎯 Ball] [🎒 Bag] [🔄 Switch] [🏃 Run] │   action row
└──────────────────────────────────────┘
```

   When a move is chosen, the bottom panel is REPLACED by the **Question Panel**: question text (+ bar model if present), input or 4 MC buttons, count-up timer (small, top-right of panel, turns gold while under ⅓ par — hint that a crit is available), streak flame 🔥×N, big ATTACK! button. After answering: panel shows ✔ green flash or ✖ + Learning Moment card (answer, heuristic chip, solution steps, "Got it" button).

6. **MATHADEX** — grid of 24 cards (Section 3.6.1), tap a caught one for detail: stats, type, times used, shiny star.
7. **TEAM** — team of 4 + boxed list; drag not required — tap to select, tap "Move to team / box"; heal item usage here out of battle.
8. **SHOP** — item list with prices, coin balance, buy buttons (disabled if unaffordable).
9. **SETTINGS** — grade selector (changes future questions only), sound on/off, Report Card (per-topic mastery stars), Reset Save (double-confirm).
10. **VICTORY/EVENT overlays** — badge award (confetti), evolution sequence, capture success, defeat screen, champion ending ("You are the MATHAMON CHAMPION!" + stats recap: problems solved, accuracy, best streak).

### 6.4 Animations (CSS keyframes; all listed are required)

- `lunge` — attacker translates 24 px toward foe and back (0.3 s).
- `hitShake` — defender shakes ±6 px, white flash overlay (0.35 s).
- HP bar: width transition 0.6 s ease; color switches green >50%, yellow 20–50%, red <20%.
- `damagePop` — floating damage number rises and fades; gold + 1.4× scale when CRITICAL THINKING.
- `ballWobble` — capture ball (use 🎯 emoji, 40 px) drops on foe, wobbles 3× (rotate ±20°), then burst (scale+fade) on success.
- `evoGlow` — creature pulses white (brightness filter) 3×, swap emoji at peak of 3rd pulse.
- `confetti` — 24 absolutely-positioned colored squares falling with random delays (pure CSS, generated divs).
- `streakPulse` — 🔥 scales 1→1.3→1 on each streak increment; at 10+ add permanent glow.
- Wrong answer: input shakes (`±8px`, 0.3 s) and screen briefly desaturates when a 10+ streak breaks.

### 6.5 Battle backgrounds

Per region, a CSS gradient scene on the battle screen (no images): R1 meadow `linear-gradient(#87CEEB 60%, #90EE90 60%)`, R2 falls `(#87CEEB 55%, #4D96FF 55%)`, R3 canyon `(#FFD8A8 55%, #D2965B 55%)`, R4 peaks `(#B8C6FF 55%, #8A7FD6 55%)`, Tournament `(#2D3142 55%, #A06CD5 55%)`. Two soft cloud shapes (white blurred border-radius divs) drifting slowly (60 s loop).

### 6.6 Sound (WebAudio, no files)

`sfx(name)` helper creating short OscillatorNode sequences: `correct` = C5–E5–G5 rising (0.09 s each, square), `wrong` = 140 Hz sawtooth 0.25 s, `hit` = 80 Hz + quick noise-ish burst, `catch` = C5–E5–G5–C6 fanfare, `levelup` = G4–C5–E5, `badge` = full C-major arpeggio up-down, `click` = 660 Hz 0.04 s sine. Respect the mute setting. Instantiate AudioContext lazily on first user interaction (browser autoplay policy).

### 6.7 Responsive

Single column, `max-width: 520px` centered (game-boy-ish portrait). Battle sprites scale down at <380 px. All interactions tap-friendly; no hover-dependent UI. `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">`.

---

## 7. TECHNICAL ARCHITECTURE

### 7.1 File layout (within the single index.html)

```
<head>: meta, title "Mathamon", fonts link, <style> (all CSS)
<body>: 10 .screen divs (empty shells; JS renders content), overlay root
<script>:
  1. helpers (rnd, gcd, shuffle, clamp, sfx)
  2. DATA: TYPES, TYPE_CHART, MOVES, SPECIES (24), REGIONS, ITEMS, GYMS
  3. QUESTION_TEMPLATES (96+, grouped by grade with comment headers)
  4. question engine: pickQuestion, checkAnswer, renderBarModel
  5. save system: defaultSave(), load(), save(), migrate-safe (try/catch JSON)
  6. game state machine + screen renderers (renderTitle, renderMap, ...)
  7. battle engine (battle state object + phase functions)
  8. boot: load save → TITLE
```

### 7.2 State machine

Global `G = { screen, save, battle }`. Screens: `TITLE, GRADE, STARTER, MAP, BATTLE, DEX, TEAM, SHOP, SETTINGS`. Battle substates: `INTRO → PLAYER_CHOOSE → QUESTION → RESOLVE → ENEMY_TURN → (CAPTURE | VICTORY | DEFEAT | EVOLUTION) → …`. One `render()` function dispatches on `G.screen`; battle re-renders its panels on substate change. Use event delegation on `document.body` for clicks (`data-action` attributes).

### 7.3 Save schema (localStorage key `"mathamon_save_v1"`)

```js
{
  v: 1, grade: 5, sound: true,
  coins: 100, items: { primeball:5, greatball:0, ultraball:0, potion:2, superpotion:0, revive:0 },
  team: [ { speciesId:4, level:14, xp:130, hp:62, shiny:false, nickname:null } ],  // ≤4
  box: [ /* same shape */ ],
  dex: { "4": "caught", "10": "seen", ... },        // speciesId → "seen"|"caught"; shinyCaught: [ids]
  shinyCaught: [],
  badges: 0,                                        // 0..4
  progress: { region:1, node:0, nodeWins:0, champion:false },
  mastery: { "ratio": 3, "fractions": -1, ... },
  missedPool: ["g5-ratio-01", ...],                 // ≤20
  stats: { solved:0, correct:0, bestStreak:0, battles:0 },
  daily: { last:"2026-07-05", streak:3 }
}
```

Save after: every battle end, capture, purchase, team change, setting change. Wrap `JSON.parse` in try/catch → corrupt save falls back to `defaultSave()`.

### 7.4 Key invariants

- Never mutate SPECIES/MOVES/TEMPLATES (they're const data). Derived stats computed from base + level each time.
- The battle enemy object is built fresh per encounter: `{ speciesId, level, hp, maxHp, shiny }`.
- All randomness through `rnd()`. No `async` needed anywhere; use `setTimeout` for animation sequencing.
- Guard double-clicks during animations with a `busy` flag.

---

## 8. BALANCE TARGETS & BUILD ORDER

### 8.1 Balance sanity targets (verify by playtesting mentally)

- Region 1 wilds die in 2–3 correct tier-1/2 answers; the player's starter survives ~6 enemy hits.
- A player answering ~70% correctly clears a region in 15–25 questions.
- Gym leaders should take 6–10 correct answers across their team.
- Champion team ~30 questions total. Post-game wilds give ~2× region-4 XP.

### 8.2 Question distribution requirement

Per grade: ≥12 templates → ≥5 tier 1, ≥5 tier 2, ≥2 tier 3 (at least one tier-3 in gym style). Every topic tag in the grade's Section 4.2 row appears in ≥1 template. Grades 2–6: ≥4 templates with bar models. Grades 7–9: ≥2 MC templates with error-pattern distractors.

### 8.3 Copy tone

Encouraging, playful, never shaming. Wrong answer: "Almost! Here's the trick →". Never "Wrong!" alone. Exclamation marks welcome (this is a kids' game). Keep all reading at or below the selected grade's level.

### 8.4 Things you must NOT do

- No external assets besides the fonts link. No CDN scripts. No cookies. No network calls.
- No alert()/confirm()/prompt() — build modal divs.
- No penalty timers. No lives systems. No ads/paywall mechanics.

### 8.5 Build order (follow strictly)

1. HTML shells + CSS design system (palette, buttons, panels, screens).
2. Helpers + all DATA blocks (Section 5) + save system.
3. Question engine + all 96+ templates + bar model renderer. **Test several generators mentally for correctness before proceeding.**
4. Screen renderers: TITLE → GRADE → STARTER → MAP.
5. Battle engine end-to-end (moves, question panel, damage, enemy turn, victory/defeat).
6. Capture, XP/levels, evolution challenge, learning moments, streaks.
7. Gyms, tournament, badges, regions/unlock logic.
8. Mathadex, Team, Shop, Settings, Report Card.
9. Retention layer: daily streak, shinies, confetti, sounds, animations polish.
10. Full acceptance pass (Section 9).

---

## 9. ACCEPTANCE CHECKLIST (all must pass)

1. Opens as a single `index.html` from disk (file://) with no console errors.
2. New Game → grade select (2–9) → starter select → map, and this flow saves/restores after refresh.
3. Every grade produces questions; changing grade in Settings changes question difficulty immediately.
4. All division/whole-number templates never produce fractional answers where inappropriate; fraction answers accept equivalent forms; decimal answers accept ±0.01.
5. Wrong answer → attack fails → Learning Moment shows numbered solution steps + heuristic chip → play continues.
6. Bar models render for the bar-model templates on grades 2–6 (comparison AND part-whole kinds).
7. Correct answer under ⅓ par time triggers CRITICAL THINKING (gold, 1.5×).
8. Streak multiplier applies at 3/5/10 and resets on a miss; streak flame visible during battle.
9. Type effectiveness works and announces "super effective"/"not very effective".
10. Capture: ball → tier-2 question → wobble animation → catch or break-out; near-miss shows 3 wobbles; caught Mathamon appears in team/box and Mathadex.
11. Level-up raises stats and heals; at evolution level the 3-question Evolution Challenge triggers; success plays the evolution animation and swaps species.
12. All 4 gyms + tournament are beatable; badges display and grant +5% damage each; champion ending screen shows stats recap.
13. Defeat → return to hub, healed, −20% coins, nothing else lost.
14. Shop buys/uses all 6 items; coins never go negative.
15. Mathadex tracks seen/caught/shiny states for all 24 species with completion %.
16. Shinies spawn (~5%), render with gold glow, and are recorded.
17. Daily streak banner fires on consecutive-day loads.
18. Sound effects play (and mute toggle works) after first user interaction.
19. Fully playable by touch on a 375 px-wide screen; question text ≥18 px.
20. Report Card shows per-topic mastery stars for the current grade.
21. localStorage save survives refresh; corrupt save (manually mangled) falls back to a fresh save without crashing.
22. No alert/confirm/prompt anywhere; no external requests except Google Fonts.

---

*End of specification. Build exactly this. Where you must improvise, stay inside the design pillars: correct thinking rewarded, slow thinking never punished, Singapore-style problem solving front and center.*
