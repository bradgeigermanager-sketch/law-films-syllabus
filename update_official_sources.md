**Official Sources**.

### Source hierarchy to use in the repo

1. **Official / government** — use first when it exists
      - U.S. Supreme Court opinions: `supremecourt.gov` / `govinfo.gov`
      - Constitution: `constitution.congress.gov` / `archives.gov`
      - Federal statutes: `govinfo.gov` / `uscode.house.gov` / `law.cornell.edu/uscode`
      - International: UN, ICTJ, official tribunal sites

2. **Readable / teaching** — use second
      - Cornell LII: full opinions, clean formatting
      - Oyez: audio + plain-language summaries
      - CourtListener: citation graph, cited-by counts

3. **Not official / not free** — label it
      - Model Penal Code: © American Law Institute, not public domain. Link to Cornell Wex summary, not a pirated PDF.
      - M'Naghten: 1843 English case. No U.S. government copy. Use BAILII / Cornell Wex.

---

## Laws — official text

### U.S. Constitution

- **Full Constitution — Library of Congress, Constitution Annotated**
  https://constitution.congress.gov/constitution/
- **13th Amendment — National Archives, milestone document + image of original**
  https://www.archives.gov/milestone-documents/13th-amendment
- **Bill of Rights / Amendments 1, 5, 6, 8, 13, 14, 15** — all in the Constitution Annotated link above. Use that as the single canonical link, then deep-link by amendment in the week tables.

Weeks that need it:
- Week 1: 5th + 14th Amdt — Due Process / *Winship*
- Week 2 / 9: 6th + 14th Amdt — counsel / *Gideon*
- Week 6: 5th Amdt — self-incrimination / *Miranda*
- Week 7 / 8: 8th Amdt — cruel and unusual / death penalty
- Week 10: 14th Amdt — Equal Protection / gender cases
- Week 11: 1st + 15th Amdt — march / voting
- Week 12: 13th Amdt — slavery / involuntary servitude

### Federal statutes

- **Voting Rights Act of 1965 — GovInfo, official compilation, Pub. L. 89-110, 79 Stat. 437**
  https://www.govinfo.gov/app/details/COMPS-350
  PDF: https://www.govinfo.gov/content/pkg/COMPS-350/pdf/COMPS-350.pdf
    - Week 11: *Williams / VRA / Shelby*

- **42 U.S.C. § 1983 — Civil action for deprivation of rights**
  https://www.law.cornell.edu/uscode/text/42/1983
    - Official parallel: `uscode.house.gov` — 42 U.S.C. § 1983. Cornell is the readable mirror; the statute itself is public domain.
    - Week 18: §1983 / policing

- **Model Penal Code § 4.01 — Insanity**
  https://www.law.cornell.edu/wex/model_penal_code_insanity_defense
    - Label: "Summary, not full official text. MPC © American Law Institute."
    - Week 3: M'Naghten / MPC

---

## Cases — official + readable links

Pattern to use everywhere in `cases.md`:

> **Official:** GovInfo / SupremeCourt.gov  
> **Read:** Cornell LII  
> **Listen / Summary:** Oyez  
> **Citations:** CourtListener

### Chain 1: Defense

| Case | Official / Read link |
| --- | --- |
| *Betts v. Brady* (1942), 316 U.S. 455 | https://www.law.cornell.edu/supremecourt/text/316/455 |
| *Gideon v. Wainwright* (1963), 372 U.S. 335 | https://www.law.cornell.edu/supremecourt/text/372/335 |
| *Miranda v. Arizona* (1966), 384 U.S. 436 | https://www.law.cornell.edu/supremecourt/text/384/436 |
| *Brady v. Maryland* (1963), 373 U.S. 83 | https://www.law.cornell.edu/supremecourt/text/373/83 |
| *Giglio v. United States* (1972), 405 U.S. 150 | https://www.law.cornell.edu/supremecourt/text/405/150 |
| *Strickland v. Washington* (1984), 466 U.S. 668 | https://www.law.cornell.edu/supremecourt/text/466/668 |
| *J.D.B. v. North Carolina* (2011), 564 U.S. 261 | https://www.law.cornell.edu/supremecourt/text/564/261 |
| *In re Winship* (1970), 397 U.S. 358 — **missing from `cases.md`, add it** | https://www.law.cornell.edu/supremecourt/text/397/358 |

Oyez for all of the above: search `oyez.org/cases/[year]/[docket]` — keep the existing Oyez links in `cases.md`, they were mostly correct except *Betts*.

### Chain 2: Death Penalty

| Case | Link |
| --- | --- |
| *Furman v. Georgia* (1972), 408 U.S. 238 | https://www.law.cornell.edu/supremecourt/text/408/238 |
| *Gregg v. Georgia* (1976), 428 U.S. 153 | https://www.law.cornell.edu/supremecourt/text/428/153 |
| *McCleskey v. Kemp* (1987), 481 U.S. 279 | https://www.law.cornell.edu/supremecourt/text/481/279 |
| *Atkins v. Virginia* (2002), 536 U.S. 304 | https://www.law.cornell.edu/supremecourt/text/536/304 |
| *Roper v. Simmons* (2005), 543 U.S. 551 | https://www.law.cornell.edu/supremecourt/text/543/551 |

### Chain 3: Gender

| Case | Link |
| --- | --- |
| *Moritz v. Commissioner* (1972), 469 F.2d 466 — 10th Cir., not SCOTUS | https://www.law.cornell.edu — search CourtListener for 469 F.2d 466; add note: "No SCOTUS opinion — Tax Court / 10th Cir." |
| *Reed v. Reed* (1971), 404 U.S. 71 | https://www.law.cornell.edu/supremecourt/text/404/71 |
| *Craig v. Boren* (1976), 429 U.S. 190 | https://www.law.cornell.edu/supremecourt/text/429/190 |
| *United States v. Virginia / VMI* (1996), 518 U.S. 515 | https://www.law.cornell.edu/supremecourt/text/518/515 |

### Chain 4: Media / Fair Trial

| Case | Link |
| --- | --- |
| *Sheppard v. Maxwell* (1966), 384 U.S. 333 | https://www.law.cornell.edu/supremecourt/text/384/333 |
| *Nebraska Press Assn. v. Stuart* (1976), 427 U.S. 539 | https://www.law.cornell.edu/supremecourt/text/427/539 |
| *Richmond Newspapers v. Virginia* (1980), 448 U.S. 555 | https://www.law.cornell.edu/supremecourt/text/448/555 |
| *Skilling v. United States* (2010), 561 U.S. 358 | https://www.law.cornell.edu/supremecourt/text/561/358 |

### Chain 5: Voting / Civil Rights

| Case / Law | Link |
| --- | --- |
| *Williams v. Wallace* (1965), 335 F. Supp. 100 — District Court, not SCOTUS | CourtListener search: 335 F. Supp. 100 — label it as district court |
| Voting Rights Act (1965) | https://www.govinfo.gov/app/details/COMPS-350 |
| *Shelby County v. Holder* (2013), 570 U.S. 529 | https://www.law.cornell.edu/supremecourt/text/570/529 |

### Chain 6: Other

| Case | Link |
| --- | --- |
| *Brandenburg v. Ohio* (1969), 395 U.S. 444 | https://www.law.cornell.edu/supremecourt/text/395/444 |
| *Barker v. Wingo* (1972), 407 U.S. 514 | https://www.law.cornell.edu/supremecourt/text/407/514 |
| *Daubert v. Merrell Dow* (1993), 509 U.S. 579 | https://www.law.cornell.edu/supremecourt/text/509/579 |
| *United States v. Calley* (1973) — **missing, add for Week 16** | CourtListener / military court-martial record — label: "No SCOTUS opinion, court-martial" |

---

## Comparative / international — no U.S. case, use official foreign / UN sources

These weeks currently have zero source links. Add:

- **Week 13 — Iranian Family Law / *A Separation***
    - Constitution of Iran — official English translation via Iran / UN sources, plus ICTJ country page. Label: "No single U.S.-style code link — use scholarly translation + ICTJ."
    - ICTJ: https://www.ictj.org/what-transitional-justice

- **Week 14 — Rabbinical Courts / *Gett***
    - Israel — Rabbinical Courts Jurisdiction Law, 1953 — via Israel Ministry of Justice / Knesset English site. Label: "Hebrew primary, English translation secondary."

- **Week 15 — India / *Court* — Sedition**
    - Constitution of India — official: https://www.constitutionofindia.net / India Code: https://www.indiacode.nic.in
    - Indian Penal Code §124A (sedition, now under challenge / repealed-replaced) — link to India Code, with a note: "Law changed after 2023 — check current Bharatiya Nyaya Sanhita."

- **Week 16 — Nuremberg**
    - Nuremberg Principles (1950) — UN: https://legal.un.org/ilc/texts/instruments/english/draft_articles/7_1_1950.pdf
    - Nuremberg Trial proceedings — Yale Avalon Project: https://avalon.law.yale.edu/subject_menus/imt.asp

- **Week 20 — Transitional Justice**
    - CONADEP / *Nunca Más* — Argentina: https://www.desaparecidos.org/arg/conadep/nuncamas/
    - South Africa TRC — https://www.justice.gov.za/trc/

---

## What could be changed in the files:

1. **Add `sources.md`** with the Laws table above + the full case table, so `cases.md` stays readable and `sources.md` is the link-check file.
2. **In `cases.md`, replace** every "CourtListener: search..." placeholder with a real Cornell link + a real CourtListener opinion link.
3. **Fix the 2 broken links we found:** *Betts* Oyez (generic landing page) and *Gideon* CourtListener (search-only).
4. **Label court level:** SCOTUS vs. 10th Cir. (*Moritz*), District Court (*Williams*), Court-Martial (*Calley*), Foreign (*Iran / Israel / India*). Right now the file implies they're all SCOTUS.
5. **Add a link-check date:** `Links checked Dec 21, 2026` at the top of `sources.md`, same as `streaming.md` already does.
