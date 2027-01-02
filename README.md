# MTB Annual Maintenance Cost Calculator

**Post Millennium Renaissance — Interactive Tool**
[postmillenniumrenaissance.com](https://postmillenniumrenaissance.com)

An interactive, single-file calculator that helps mountain bikers estimate their annual maintenance spend. Adjust cost dials for every major service category, set your own replacement intervals, and use the Ride Worksheet to get ballpark suggestions based on how you actually ride.

Live: [postmillennium-mtb.github.io/maintenance-mtb](https://postmillennium-mtb.github.io/maintenance-mtb/)

---

## What it does

- **Cost dials** for every major service category — suspension, drivetrain, consumables, and ancillary
- **Clickable interval badges** on chain, cassette, chainring and pivot bearings to cycle between 12 / 24 / 36 month replacement schedules (the chain also offers 4 and 6 months)
- **Service schedule switch** — budget fork, shock and dropper service **Once a year** (default) or **By ride hours**, with a **Shop / Me, kits only** price switch and a **50 h / 100 h** basic-service interval (details below)
- **Saved estimate and undo** — the estimate is there on the next visit, and Reset, Apply to dials and the price switch can be undone (details below)
- **Annualized math** — every line item is converted to a per-year cost regardless of its service interval, so the grand total is always apples-to-apples
- **Semicircle gauge** showing Budget / Typical / Premium zones at a glance, with a tick and dollar value at each zone edge ($1,280 and $2,050, derived from `ZONES`, `GMIN` and `GMAX`), with the yearly and monthly totals inside the dial
- **"Where it goes" breakdown bar** showing the proportion of spend across four categories
- **5-year outlook** — projected spend per year as **Cash timing** or **Annualized** stacked bars, or as a replacement **Calendar** showing which part is bought in which year, with a 0–7% inflation dropdown (details below)
- **Ride your season** — a week-by-week view of one season: spend climbing, parts wearing out and suspension service clocks (details below)
- **Ride Worksheet** — a collapsible section with its own **Reset worksheet to defaults** button (it leaves the cost dials alone), where you enter your riding volume (XC rides/week, miles/ride, enduro rides, and bike park days, which can be 0) and the tool suggests how many tires, brake pad sets, rotors, chains per year, and sealant refills you're likely to burn through per year
- **Apply to dials** button — pushes all five worksheet suggestions into the dials: tire / pad / rotor quantities, the sealant dial (refills × $25), and the chain interval (chains/yr snapped to 4 / 6 / 12 / 24 / 36 months). Each value is clamped to its dial's range (max 16 tires, 20 pad sets, 4 rotors, $200 of sealant), and the worksheet and season panel say when a suggestion does not fit and what that leaves out
- **Compact / regular view** — a link next to "Collapse all panels" switches density. Compact (default on screens up to 640px wide) trims padding, makes the chips 32px and the sliders 28px tall, and puts the chips on the label line when they fit; regular (default on larger screens) keeps the roomier 40px+ touch targets. The choice is saved only when you tap the link; otherwise it follows the screen width. Printing is unaffected
- **Sticky total** — once the dial scrolls out of view, a slim bar at the top shows the yearly and monthly totals, the zone name and a miniature of the breakdown bar, so you can see what a slider changes. Hidden on the printout
- **Collapsible panels** — tap a panel heading (Where it goes, 5-year outlook, Ride your season, Suspension & Pivots, Drivetrain, Ongoing Consumables, Ancillary) to collapse it; a collapsed panel still shows its yearly total. "Collapse all panels" / "Expand all panels" sits under the dial for quick navigation on a phone. Panels start open on every visit, except Ride your season on screens up to 640px wide; printing always shows everything
- **Share and print icons** — Lucide paper-plane (share) and printer icon buttons sit under the PMR badge at the top, 36px with a 42px tap area, named by `aria-label` and hidden on the printout
- **Share sheet** — the **Show my ride tab** button under the dial, or the paper-plane button, opens a per-ride receipt with **Copy link** and **Share image** (**Save image** where the browser cannot share files). See *Per-ride receipt* below
- **Share link** — **Copy link** copies postmillenniumrenaissance.com/maintenance/ with your settings in the URL hash (`#s=…`), including the 5-year outlook view and riding speed. Links in the old `?s=` format still load. Malformed values fall back to defaults and out-of-range values are clamped
- **E-bike battery toggle** — adds a $25/yr reserve for eventual battery replacement; off by default for analog bikes
- **Reset to defaults** button

---

## Service categories

| Category | Line items |
|---|---|
| Suspension & Pivots | Front suspension service, rear suspension service, dropper service, pivot bearings |
| Drivetrain | Chain, cassette, chainring (all with adjustable intervals), e-bike battery reserve |
| Ongoing Consumables | Chain lube/wax, tubeless sealant, tires, brake pads, brake rotors, brake bleed |
| Ancillary | Tire plugs, quick links, UDH hangers, misc. |

---

## Cost ranges and defaults

All costs are in USD. Ranges reflect the realistic spread across budget and premium parts/labor.

| Item | Range | Default | Interval |
|---|---|---|---|
| Front suspension service | $110–$165 | $135 | Annual* |
| Rear suspension service | $130–$200 | $150 | Annual* |
| Dropper service | $50–$100 | $75 | Annual* |
| Pivot bearings | $50–$260 | $150 | 24 months (adjustable) |
| Chain | $50–$100 | $75 | 12 months |
| Cassette | $75–$500 | $175 | 24 months |
| Chainring | $20–$100 | $45 | 36 months |
| Battery wear & tear | $25/yr | off | Annual (toggle) |
| Chain lube or wax | $30–$100 | $50 | Annual |
| Tubeless sealant | $25–$200 | $50 | Annual* |
| Tire (each) | $50–$110 | $75 | Per unit, 3 a year |
| Brake pads (per set) | $15–$50 | $25 | Per unit, 4 sets a year |
| Brake rotor (each) | $20–$100 | $50 | Per unit, 1 a year |
| Ancillary | $10–$500 | $50 | Annual* |
| Brake bleed (both brakes) | $10–$120 | $60 | 24 months (or 12) |

*Interval assumed. See note in the tool footer.

**Default grand total at baseline settings: $1,168/yr (~$97/mo)**

The brake bleed is [Wheat Ridge Cyclery's posted rate](https://www.wheatridgecyclery.com/articles/bike-maintenance-services-pg146.htm) for both brakes, checked January 2027. SRAM's interval chart gives DOT fluid a year and mineral oil two; tap the badge to switch. The slider range is ours.

The default dials match the default rider in the Ride Worksheet below (chain interval, tires, pad sets, rotors, sealant). If you change a worksheet default or a wear constant, re-match them in `ITEMS`.

---

## Service by ride hours

The switch in Suspension & Pivots replaces the three yearly dials (fork, shock, dropper) with a price per visit. Ride hours are the worksheet's equivalent trail miles ÷ average speed (default 8 mph, our assumption): about 215 hours at the defaults.

| Part | Regular service | Full service |
|---|---|---|
| Fork | $130 every 50 h | $260 every 200 h |
| Rear shock | $95 every 50 h | $200 every 200 h |
| Dropper | $85 every 50 h | $205 complete rebuild every 600 h |

A full service takes the place of the regular one due at the same time, there is at least one visit a year, and a full service is never priced below a regular one (all three are our assumptions). RockShox kit names also carry time limits (1 year for fork and shock; 1 to 3 years for dropper kits, by model); the tool counts hours only.

At the default riding this is **$1,625 a year against $360 once a year**, which moves the total from $1,168 to $2,432.

**Who does the work.** **Shop** and **Me, kits only** set all six per-visit prices at once. Kits only is about $474 a year (total $1,281) and counts no tools, oil or time. Neither button lights once you move a slider to your own price.

**Basic service every 50 h or 100 h.** 50 h is the maker's maximum and the default. 100 h is there because many riders stretch it: at default riding it gives $960 with shop service, $281 with kits only. It is past RockShox's limit for fork lowers and for most air cans and Reverb droppers (newer Vivid and Super Deluxe air cans and the AXS B1 post allow it), and the tool says so on screen. Full services do not move. The service clocks follow the choice.

**Price sources**, checked January 2027. Labor is the posted list rate, parts not included:

| Labor | [Golden Bike Shop](https://www.goldenbikeshop.com/articles/suspension-workshop-pg211.htm) | [Wheat Ridge Cyclery](https://www.wheatridgecyclery.com/articles/bike-maintenance-services-pg146.htm) |
|---|---|---|
| Fork 50 h / 200 h | $100 / $145 | $100 / $225 |
| Rear shock 50 h / 200 h | $55 / $135 | $75 / $175 (inline; piggyback $225) |
| Dropper regular / full | $55 / $110 | not listed |

Fork and shock use the average of the two shops; the dropper uses Golden (which quotes its full dropper service at 200 h; the 600 h rebuild interval is the Reverb figure). Wheat Ridge was advertising 20% off suspension service; list prices are used. RockShox kits at online retail (Worldwide Cyclery, The Lost Co): fork ~$30 / ~$75, shock ~$30 / ~$45, dropper ~$30 / ~$95. Kits vary widely by model.

To change the defaults: the `byHours` prices on the three `ITEMS` entries, `DROPPER_REBUILD_H`, or `DEFAULT_SUSP_HOURS` to open on ride hours.

---

## Saved estimate and undo

The estimate is saved in the browser (`localStorage`) as only what differs from the defaults, so a later price update still reaches everything the visitor never touched. It stays on their device.

- On the next visit a bar at the bottom says the estimate was restored, with **Start fresh**.
- A share link wins over the saved estimate on screen and does not replace it until something is changed. **Show mine** goes back. A link with no readable settings is ignored.
- **Reset to defaults**, **Reset worksheet**, **Apply to dials** and a price switch that overwrote your own prices each offer **Undo**.
- If the browser blocks storage (some private modes and embedded frames), nothing is remembered and everything else works.

---

## Ride Worksheet — wear model

The worksheet converts riding volume into suggested replacement quantities using a simple mileage-based wear model.

**Inputs**
- XC/trail: rides per week (1–7), miles per ride (1–50)
- Enduro/aggressive: rides per week (0–7), miles per ride (1–50)
- Bike park days this season (0–50)

**Assumptions** (all are named constants at the top of the wear model in `index.html`; change both together)

| Constant | Value | Meaning |
|---|---|---|
| `WEEKS_PER_SEASON` | 30 | Weeks ridden per year; turns rides/week into yearly trail miles |
| `PARK_DAY_TRAIL_RIDES` | 3 | A bike park day counts as this many average trail rides of mileage |
| `PARK_TIRE_SEVERITY` | 1.6× | Park miles wear tires faster than trail miles (cornering load) |
| `PARK_PAD_SEVERITY` | 2× | ...brake pads (sustained braking) |
| `PARK_ROTOR_SEVERITY` | 1.5× | ...rotors (heat) |
| `REAR_TIRE_LIFE_MI` / `FRONT_TIRE_LIFE_MI` | 800 / 1,600 mi | Front lasts ~2× the rear; tires/yr is the sum of both |
| `PAD_LIFE_MI` × `BRAKE_COUNT` | 1,000 mi × 2 | Miles per pad set on one brake; the bike has a front and a rear |
| `ROTOR_LIFE_MI` × `ROTOR_COUNT` | 4,000 mi × 2 | Miles per rotor; front and rear wear in parallel |
| `CHAIN_LIFE_MI` | 2,000 mi | Miles per chain; gives chains/yr (shown to one decimal) and the interval Apply sets |
| `SEALANT_LIFE_MI` / `MIN_SEALANT_REFILLS` | 1,200 mi / 2 per yr | Mileage-based refills, with a floor because sealant also dries out with time |
| `SEALANT_REFILL_COST` | $25 | Converts refills into the sealant dial ($50 default = 2 × $25) |

Chains and sealant use the same tire-severity miles (park miles × 1.6).

These are ballpark figures, not measured data. They're calibrated to feel reasonable across casual, typical, and heavy/park-rat rider profiles. The tool is transparent about this — the note at the bottom of the worksheet results says to tune the dials yourself after applying suggestions.

**Suggested replacements at default worksheet settings (3 XC rides/wk × 12 mi, 2 enduro/wk × 8 mi, 5 park days):**

| Item | Suggested/yr |
|---|---|
| Tires | 3 |
| Brake pad sets | 4 |
| Rotors | 1 |
| Chains | 0.9 |
| Sealant refills | 2 |

---

## Color schemes

The swatch-book icon button (top right, in the row of three small icon buttons under the PMR badge: color scheme, share, print) cycles through four color schemes. The choice is saved in the browser (`localStorage`, preference only; the tool works without it).

| # | Id | Look |
|---|---|---|
| 1 (default) | `day` | Day paper (`#ECEAE4`) with the PMR *day-1927-74141* texture (two layers, teal ink) |
| 2 | `classic` | The original look: neutral `#FAFAFA` page, no texture |
| 3 | `fisher` | Spring paper (`#E6EBE4`) with the *fisher-1882-13110* and *fisher-1882-13109* textures |
| 4 | `crowe` | Mid slate-grey paper (`#7B7D84`, estimated from a Studio screenshot; set the exact hex in `--page-bg` and `THEMES`) with the *crowe-1884-14685* texture: one layer, orange ink (`#d58400`) at 0.335, no fade. Page-level text is near-black here |

Only page chrome changes. Cards, controls and every chart / gauge color are the same in all three, because those colors carry meaning and were contrast-checked on white. The texture masks load from `postmillenniumrenaissance.com/textures/masks/`, so they appear only when the page is served from the web (not opened as a local file), and they are hidden when printing.

**Credits** (shown in the footer while the matching scheme is active): the patterns are adapted from US Design Patents No. 74,141 (Harry S. Day, 1927), No. 13,110 (John Fisher, 1882) and No. 13,109 (Edwin Fisher, 1882), and taken from No. 14,685 (Eugene A. Crowe, 1884); the patents have long expired.

**Adding a scheme:** one entry in the `THEMES` registry plus one `[data-theme]` block under *COLOR SCHEMES* in the CSS. The default scheme's block must stay first (it carries the bare `:root`).

---

## 5-year outlook

The headline number is **annualized**: a $175 cassette on a 24-month interval counts as $87.50 a year. Real cash is lumpier, so the chart shows both views of the next five years:

- **Calendar**: the cash-timing view as a table, one row per part bought outright (a boxed figure is a purchase) plus the costs spread through the year (underlined). Tap a year to see what comes due. It reads the same `projection()` as the bars, so the year totals always match. Screen only: paper prints the bar chart
- **Cash timing** (default): a part is bought when its interval ends (services budgeted by ride hours are spread evenly instead). With every part new today, a 24-month cassette lands in years 2 and 4, a 36-month chainring in year 3, and annual items (services, the chain) every year. Consumables, tires/pads/rotors and the battery reserve are spread evenly. The callout names the peak year and the monthly set-aside: the smallest level amount that is never behind at any year-end, rounded up (the maximum over years *n* of cumulative spend ÷ 12*n*). Anything already overdue is listed separately as "Overdue now" and left out of the monthly figure.
- **Annualized**: every year carries each part's yearly share (a flat run-rate).
- **Inflation**: 0–7% per year (default 3%). Year 1 is at today's prices; year *n* is multiplied by (1 + rate)^(n−1).
- **Advanced: months since last replaced** (inside the card): per-part ages from 0–36 months. The first purchase is then due at *interval − age* months; a part already past its interval is replaced now (counted once, in year 1). Default is 0 (new today).
- The chart is drawn at the width it is shown, so its labels stay 11px on a phone. On very narrow screens the bar totals shorten ($1.3K); the tooltip and table keep exact figures. Printing uses a fixed drawing width
- A **View as table** section lists every number (per category, total, cumulative), and hovering, tapping or keyboard-focusing a year shows a tooltip.

The 5-year totals differ between the two views because a cycle that has not finished (say, half of a 36-month chainring) is real run-rate but not yet cash. Both totals are shown in the callout.

**Colors.** The four categories use blue / orange / green / violet, validated for colorblind separation (adjacent ΔE ≥ 9, normal-vision ≥ 22). The green is under 3:1 contrast on white, so the legend, a table view and (on paper) textures carry identity too. These are set once in the `SECTIONS` registry.

---

## Ride your season

One season is one year of the dials laid over `WEEKS_PER_SEASON` (30) weeks, so the week-30 total always equals the headline. Drag the chart or the week slider, or press **Play season**.

**How the money lands** (set per item with `season` in `ITEMS`):

- `start`: fork, shock and dropper service are paid before week 1 (by ride hours, each is paid as its interval comes due)
- `wear`: a part is bought each time it wears out, at the dial's quantity or interval (4 pad sets = one every 7.5 weeks; sealant is one refill per `SEALANT_REFILL_COST`)
- everything else, and anything replaced less than once a season, is set aside evenly

**Wear meters** follow the same dial quantities; the chain meter also starts from its age under *Advanced: months since last replaced*. If they differ from what the Ride Worksheet suggests, the panel says so and offers to set the dials (skipped items stay skipped).

**Service clocks** show hours to the next service; in ride-hours mode they restart at each one. Ride hours are the worksheet's equivalent trail miles ÷ average speed (`SPEED_INPUT`, default 8 mph, our assumption; adjustable under Suspension & Pivots and carried in the share link). At the defaults that is about 215 hours a season. The intervals in `SERVICE_CLOCKS` come from the [SRAM / RockShox service interval chart](https://www.sram.com/globalassets/document-hierarchy/service-manuals/sramrockshox-service-interval-counter-mat.pdf) (GEN.0000000005593 Rev H): 50 hours for fork lower legs and the rear air can (100 hours on newer Super Deluxe and Vivid air cans), 200 hours for damper and spring on current forks and Deluxe / Super Deluxe shocks, and 50 hours for the dropper (older Reverbs; AXS B1 goes 300 h). These are maker's maximums; Fox publishes a different schedule.

---

## Per-ride receipt

Yearly cost ÷ rides per year, line by line. Rides = (XC + enduro rides/week) × 30 + park days, from the Ride Worksheet (155 at the defaults, so $1,168 is $7.53 a ride). The cents are rounded so the lines add up to the per-ride total. The image is drawn in the browser on a canvas; nothing is uploaded.

---

## Printing and PDF export

The page has a dedicated print stylesheet (one `@media print` block at the end of the `<style>` section, with a header comment explaining each group). Use the **Print / save as PDF** button, or Ctrl/Cmd+P, then choose "Save as PDF".

What it does:

- By ride hours, the price sliders print as a small table
- The Ride Worksheet prints its values without slider tracks, which keeps the document to two pages
- When riding goes beyond the dial limits, the warning prints with each shortfall, in small type
- Two pages, Letter or A4 (the 5-year chart prints on page 1; Ancillary tucks under Suspension to make room; the chart's controls, advanced inputs and table are screen-only, as are Ride your season, the calendar and the share sheet) (no fixed paper size is forced; margins only)
- Prints correctly whether or not "Background graphics" is ticked (`print-color-adjust: exact`)
- Print-only colors (`--p-*` tokens): all text at 4.8:1 or better against white, hairlines darkened so they survive a laser printer
- Grayscale-safe: breakdown bar and chart segments use solid / hatch / dot / plain textures, skipped items use strike-through plus a "SKIPPED" tag, the e-bike switch prints as ON / OFF
- Ride Worksheet is opened for the print job and restored afterward
- Cards and slider rows never split across a page break
- Footer with a QR code to postmillenniumrenaissance.com, the URL as text, and the print date

**The QR code is static.** It is an inline SVG (error-correction level Q, 4-module quiet zone) generated once, so the tool stays zero-dependency. Changing the destination URL means regenerating it; it is not computed at runtime.

**Inside an iframe:** Ctrl+P on a parent page prints the wrapper, not the tool. The Print button calls `window.print()` from inside the frame, which prints the tool alone.

**Print QA checklist (run on every change to layout or colors):** print to PDF on Letter and A4; look at it in grayscale; confirm 2 pages with nothing split mid-card; scan the QR from the PDF; test a state with skipped items and the battery switch on.

---

## Accessibility

- Touch targets: skip chips, interval badges and slider hit areas are 40px+ tall in the regular view; buttons are 44px (the three icon buttons are 36px with a 42px tap area); the e-bike switch has a 44×44 hit area.
- Text contrast on screen is 4.5:1 or better (secondary text is `#71717A`).
- Every control has its own spoken name ("skip it: Chain", "Rides per week, Enduro / aggressive"), and dollar sliders announce dollars.
- `prefers-reduced-motion` turns off every transition and animation, including the Game Over drop-in and the smooth scroll after Apply.
- The share sheet is a modal `<dialog>`: **Copy link** takes focus, Escape or a tap outside closes it, and focus returns to the share button. The season chart has a week slider for keyboard and screen-reader users, and the calendar is a real table.
- The Game Over overlay takes focus, closes on Escape / Enter / Space or a click, and returns focus to the button that opened it.

---

## Technical notes

**Zero dependencies.** The tool is a single `index.html` file with no frameworks, no build step, and no CDN requests (Google Fonts is the only external link, and it degrades gracefully to system fonts if unavailable). Vanilla HTML, CSS, and JavaScript only.

**Deployment.** Drop `index.html` into any web host or GitHub Pages repository. No configuration required.

**How the annualized math works.** Each line item stores a raw cost and a service interval in months. The annualized cost is `cost / (interval_months / 12)`. For example, a $175 cassette on a 24-month interval costs $87.50/yr. All section totals and the grand total sum annualized values only, so the number always represents a true yearly spend estimate regardless of how frequently each item recurs.

**Interval cycling.** Interval badges are interactive buttons. Clicking cycles through 12 → 24 → 36 → 12 months and immediately recalculates. An `ITEMS` entry can set its own `intervals` list; the chain uses 4 → 6 → 12 → 24 → 36.

---

## Editing the tool (registries)

All content lives in one contiguous data block at the top of the script, ending at the `END OF DATA` marker. The file-map comment at the top of `index.html` lists every section.

| To add… | Do this |
|---|---|
| A line item | One entry in `ITEMS` (put it at the **end** of the array). The slider, skip chip, interval badge, totals, chart, calendar, season, receipt, "months since replaced" input and share link all derive from it. Optional: `short` (name in the calendar and receipt), `season`, `meter`, `byHours` (per-visit prices for the ride-hours schedule). |
| A service clock | One entry in `SERVICE_CLOCKS`. |
| A cost category | One entry in `SECTIONS` (name, color, print texture), then point `ITEMS` entries at it with `sec`. |
| A worksheet input / result | One entry in `WS_INPUTS` / `WS_RESULTS` (and use it in `suggestions()`). |
| A wear assumption change | Edit the named constant at the top of the data block, and the README table above. |

**Share links:** `LEGACY_STATE_KEYS` is frozen (it is the positional order every link already shared depends on). Inflation, the chart view, months-since-replaced and anything new travel in an optional named `key:value` part, so adding items never breaks old links.

---

## Repository structure

```
maintenance-mtb/
└── index.html      # The entire tool — one file
└── README.md       # This file
```

---

## Part of the Post Millennium Renaissance tool suite

This calculator is one of a growing set of interactive MTB tools built for riders, advocates, and municipal stakeholders:

- **MTB Patent Atlas** — 200+ patents, color themes, Colorado innovation panel
- **Wheel Strength Lab** — spoke tension physics, hub database, failure mode classifier
- **Singletrack Density Dashboard** — 26 North American destinations benchmarked
- **Trail Investment ROI Calculator** — economic impact framing for council audiences
- **Sports Popularity Over Time** — animated 17-sport visualization
- **MTB Inflation Dashboard** — FRED/BLS data, affordability framing

[postmillenniumrenaissance.com](https://postmillenniumrenaissance.com)

---

*Built by Jon @ Post Millennium Renaissance MTB — Castle Rock, Colorado*
*Writing at [Pinkbike](https://www.pinkbike.com) · Advocacy for Philip S. Miller Park & Ridgeline Open Space*

## License

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Code, data, studies and images by others stay with their owners, under their own licenses. See [LICENSE](LICENSE).
