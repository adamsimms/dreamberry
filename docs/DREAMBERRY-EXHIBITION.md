# Dreamberry — Exhibition Brief

> Companion to [DREAMBERRY.md](DREAMBERRY.md). Presentation contract for physical
> installs — decisions only. Web window UX stays in the art brief §9.
>
> **Status:** open design — bake-off before locking Room-1 medium.

---

## 1. One sentence

Dreamberry in a gallery is the dead camera’s dream **taken out of the cabin window** —
the same live island weather and remembered frame, rematerialized as a field of light
(or a quiet changing print), with honesty and the photographic archive in other rooms.

---

## 2. Lineage (Mug Up)

*Mug Up* moved a hearth ritual outdoors — same tea and dialect, wrong architecture on
purpose. Exhibition Dreamberry does the same to the **window**: not a nicer monitor in a
frame (CABIN grammar), but the dream performed outside the architecture that made it.

References that set the light language (not to copy): **Jim Campbell** (low-res LED at
the threshold of recognition); **Leo Villareal** (discrete light as atmosphere).

---

## 3. Encounter

| Lock | Decision |
|------|----------|
| Tone | Silent and slow; sit with the field |
| Telepresence vs elegy | Both held; **telepresence first** |
| Visitor dial / “push to dissolve” | **No** — feels gimmicky |
| Occupancy / door-as-dial | Shelved for now |
| Preferred soft modulator | **Tide and/or moon** — oceanic scale, subtle, slow |
| Signal split (unchanged) | Island weather owns **image content**; third-place signal owns **grip** of the display only ([DREAMBERRY.md](DREAMBERRY.md) §4–§7) |

**Grip (open mapping):** moon illumination, tide height, and/or moonrise–moonset may
modulate brightness, dissolve, node count, or (fabric track) air on the cloth — never
fake Pinchard's weather onto the dream.

---

## 4. Spatial contract (two rooms minimum)

### Room 1 — the dream

- One luminous (or paper) presence. No drawer chrome on or beside it.
- Not a single standard monitor in a window frame.
- Medium **unlocked** until bake-off (§7); shortlist below. Form open too: a two-pane diptych or a single panel. Window-sized, not an architectural wall.

### Room 2 — the archive shore

- **Cloudberry originals**, printed: a series of **≥10**, about **16×20 or 20×30**. The corpus the dream field is trained on.
- Smaller than the dream field; memory as a body of photographs, not a competing window. Never mixed with generated frames.
- Grid and salon out: Cloudberry is one frame changing in time, so a grid reprints a second window and fights the dream field. Hang method otherwise open.

### Honesty / telemetry

- **Not** tacked beside the dream ([DREAMBERRY.md](DREAMBERRY.md) §9 gallery seam).
- Separate station or with Room 2: generated label, weather packet, hold / signal_lost,
  attributions. Dream and provenance across a gap.

### Wall text / voice

- Open: wall text, Doris’s voice, and/or another station — Indigenous debt and family
  authority acknowledged, not resolved ([DREAMBERRY.md](DREAMBERRY.md) §4).
- Not on the dream surface.

### Private gen archive

- Prefer **secret but not closed** — explore before locking out exhibition of the hourly
  log. If shown later, as abundance study, never as the public “window.”

---

## 5. Two exhibition tracks

| Track | Surface | When |
|-------|---------|------|
| **A — Gallery (sublime)** | Low-res LED field (matrix and/or sparse) | White cube / dark media room |
| **B — Simple / street** | **E-ink** (or quiet paper-like panel) | Storefront, civic window, lean show — daylight OK |

Same hourly dream pointer can feed both; bodies differ.

**Studio prototype phase (locked 2026-08):** **LED only** — HUB75 + frost *and* sparse WS2812 in parallel materials study. Fabric+fans and e-ink deferred until LED language is chosen. Scale target: window-sized.

**Shelved for Dreamberry Room 1:** civic full-bleed glass as primary (too straightforward);
media mesh (weak up close in a small room); Refik Anadol–style fine LED spectacle;
transparent OLED (gimmick risk); commercial Lite-Brite / Everbright play walls;
Janet Echelman–scale nets (wrong craft).

**Sibling project (not this brief):** electromechanical **flip-disc** as a tide-state
instrument — oceanic, slow, separate from the color dream.

---

## 6. Room-1 medium shortlist (pre–bake-off)

| Priority | Medium | Notes |
|----------|--------|-------|
| Strong | **RGB LED matrix wall** (HUB75 / tiled panels + diffusion) | Campbell language at room scale; dim + frost; prefer coarser pitch (≈P5–P10) over fine cabinets |
| Strong | **Custom sparse LED + diffusion / cell cups** | Artist-built pitch (e.g. 25–40 mm); closer to Campbell sculpture |
| Strong | **Flexible LED curtain / soft LED fabric** | Soft architecture; not a pane |
| Strong | **Projection on a simple moving sheet** | Fabric + quiet fans behind; dream rides the cloth |
| Track B | **E-ink** | Changing print; simple / street |
| Reference only | Villareal-like sparse point fields | If content gives way entirely to atmosphere |
| Contingency | Projection on fixed surface | Finance/ops fallback; not lead |

**Matrix scale:** window-sized (2026-11). Tiled matrices could go architectural (~10×12 ft), but the work does not. Same hourly dream → heavy downsample. Fine pitch (P2.5-class) and Anadol-style walls stay out of scope.

Legibility: need not resolve rocks across the room; vary with pitch / diffusion / cloth.
Test both “weather as light weather” and “horizon almost readable.”

---

## 7. Material bake-off (LED phase)

Same stills on **two** LED bodies first; score with the rubric. Fabric / e-ink later.

| Build | Size target | Prove |
|-------|-------------|--------|
| **A1 HUB75 + frost** | 12 P5 (64×32) panels on one Pi: two upright panes, each 96×128 px, 480×640 mm (18.9×25.2 in) | Soft glow with no visible pixel grid, via acrylic gap + frost; one pitch, with coarser pitches shown as software pixel blocks |
| **A2 Sparse WS2812** | ~1 m² @ ~25–40 mm centers + diffusion/cups | Sculptural discrete light; slower build / fab help OK |

**Playback (locked intent):** continuous **~1 hour crossfade** between successive dream stills (interpolate on the Pi; update the wall every ~1–2 s — not 60 fps video). Content from local stills / `current.webp` folder; the A1 prototype plays a fixed set of stills with no network. The Pi is playback only, not an inference box: on-board models fight RAM bandwidth, thermals and the matrix driver, and a generic 512² still takes minutes. Dreaming stays on GPU (Modal).

**Controller:** Raspberry Pi (already on hand) + `rpi-rgb-led-matrix` for HUB75; ESP32 + WLED *or* Pi for sparse. Montreal / 120 V North America power.

**Test stills:** one clear dial-0 morning; one fog/storm; one soft/collapse if available.

**Rubric (1–5):** out of the window · silent & slow · telepresence · honesty of medium ·
window scale · ops (power/heat/noise) · gut (prints next door, stay here).

**Build order:** A1 first (days, not weeks) → A2 with learning or a fabricator → pick language → materials study doc for venue/grant → scale.
Do not jump to fine-pitch cabinets.

---

## 8. Failure modes in the room

Unchanged semantics ([DREAMBERRY.md](DREAMBERRY.md) §7):

| Mode | Room behavior |
|------|----------------|
| Weather silence → **hold** | Field freezes on last success |
| GPU/channel → **signal lost** | Noise / static field (or e-ink equivalent of channel death) |
| Identity collapse | Honored dissolve — successful “failure”; updates the dream |

---

## 9. Open (non-blocking)

- Lock Room-1 medium and form (diptych or single panel) after A1 vs A2; bake-off likely during the Arteles residency (February 2027)
- Sound: barely audible island fog and wind, or none
- Tide vs moon vs both; venue tide vs Bonavista / shared ocean
- Grip ethic if presence ever returns (tighter vs looser when watched)
- Doris remote as named authority over grip (option; not visitor UI)
- Whether private hourly archive is ever shown
- About / wall-text wording for Indigenous debt
- Permanent commission vs touring rental (changes fabricator path)
- When to bring fabric+fans / e-ink back after LED language locks

---

## 10. Decisions log

One line per change, saying what changed and where. The body above is the current state; git keeps the history.

**2026-07-22 (exhibition spike):** Out of the window (no framed monitor as lead); silent, slow, telepresence-first, no visitor dial; tide/moon as the soft modulator; two rooms; honesty on a separate station; gallery and street tracks; bake-off before locking a medium; flip-disc is a separate project. §3 to §7, §9.

**2026-07-22 (RGB matrices):** HUB75 tiled matrices behind diffusion are a strong Room-1 path (≈P5 to P10); ~10×12 ft is realistic; fine-pitch cabinets out. §6.

**2026-08-06 (studio prototype):** LED-only phase, HUB75 + frost and sparse WS2812 in parallel; ~1 h crossfade playback; ~8 ft wall target; fabric and e-ink deferred. §5, §7.

**2026-09-07 (no grid):** §4 Room 2 says why grid and salon are out.

**2026-09-20 (Pi is playback):** §7: the exhibition Pi plays stills; dreaming stays on GPU.

**2026-11-02 (Room 2 back to the work):** §4 Room 2 and §9 return to the July contract; one application's proposal (lineage prints, portrait, book, paper grammar) lives with that application.

**2026-11-02 (window-sized):** §4 Room 1, §5 to §7, §9: the work is window-sized, not an ~8 ft or ~10×12 ft wall; diptych or single panel stays open until the bake-off; sound added as an open question.

**2026-12-20 (A1 prototype):** §7: A1 is 12 P5 panels as two upright panes of 96×128 px; one 5 mm pitch with software pixel blocks replaces swappable 5, 8 and 10 mm modules; target look is a soft glow with no visible pixel grid; the prototype plays a fixed set of stills offline. Form leans diptych and stays open (OD-002). A2 deferred: its optics are previewed as sparse dots (25 to 40 mm centres) on the A1 panels, and it is built only if that scores higher on the rubric.
