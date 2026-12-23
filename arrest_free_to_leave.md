### MASTER FLOWCHART: Stop → Arrest → Search → Force

```
START: Did police seize the person?
  |
  |-- NO (consensual encounter, person free to leave)
  |     -> No 4th Amendment issue. Officer can talk, ask questions.
  |     -> BUT: If officer's words / tone / show of authority makes a
  |        reasonable person feel NOT free to leave, it BECOMES a seizure.
  |        Go to STOP below.
  |
  |-- YES (stop, detention, arrest, handcuffs, patrol car, cell)
        |
        v
STEP 1: THE STOP
```

#### Step 1: The Stop — Was There Reasonable Suspicion?

**Question:** Did officer have specific, articulable facts that crime was afoot?

| Answer | Law | Result |
| --- | --- | --- |
| **Yes — real facts** (erratic driving, matched description, smelled weed + admission) | *Terry v. Ohio*, 392 U.S. 1 (1968) | **GO to Step 2** |
| **Yes, but mistake of law was reasonable** (thought 2 brake lights required, law ambiguous) | *Heien v. North Carolina*, 574 U.S. 54 (2014) | **GO to Step 2** — Reasonable mistake saves it |
| **No — hunch only** (“he looked nervous,” “in high-crime area” alone) | *Terry* | **STOP — Unlawful seizure. Suppress all fruit.** |
| **No — stated reason invented** (video shows he DID signal, brake light worked) | *Whren* does NOT save invented facts + *Scott v. Harris* video rule | **STOP — Contrived stop. Suppress.** |

**Pretext Check (inside Step 1):**
- If stated violation is **real** → *Whren v. United States*, 517 U.S. 806 (1996) — Motive irrelevant. Even if officer wanted drugs, stop is lawful. **GO to Step 2.**
- If stated violation is **invented** → Not *Whren*. That’s false arrest. **STOP.**

```
If STOP was lawful:
  |
  v
STEP 2: THE ARREST
```

#### Step 2: The Arrest — Was There Probable Cause?

**Question:** Would a prudent person believe suspect committed / is committing an offense?

**A) Warrant Arrest**

```
Was there a warrant?
  |-- YES -> Was warrant affidavit truthful?
  |     |-- YES, but judge was wrong on probable cause
  |     |     -> *Leon* good faith? 
  |     |        |-- Federal court: YES, evidence IN (*Leon*)
  |     |        |-- NJ court: NO, evidence OUT (*Novembrino*)
  |     |        |-- WY court: Litigable — argue WY Const. Art. 1 §4
  |     |
  |     |-- NO, affidavit contained knowing / reckless lie
  |           -> *Franks v. Delaware* surgery:
  |              Strike lie / Add back omission -> Re-test PC
  |              |-- PC survives? Evidence IN
  |              |-- PC collapses? Warrant VOID. Evidence OUT.
  |                 No *Leon* good faith. No qualified immunity (*Malley*).
  |
  |-- NO WARRANT -> Go to B below
```

**B) Warrantless Arrest**

| Situation | Law | Result |
| --- | --- | --- |
| **Probable cause for any offense, even minor / fine-only** (seatbelt, jaywalking, warrant) | *Atwater v. Lago Vista*, 532 U.S. 318 (2001) + *Whren* | **Arrest LAWFUL. GO to Step 3.** |
| **Probable cause based on good-faith reliance on law later held unconstitutional** | *Michigan v. DeFillippo*, 443 U.S. 31 (1979) | **Arrest LAWFUL. GO to Step 3.** |
| **No probable cause, but officer reasonably but mistakenly believed there was** | *Anderson v. Creighton*, 483 U.S. 635 (1987) — Arguable PC | **Arrest unlawful, but officer gets qualified immunity for civil suit. Evidence still suppressed.** |
| **No probable cause, facts invented** | False arrest | **STOP — Arrest unlawful. Suppress. No QI.** |
| **No probable cause, officer ignored obvious exculpatory evidence** (video shows someone else, receipt = alibi) | Failure to investigate exculpatory evidence defeats QI | **STOP — Arrest unlawful. Suppress. No QI.** |
| **Arrest for “resisting / obstruction / disorderly” where underlying order / arrest was unlawful** | Resisting requires lawful arrest; Obstruction requires lawful order | **STOP — Cover charge collapses. Suppress.** |

**Retaliation Check (inside Step 2):**
- If PC existed → *Nieves v. Bartlett*, 587 U.S. 391 (2019) — Retaliatory arrest claim **fails** as matter of law, **UNLESS** *Nieves* exception: Objective evidence that similarly situated people not engaged in speech were not arrested.
- If city has documented pattern of retaliation → *Lozman v. City of Riviera Beach*, 585 U.S. 87 (2018) — Claim can proceed even if PC existed.
- If NO PC + retaliatory motive → Claim survives.

**Post-Arrest Check:**
- *Gerstein v. Pugh*, 420 U.S. 103 (1975) — Must get prompt judicial determination of PC for extended detention.
- *County of Riverside v. McLaughlin*, 500 U.S. 44 (1991) — Generally within 48 hours. If no PC at *Gerstein* hearing → Release.

```
If ARREST was lawful:
  |
  v
STEP 3: THE SEARCH
```

#### Step 3: The Search — Was There a Warrant or Exception?

```
Was there a search warrant?
  |-- YES -> Was affidavit truthful? (See Step 2A *Franks* surgery)
  |     |-- YES -> Was warrant particular? (place + items)
  |     |     |-- YES -> Search lawful if within scope. GO to Step 4.
  |     |     |-- NO, facially deficient (blank items section)
  |     |           -> *Groh v. Ramirez*, 540 U.S. 551 (2004)
  |           -> Warrant so deficient no officer could rely. STOP.
  |     |
  |     |-- NO -> *Franks* surgery -> PC survives? IN / PC fails? OUT
  |
  |-- NO WARRANT -> Was there an exception?
        |
        |-- Search incident to arrest (*Chimel / Riley*)
        |     |-- Person + wingspan? YES
        |     |-- Phone? NO — Need warrant (*Riley v. California*)
        |
        |-- Automobile (*Carroll*)
        |     |-- PC that car contains contraband? YES -> Search car
        |
        |-- Plain view (*Horton*)
        |     |-- Officer lawfully present + incriminating character immediately apparent? YES
        |
        |-- Consent (*Schneckloth*)
        |     |-- Voluntary + unequivocal? YES
        |
        |-- Exigent circumstances / Hot pursuit / Emergency aid
        |     |-- Imminent danger / destruction / escape? YES
        |
        |-- Trash pull (*Greenwood*)
        |     |-- Trash at curb, exposed to public? YES — No privacy (federal)
        |     |-- BUT: NJ (*Hempele*) / VT (*Morris*) — State constitution may protect
        |
        |-- Digital / CSLI
        |     |-- Cell phone search? Need warrant (*Riley*)
        |     |-- 7+ days CSLI? Need warrant (*Carpenter*)
        |     |-- Real-time location? Need warrant (most courts)
        |     |-- Emails in cloud / abroad? Need SCA warrant + CLOUD Act
        |
        |-- NONE of above?
              -> STOP — Warrantless search presumptively unreasonable. Suppress.
```

**Exclusionary Rule Check (inside Step 3):**
- If search was unlawful, evidence is fruit of poisonous tree → Suppress, **UNLESS**:
    - Independent source
    - Inevitable discovery
    - Attenuation
    - Good-faith reliance on warrant (*Leon* — federal) / No good-faith (*Novembrino* — NJ)

```
If SEARCH was lawful (or saved by exception):
  |
  v
STEP 4: THE FORCE
```

#### Step 4: The Force — Was Force Reasonable *At That Second*?

**First, identify custody status — this picks the test:**

| Status | Amendment | Test | Case |
| --- | --- | --- | --- |
| Free citizen during arrest / stop | 4th Amdt. | Objective reasonableness | *Graham v. Connor*, 490 U.S. 386 (1989) |
| Pretrial detainee in holding cell / jail | 14th Amdt. | Objective unreasonableness (no need to prove subjective intent) | *Kingsley v. Hendrickson*, 576 U.S. 389 (2015) |
| Convicted prisoner | 8th Amdt. | Malicious and sadistic vs. good-faith discipline | *Whitley v. Albers*, 475 U.S. 312 (1986) + *Hudson v. McMillian*, 503 U.S. 1 (1992) |

**Then run the 5-Question Test:**

**Q1. What was the threat *at that exact second*?**
- Threat = suspect reaching for gun, lunging, choking, fleeing with weapon → Force may be justified
- No threat = suspect handcuffed, seated, prone, compliant, hands up → Force likely unjustified
- Deadly force rule: *Tennessee v. Garner*, 471 U.S. 1 (1985) — Deadly force only if PC suspect poses significant threat of death / serious injury

**Q2. Was there a less-forceful alternative?**
- Could officer step back, wait, call supervisor, use verbal de-escalation? If yes and officer didn’t try, points to unreasonableness (*Kingsley*, *Lombardo*)

**Q3. How long did force last?**
- 5 seconds to gain control vs. 15 minutes prone on handcuffed + shackled person → *Lombardo v. City of St. Louis*, 594 U.S. 464 (2021) — Duration + prone + restraint = careful context analysis required. **STOP if prolonged.**

**Q4. Does video contradict the report?**
- *Scott v. Harris*, 550 U.S. 372 (2007) — If video blatantly contradicts officer’s version, court should not credit officer’s version.
- Report says “lunged” / Video shows seated with hands cuffed → **Invented self-defense fails.**

**Q5. Is the language retaliatory?**
- “Avenging me,” “teach him a lesson,” laughing, “he deserved it” → Evidence of malicious / sadistic purpose under *Whitley / Hudson*, not self-defense.
- Good-faith discipline language: “Stop resisting, I’m trying to cuff you, calm down” → Points to good faith.

**Force Outcomes:**

| Finding | Result |
| --- | --- |
| Force objectively reasonable at that second | Lawful. No liability. |
| Force objectively unreasonable, but isolated negligence / mistake | Evidence may be suppressed, but officer may get QI for civil suit (*Herring* scale) |
| Force deliberate / reckless / grossly negligent / systemic | Suppress + No QI + Possible §242 criminal prosecution |
| Force malicious and sadistic against restrained person | 8th Amendment violation even without serious injury (*Hudson*). Possible §242 prosecution. |

### The One-Page Cheat Sheet — Cases by Decision Point

| Decision Point | If Officer Wins, Cite... | If Defense / Plaintiff Wins, Cite... |
| --- | --- | --- |
| **Stop — Pretext** | *Whren* | Invented facts = no *Whren* |
| **Stop — Mistake of law** | *Heien* (reasonable mistake) | Unreasonable mistake |
| **Arrest — Minor offense** | *Atwater* | No PC for that offense |
| **Arrest — Retaliation** | *Nieves* (PC defeats claim) | *Nieves* exception / *Lozman* pattern |
| **Arrest — No PC** | *Anderson* (arguable PC = QI) | No arguable PC = no QI |
| **Warrant — Judge wrong** | *Leon* (federal) | *Novembrino* (NJ) / WY Art. 1 §4 argument |
| **Warrant — Officer lied** | *Franks* surgery, PC survives | *Franks* surgery, PC collapses + *Malley* |
| **Warrant — Facially deficient** | — | *Groh* |
| **Search — Phone** | — (need warrant) | *Riley* |
| **Search — CSLI** | — (need warrant for 7+ days) | *Carpenter* |
| **Search — Trash** | *Greenwood* (federal) | *Hempele* (NJ) / *Morris* (VT) |
| **Force — During arrest** | *Graham* objective reasonableness | *Graham* factors fail |
| **Force — Pretrial detainee** | *Kingsley* objective test | Force objectively unreasonable |
| **Force — Prisoner** | *Whitley* good-faith discipline | *Hudson* malicious / sadistic |
| **Force — Prone + restrained** | — | *Lombardo* duration + restraint |
| **Force — Video contradicts** | *Scott* (if video helps officer) | *Scott* (if video contradicts officer) |
| **Force — Deadly** | *Garner* (significant threat) | *Garner* (no significant threat) |
| **Evidence — Lost / destroyed** | *Youngblood* (need bad faith for potentially useful) | *Brady* (materially exculpatory) |

### How to Use This in a Real Case

1. **Write the timeline** — Second by second. When was the stop? When was the arrest? When was the search? When was the force?
2. **Pick the custody status at each second** — The test changes the moment handcuffs go on.
3. **Ask “Was the stated reason true at that second, and can the officer prove it with video / documents?”** — If the answer is no at *any* step, everything after that step is fruit.
4. **Don’t argue motive first.** Argue facts first. *Whren* and *Graham* both say motive doesn’t matter if objective facts support the officer. The way to beat a bad officer is to show the objective facts *don’t* support him.

---

That’s the full arc:

**Stop → Arrest → Warrant → *Franks* → *Leon / Novembrino* → Search → Force → Contrived Reasons**
