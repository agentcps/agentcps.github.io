# AgentCPS 2027

**AgentCPS: Collaborative, Adaptive, and Safe Agents for Cyber-Physical Systems**
Inaugural Workshop, co-located with CPS-IoT Week 2027

---

## Repository Structure

```
agentcps.github.io/
├── index.html          Homepage
├── cfp.html            Call for Papers
├── program.html        Workshop Program
├── committee.html      Organizing Committee
├── assets/
│   ├── css/
│   │   └── style.css   Complete design system (CSS custom properties + all styles)
│   ├── js/
│   │   └── main.js     Mobile nav toggle, active page highlighting
│   └── images/
│       ├── agentcps-hero.svg   Hero diagram (agentic CPS system illustration)
│       ├── favicon.svg         Browser tab icon
│       ├── organizers/         Headshot images for co-chairs (add manually — see below)
│       ├── speakers/           Headshot images for invited speakers
│       └── sponsors/           Sponsor logos
├── .nojekyll           Prevents GitHub Pages from running Jekyll
├── .gitignore
└── README.md
```

---

## Local Preview

```bash
cd agentcps.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser. Test all four pages: `/`, `/cfp.html`, `/program.html`, `/committee.html`.

---

## How to Update Content

### Deadlines

Open `index.html` and find the `<section id="important-dates">` block. Update the three `.date` elements. Apply the same change in `cfp.html` under the **Important Dates** `<ul>`. Remove or update the tentative note once dates are confirmed.

### Call for Papers

Edit the prose and topic list in `cfp.html`. When the submission portal is confirmed, replace the `.submission-notice` block in `cfp.html` with a direct link or button.

### Committee

Open `committee.html`.

- **Co-Chairs:** Edit the two `.co-chair-card` blocks.
- **Steering Committee:** Add or remove `<li>` rows in the `.steering-list`.
- **TPC:** Add or remove `.tpc-member` blocks in the `.tpc-grid`. The grid is two-column; pairs are added left-to-right. Keep members in alphabetical order by surname. **Do not add Yuan Tian or any other member until confirmed.**

### Invited Speakers

Replace the placeholder `<p>` in the **Invited Speakers** section of `index.html` with speaker cards when speakers are confirmed. Use a text-only layout (name, affiliation, talk title) until verified headshots are available.

### Program

Open `program.html` and replace each `.program-placeholder` paragraph with actual session content. Add a chronological schedule table when the format and timing are confirmed.

---

## Adding Headshots

1. Place verified image files (JPEG or PNG, square crop, minimum 400×400 px) in `assets/images/organizers/` or `assets/images/speakers/`.
2. Use a descriptive filename, e.g., `pragya-sharma.jpg`.
3. In the relevant HTML section, replace the text-only layout with:

```html
<img src="assets/images/organizers/pragya-sharma.jpg"
     alt="Photo of Pragya Sharma"
     width="80" height="80"
     style="border-radius: 50%; margin-bottom: 12px;">
```

Only add headshots for individuals whose images you have verified and have permission to use.

---

## GitHub Pages Deployment

> **Not yet executed.** Complete the following steps only after organizers have reviewed and approved the local version.

1. Push all changes to the `main` branch of `agentcps/agentcps.github.io`.
2. In the repository settings on GitHub, navigate to **Pages**.
3. Set **Source** to `Deploy from a branch`, select `main`, and set the folder to `/ (root)`.
4. Save. GitHub will build and publish the site at `https://agentcps.github.io/`.
5. The `.nojekyll` file is already in place to skip Jekyll processing.
6. Verify all pages load correctly at the live URL before announcing the site.

---

## Outstanding Information — Organizer Checklist

- [ ] Confirm paper submission deadline (currently February 19, 2027)
- [ ] Confirm author notification date (currently March 12, 2027)
- [ ] Confirm camera-ready deadline (currently March 30, 2027)
- [ ] Confirm submission system / portal URL
- [ ] Confirm ACM two-column format and single-blind review (or update if changed)
- [ ] Confirm archival publication and proceedings arrangement with CPS-IoT Week 2027 chairs
- [ ] Confirm exact workshop date and location within CPS-IoT Week 2027
- [ ] Confirm and announce invited speakers (names, affiliations, talk titles, bios)
- [ ] Confirm Yuan Tian's TPC participation before adding to `committee.html`
- [ ] Confirm any additional TPC members
- [ ] Collect verified headshots for co-chairs and speakers
- [ ] Confirm any sponsors and add logos to `assets/images/sponsors/`
- [ ] Confirm final workshop format (half-day / full-day) and update `program.html`
- [ ] Approve site for GitHub Pages deployment

---

## Design System

All visual tokens are defined as CSS custom properties in `assets/css/style.css` under `:root`.

| Variable               | Value     | Usage                                      |
|------------------------|-----------|--------------------------------------------|
| `--color-hero-bg`      | `#38262E` | Hero and footer background                 |
| `--color-primary`      | `#853C49` | Burgundy accent (links, active states)     |
| `--color-champagne`    | `#DEC0AF` | Hero CPS text, footer accents              |
| `--color-hero-heading` | `#FAF7F4` | Hero and footer primary text               |
| `--color-hero-subtitle`| `#F5EFEB` | Hero and footer secondary text             |
| `--color-heading`      | `#3C343A` | Page section headings                      |
| `--color-body`         | `#55565C` | Body copy                                  |
| `--color-bg`           | `#FFFFFF` | Primary page background                    |
| `--color-bg-alt`       | `#F8F6F3` | Alternate section background               |
| `--color-bg-dates`     | `#F3EFEA` | Important dates strip background           |
| `--color-border`       | `#E3DCD8` | Borders, dividers                          |
| `--container`          | `1120px`  | Maximum content width                      |

Typography uses Inter (loaded from Google Fonts) with system-ui fallbacks. Font weights used: 400 (body), 500 (navigation, metadata), 600 (headings, wordmark). No weight 700 or above.
