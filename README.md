# Cellular Respiration: Step by Step

An interactive, animated review of cellular respiration for high school biology (Honors Biology, Unit 3). It's built to run on school iPads and to be posted as a link in an LMS like Schoology.

The whole tool is one self-contained file, `index.html`. It needs nothing installed and has no accounts or logins.

## What's in it

| Tab | What students do |
|---|---|
| **1 Substrate-level phosphorylation** | Step through glycolysis (G1 Preparation, G2 Cleavage, G3 Payoff), pyruvate oxidation and two turns of the Krebs cycle. Carbons are drawn as beads, and a live checklist tallies CO₂, ATP, NADH and FADH₂. |
| **2 Oxidative phosphorylation** | Follow one electron from NADH through Complexes I–IV to O₂, with a live energy graph, the H⁺ pumped at each complex, FADH₂ entering at Complex II, and ATP synthase. |
| **3 Anaerobic (fermentation)** | Compare O₂ available vs. not. A close-up shows electrons jamming in the chain and NADH unable to unload, then the NAD⁺ supply running out, lactic acid vs. alcoholic fermentation, and the NAD⁺ loop. It ends on a recap card laid out like the class graphic organizer. |
| **4 Review** | 19 multiple-choice questions plus a carbon-tracking ordering question. Each answer is explained, with a "See it in the model" link. |
| **5 Extension** | Case studies: cyanide, two flasks of yeast, comparing to photosynthesis, and a what-if lab (switches for O₂, cyanide, oligomycin, muscle vs. yeast). |

**Other features:**
- **Results card:** students type their initials (not full names) and period, then screenshot it. It shows their overall score and rates each topic Strength / Developing / Review this.
- **Thinking-level bar:** the results card also shows a 4-step progression based on SOLO taxonomy, with student-friendly names: Know the parts → Connect the parts → Explain the system → Apply to new cases. Every question is tagged with a level (`RV_SOLO` and `EXT_SOLO` in the file). A student reaches a level with 70%+ on it and every level below. The card names the next level, says what that thinking sounds like, and links to the questions they missed at that level.
- **Predict first:** optional, turned on in ⚙ settings. It asks a one-question prediction before key steps, which isn't scored.
- **Read aloud:** each step can be read aloud.
- **Direct links:** `#slp`, `#oxphos`, `#fermentation`, `#review`, `#extension`.
- **Saved progress:** each student's progress saves in their own browser.

## Posting it for students

1. In this repo, go to **Settings → Pages**.
2. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
3. After a minute, the page is live at `https://<your-username>.github.io/<repo-name>/`.
4. In Schoology, use **Add Materials → Add File/Link → Link**, paste the address, and set it to open in a new window.

Please use the GitHub Pages link with students, not a claude.ai link, since many students are under 18.

## Adapting it to your own course

Fork this repo (top right), or download `index.html`. Then upload `index.html` into a Claude chat with a request like:

> This is an interactive cellular respiration animation. Adjust the step captions, review questions, extension cases and results-card topics to match these learning targets and standards: **[paste yours]**. Keep the layout, animations, iPad formatting and results card. Give me the updated index.html.

**Where the content lives in `index.html`,** if you'd like to edit by hand:

| What | Look for |
|---|---|
| Step titles and captions, tab 1 | `const SCL=[` |
| Step titles and captions, tab 2 | `const OCL=[` |
| Step titles and captions, tab 3 | `const FCL=[` |
| Review questions | `const RQ=[` (`a:` is the index of the correct choice, starting at 0) |
| Extension cases | `const EXT=[` |
| Results-card topics | `const TOPICS=[`, plus `RV_TOPIC` and `EXT_TOPIC`, which tag each question to a topic |
| Thinking levels (SOLO) | `const SOLO=[` for the level names, and `RV_SOLO` / `EXT_SOLO` for each question's level (1–4) |
| Predict-first questions | `const PR=` |

**One thing to watch:** if you host two versions under the *same* GitHub account, they'll share saved progress on a student's device. If that happens, rename the storage keys `respiration-v1`, `respiration-card` and `respiration-pred` in one copy.

## Scope notes (as built)

- **Totals:** about 32 ATP per glucose (4 from substrate-level phosphorylation + about 28 from oxidative phosphorylation), using about 2.5 ATP per NADH and about 1.5 per FADH₂.
- **H⁺ pumped per pair of electrons from NADH:** about 4 at Complex I, 4 at Complex III and 2 at Complex IV.
- **Not included:** uncoupling of oxidative phosphorylation.
- **"Anaerobic" here means fermentation** (lactic acid and alcoholic). Anaerobic respiration with other final electron acceptors is mentioned only in the Key & tips notes.
