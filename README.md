# TCR Process Travelers

Interactive, web-based process travelers for the UCSB ECE Teaching Cleanroom (TCR). Each traveler is a self-contained HTML file with step-by-step checklists, countdown timers, data entry fields, and safety callouts — no installation required.

Both travelers share a unified architecture: dark-themed cover with a dynamic 2-card grid (process flow list + key equipment), tab-bar navigation, collapsible step cards, native checkboxes, per-process session notes, and Supabase database sync.

| Traveler | Version |
|---|---|
| nMOS Fabrication — Spring 2026 | `1.2.0` |
| Mask Writing — DWL200 | `1.1.0` |

The version is stored as a `TRAVELER_VERSION` JS constant in each HTML file and displayed in the "Revision" field on the cover page. To bump: update the constant in the file and increment the table above.

**Progress is saved automatically** in your browser (localStorage). Sign in with your TCR credentials to also sync step completions and measurements to the lab database.

The Key Equipment list on the cover page is managed by lab staff via the TCR Staff Portal (Staff → Travelers → edit) and loaded dynamically from the database — no HTML editing required to update equipment.

---

## Travelers

<table>
<tr>
<td width="50%" valign="top">

### [nMOS Fabrication](https://prashantucsb.github.io/tcr-process-travelers/NMOS_Process_Traveler_Spring2026.html)

Full nMOS transistor process — from wafer prep to electrical characterization.

- **14 process modules** — Field oxide → Diffusion → Gate oxide → Metal
- Interactive checkboxes, timers, and metrology data fields
- Color-coded by process type (lithography, etch, furnace, metrology, …)
- HF and piranha safety callouts
- Per-process session notes textarea
- Printable lab record format
- **Database sync** — sign in with TCR credentials to save step completions and measurements to Supabase

**Substrate:** Si p-type ⟨100⟩ · **Mask aligner:** Karl Suss MJB3

</td>
<td width="50%" valign="top">

### [Mask Writing — DWL200](https://prashantucsb.github.io/tcr-process-travelers/MaskWriting_Process_Traveler.html)

Chrome-on-glass photomask fabrication using the Heidelberg DWL200 direct-write laser system at CNSI.

- **5 process modules** — Software prep → DWL200 write → Develop → Chrome etch → PR strip
- Focus/intensity log fields, etch timing, and inspection notes
- Laser safety and chrome etchant PPE callouts (🛑 danger boxes)
- Countdown timers for every timed step
- Per-process session notes textarea
- **Database sync** — same sign-in flow as nMOS; step completions sync to Supabase

**Substrate:** Nanofilm 3×3 in Sodalime Glass · **Tool:** Heidelberg DWL200 @ CNSI

</td>
</tr>
</table>

---

## Quick Access

| Traveler | Open | Source |
|---|---|---|
| nMOS Fabrication (Spring 2026) | [▶ Open](https://prashantucsb.github.io/tcr-process-travelers/NMOS_Process_Traveler_Spring2026.html) | [NMOS_Process_Traveler_Spring2026.html](NMOS_Process_Traveler_Spring2026.html) |
| Mask Writing — DWL200 | [▶ Open](https://prashantucsb.github.io/tcr-process-travelers/MaskWriting_Process_Traveler.html) | [MaskWriting_Process_Traveler.html](MaskWriting_Process_Traveler.html) |

---

## Features

- **Tab-bar navigation** — Overview cover + one tab per process; hides inactive sections to reduce scrolling
- **2-card cover grid** — dynamic process flow list (linked, color-coded by type) + key equipment card, generated from the PROCESSES data array
- **Collapsible step cards** — `details/summary` with a colored left bar showing process type; click to expand instructions
- **Checkboxes** — tap to mark steps complete; strikethrough and opacity track progress visually
- **Per-process progress bar** — mini progress bar in the process header updates as steps are checked
- **Timers** — start / pause / reset countdown for every timed process step
- **Data fields** — record measurements (sheet resistance, oxide thickness, etch times, …) inline
- **Session notes** — free-text textarea at the end of each process for observations and preliminary results
- **Safety callouts** — ⚠️ warn and 🛑 danger boxes for hazardous chemicals and critical steps
- **Persistence** — all checkboxes and data fields saved to localStorage automatically (`nmos-` / `mw-` prefixes)
- **Database sync** — sign in with TCR Reservation System credentials to sync progress and measurements to Supabase; staff view trends in the analytics dashboard
- **Print-ready** — optimized print stylesheet for use as a paper lab record

---

## Database Sync

Both travelers connect to the [TCR Reservation System](https://tcr-reservation.vercel.app) database. Sign in once to share your group's progress with the lab.

### Sign-in

1. Open the traveler — a sign-in prompt appears automatically.
2. Enter your `@ucsb.edu` email and TCR password.
3. Your lab group is detected from your active quarter enrollment (or today's reservation as fallback).
4. Click **Skip — use offline only** to dismiss and work locally.

### Auto-sync behavior

- Step completions sync **every 3 minutes** and when you close or navigate away from the tab.
- The sync badge in the tab bar shows live status: amber pulse = syncing, green = saved, red = error (data still saved locally), grey = offline.

### Metrics synced (nMOS)

| Field label | Metric tag |
|---|---|
| Oxide thickness readings | `oxide_thickness_nm` |
| Sheet resistance Rs | `rs_ohm_sq` |
| BHF etch rate | `etch_rate_nm_min` |
| UV irradiance | `uv_irradiance_mw_cm2` |
| Exposure time | `exposure_time_s` |
| Step height (profilometer) | `step_height_nm` |

Staff and TAs can view measurement trends across all groups in **Staff Portal → Analytics → Process Data**.

### Offline mode

Sign-in is optional. All data is always saved to localStorage first. Signing in later will push accumulated local data to the database.

---

## Architecture

Both travelers are self-contained static HTML files sharing the same layout system:

| Component | Implementation |
|---|---|
| Cover | Dark-themed (`#1a1814`), 2-column grid: left (title, meta, legend, actions) / right (2-card grid) |
| Cover cards | Process flow generated from `PROCESSES` array; Key Equipment loaded from `travelers.schema_json` in Supabase (falls back to hardcoded list if offline) |
| Tab-bar | Sticky dark header; one tab per process; hides/shows sections on click |
| Sidebar | Hidden by default; shown on wide screens via `@media` if enabled |
| Step cards | `details/summary` collapsible; 4 px colored left bar (`ptype-X` CSS class) |
| Type colors | CSS variables per type (`--software-accent`, `--furnace-accent`, …); `ptype-X` classes apply them |
| LocalStorage | Keyed by `nmos-cb-` / `mw-cb-` (checkboxes) and `nmos-field-` / `mw-field-` (text fields) |
| Supabase | CDN UMD build; `get_or_create_traveler_run` RPC resolves user → group → run |

---

## Setup

These files are static HTML — no build step, server, or login required.

To use locally: download any `.html` file and open it in a browser.

To host: enable GitHub Pages on this repository (`Settings → Pages → Branch: master`). Files will be live at `https://prashantucsb.github.io/tcr-process-travelers/`.

---

*Department of Electrical & Computer Engineering · UCSB TCR*
