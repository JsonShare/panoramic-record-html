# Smart Panoramic Medical Record · panoramic-record-html

Turn case materials into a **single-file, dependency-free HTML medical record page** — open it by double-clicking, print it, or archive it.

A portable Skill (SKILL.md layout) that works with Claude Code / Claude Desktop, WorkBuddy, and any agent that understands the `SKILL.md` convention.

`MIT` · `Python 3.9+ (stdlib only)` · `single HTML` · `light/dark` · `responsive`

Landing page: [jsonshare.github.io/panoramic-record-html](https://jsonshare.github.io/panoramic-record-html/)

## Screenshots

![Patient header](docs/screenshots/01-hero.png)

![Lesion map and risk cards](docs/screenshots/02-lesion-cards.png)

![Timeline](docs/screenshots/03-timeline.png)

![Trend charts](docs/screenshots/04-trend.png)

![Dark theme](docs/screenshots/05-trend-dark.png)

![Mobile](docs/screenshots/06-mobile.png)

## What it produces

| View | Contents |
|---|---|
| Overview | Patient header, status tags, diagnosis & staging, lesion map with labelled pins, three risk cards, metric cards, narrative read, medications |
| Timeline | Reverse-chronological events, type filters (care / imaging / labs / medication / pathology), linked documents |
| Trends | One chart per metric, reference range as a pale green band, out-of-range points coloured, CSV export |

## Install

| Environment | Where to put it |
|---|---|
| Claude Code / Claude Desktop (Skills) | `~/.claude/skills/panoramic-record-html/` |
| WorkBuddy and similar agents | the agent's skills directory, e.g. `…/skills/panoramic-record-html/` |
| Other SKILL.md agents | any skills directory, with `SKILL.md` at the folder root |

Python 3.9+ is required for the helper scripts only; the page itself needs no runtime.

## Use

Give the agent case materials (discharge summary, admission notes, lab results, imaging or pathology reports, medication list) and ask for a single HTML record page.

```bash
# organ anchors (31 organs, male & female coordinates)
python3 scripts/place_pins.py --list

# place pins and label bubbles
python3 scripts/place_pins.py --file record.html --sex female \
  --pin stomach:"Gastric antrum adenocarcinoma" --pin liver:"Liver metastasis<br>42×31 mm"

# validate before delivery
python3 scripts/check_output.py record.html

# self-test
python3 tests/make_case.py && python3 tests/run_mutants.py
```

## How it works

1. Build a fact table first (patient, diagnosis, metrics with units/ranges/sources, events, documents, medications). Missing values stay "to confirm".
2. Replace template slots described in `references/content-map.md`, keeping classes, ids and `data-*` attributes.
3. Place pins via the organ anchor library; run `check_output.py` for structural, typographic and anti-demo checks.
4. Deliver one self-contained HTML file.

## Design constraints

- 13–20px type scale, two corner radii (12 / 6), no gradients, shadows or decorative animation.
- Light and dark themes share one token set; storage key `panoramic-record-theme`.
- Lesion names are labelled on the image (pale card, orange border); nothing is printed below the figure.

## Repository layout

```
panoramic-record-html/
├── SKILL.md                 # workflow, slot rules, failure modes
├── README.md  README.en.md  CHANGELOG.md  LICENSE
├── docs/                    # GitHub Pages site root
│   ├── index.html           # landing page
│   ├── panoramic-record-template.html   # full demo preview (template copy)
│   └── screenshots/
├── assets/                  # template + organ-anchors.json
├── references/              # content-map, design-system, checklist
├── scripts/                 # place_pins.py, check_output.py
├── evals/evals.json
└── tests/                   # make_case.py, run_mutants.py
```

## Validation

`check_output.py` checks structure ids, external dependencies, font-size bounds, gradient/shadow/animation fingerprints, demo leftovers, timeline and tab counts, chart series, metric colouring, ordering, empty sections, pin coordinates against anchors, label bounds, and that no text sits below the lesion figure.

`run_mutants.py` injects 30 single-defect cases; currently **30/30** are caught. Clinical correctness is not machine-checked.

## Sample data

Every patient, hospital, metric and document in the template is **fictional** (Demo Patient A / Demo Hospital). Replace with de-identified data before real use.

## License

MIT — see [LICENSE](LICENSE).

---

中文说明：[README.md](README.md)