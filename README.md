```markdown
# Law, Justice, and Film

**Law, Justice, and Film — A 20-Week Syllabus**

Cases × Films × Books × Documentaries × Educational Films × Streaming

> Each week: 1 Case + 1 Narrative Film + 1 Documentary + 1 Educational Film + 1 Book
> Each film is taught through the case that governs it.
> Each case is taught through the film that shows it.

---

## How to Use This Repo

| You are... | Start here |
|---|---|
| Law student | `cases.md` → read case → watch film |
| Film student | `syllabus.csv` → watch film → read book |
| Teacher | `README.md` Week-by-week below → assign film + book excerpt |
| Self-study | `streaming.md` → free via Kanopy / PBS / Criterion |

**Streaming rule:** Check `streaming.md` first. Most films are free on Kanopy / Hoopla / PBS / Criterion.

**Cases rule:** All cases are free on CourtListener / Oyez / Cornell LII. Links in `cases.md`.

**Books rule:** 5 essential books = ~$63 new / ~$20 used. See `books.md`.

---

## Master Table — 20 Weeks

| Week | Case | Narrative Film | Documentary | Educational Film | Book |
|---|---|---|---|---|---|
| 1 | *In re Winship* (1970) | *12 Angry Men* (1957) | *Frontline: Inside the Jury* (2000) | Annenberg: Reasonable Doubt (15 min) | *Twelve Angry Men* — Rose |
| 2 | *Gideon* (1963) | *To Kill a Mockingbird* (1962) | *Gideon’s Army* (2013) | Annenberg: Right to Counsel (20 min) | *To Kill a Mockingbird* — Lee |
| 3 | M’Naghten / MPC | *Anatomy of a Murder* (1959) | *The Staircase* (2018) — expert | Lubet: Trial Advocacy Ch. 1 | *Anatomy of a Murder* — Traver |
| 4 | *Daubert* (1993) | *My Cousin Vinny* (1992) | *Innocence Files* Ep. 3-4 | Innocence Project: Junk Science (15 min) | *Trial Advocacy* — Lubet |
| 5 | *Brady* (1963) | *The Thin Blue Line* (1988) | *Innocence Files* Ep. 1-2 | Innocence Project: Brady (12 min) | *Picking Cotton* |
| 6 | *Miranda* (1966) + *J.D.B.* (2011) | *When They See Us* (2019) | *Central Park Five* (2012) | *Frontline: The Confessions* (2010) | *Central Park Five* — Burns |
| 7 | *Furman / Gregg / McCleskey* | *Just Mercy* (2019) | *Deadline* (2004) | DPIC: Race + Death Penalty (10 min) | *Just Mercy* — Stevenson |
| 8 | 8th Amendment | *Dead Man Walking* (1995) | *At the Death House Door* (2008) | *Frontline: Death Penalty* (2000) | *Dead Man Walking* — Prejean |
| 9 | *Gideon* (1963) | *Gideon’s Trumpet* (1980) | *Gideon’s Army* (2013) | Annenberg: Gideon (20 min) | *Gideon’s Trumpet* — Lewis |
| 10 | *Moritz / Reed / Craig* | *On the Basis of Sex* (2018) | *RBG* (2018) | ACLU: RBG Strategy (8 min) | *My Own Words* — Ginsburg |
| 11 | *Williams / VRA / Shelby* | *Selma* (2014) | *Eyes on the Prize* Ep. 6 (1987) | Brennan: Shelby Explained (10 min) | *Why We Can’t Wait* — King |
| 12 | 13th Amendment | *13th* (2016) | *Slavery by Another Name* (2008) | Khan: Due Process (8 min) | *New Jim Crow* — Alexander |
| 13 | Iranian Family Law | *A Separation* (2011) | *Taxi* (2015) | ICTJ: Truth Commissions (12 min) | *A Separation* — Farhadi screenplay |
| 14 | Rabbinical Courts | *Gett* (2014) | *Unorthodox* (2012, book/doc) | Annenberg: Religion + Law | *Gett* — Elkabetz screenplay |
| 15 | Sedition / *Barker* | *Court* (2014) | *Time: Kalief Browder* (2017) | Vera: Speedy Trial (8 min) | *Annihilation of Caste* — Ambedkar |
| 16 | *Calley* / Nuremberg | *A Few Good Men* (1992) + *Official Story* (1985) | *My Lai* (2010) + *Act of Killing* (2012) | Army: Law of War (20 min) | *A Few Good Men* — Sorkin play |
| 17 | *Daubert* (1993) | *The Staircase* (2018) | *Innocence Files* Ep. 3-4 | NAS: Forensic Science (10 min) | *Forensics* — McDermid |
| 18 | §1983 / Policing | *Crime + Punishment* (2018) | *The Force* (2017) | Vera: Policing (10 min) | *New Jim Crow* Ch. 2 — Alexander |
| 19 | *Sheppard* (1966) | *Making a Murderer* (2015) | *O.J.: Made in America* (2016) | Annenberg: Sheppard (20 min) | *Run of His Life* — Toobin |
| 20 | All Cases | *13th* + *Court* + Student Pitches | *Act of Killing* + *Look of Silence* | ICTJ: Transitional Justice (12 min) | *Just Mercy* + *Gideon’s Trumpet* — revisit |

---

## Citation Graph — How Cases Connect

See `cases.md` for full graph. 

Summary:


CHAIN 1: DEFENSE
Betts (1942) → Gideon (1963) → Miranda (1966) → Brady (1963) → Strickland (1984) → J.D.B. (2011)
Films: Gideon’s Trumpet → When They See Us → Thin Blue Line → Just Mercy

CHAIN 2: DEATH PENALTY
Furman (1972) → Gregg (1976) → McCleskey (1987) → Atkins (2002) → Roper (2005)
Films: Dead Man Walking → Just Mercy → Deadline

CHAIN 3: GENDER
Moritz (1972) → Reed (1971) → Craig (1976) → VMI (1996)
Films: On the Basis of Sex → RBG

CHAIN 4: MEDIA
Sheppard (1966) → Nebraska Press (1976) → Richmond (1980) → Skilling (2010)
Films: Making a Murderer → O.J.: Made in America

HUB: Just Mercy connects Chain 1 + Chain 2 + Chain 4
HUB: 13th connects Chain 2 + Chain 3 + Shelby
HUB: Court connects Chain 1 + Brandenburg + Barker



**Data source:** CourtListener Citation Graph — https://github.com/freelawproject/courtlistener
**API:** `https://www.courtlistener.com/api/rest/v4/opinions-cited/`
**Parser:** https://github.com/freelawproject/eyecite

---

## Files in This Repo

| File | What it is |
|---|---|
| `README.md` | This file — master table, how to use |
| `syllabus.csv` | 20 weeks, machine-readable — import to Notion / Airtable / Google Sheets |
| `cases.md` | Full case list, citation graph, Oyez / Cornell / CourtListener links |
| `books.md` | Book × Film × Case, purchase links, 5 essential books |
| `streaming.md` | Streaming / access links, Kanopy / PBS / Criterion / Netflix, rent prices |
| `cases.json` | Citation graph — nodes = cases, edges = citations, films attached — for visualization |
| `films.json` | All films — title, year, country, theme, legal_topic, syllabus_week, streaming |
| `sources.md` | Official copies of laws + cases, with court level labeled |

---

## 5 Essential Books — Buy These First

1. *Gideon’s Trumpet* — Anthony Lewis — $16.00 — https://www.amazon.com/Gideons-Trumpet-Prisoner-Supreme-Court/dp/0679723129
2. *Just Mercy* — Bryan Stevenson — $10.93 — https://www.amazon.com/Just-Mercy-Story-Justice-Redemption/dp/081298496X
3. *The New Jim Crow* — Michelle Alexander — $14.99 — https://www.amazon.com/dp/1620971933/
4. *To Kill a Mockingbird* — Harper Lee — ~$10.00 — ISBN 9780061120084
5. *My Own Words* — Ruth Bader Ginsburg — $11.00 — https://www.amazon.com/Own-Words-Ruth-Bader-Ginsburg/dp/1501145258

**Total: ~$62.92 new / ~$20 used**

---

## Streaming — Cheapest Plan

- **Free:** Kanopy (library) + Hoopla + PBS App + Innocence Project YouTube + Annenberg
- **$10.99/mo:** Criterion Channel — *Rashomon, Trial, Anatomy, Thin Blue Line, Act of Killing*
- **$15.49/mo:** Netflix 1 month — *When They See Us, 13th, Staircase, Making a Murderer, Innocence Files*
- **$3.79 × 5:** Amazon Prime rent — *Just Mercy, Dead Man Walking, Green Mile, Gideon’s Trumpet, A Few Good Men*

**Total for whole syllabus: ~$45 + library free**

See `streaming.md` for per-film links.

---

## License

- Syllabus, tables, and notes: **CC BY 4.0** — use, adapt, teach, credit.
- Films, books, cases: © their respective owners. Links only, no piracy.
- Case opinions: Public domain (US government works).

---

## Contributing

PRs welcome for:
- New films (with case + country + theme)
- Streaming updates (JustWatch changes fast)
- Corrections to case citations

Please add: `title, year, country, case, theme, streaming_link, source`
```
