# Changelog

Notable changes to Dreamberry. The public artwork uses milestones **M0–M7**, not
semver — this file tracks shipping notes.

## Unreleased

- **Media folder names:** `02-STUDIES` is now `MOCKUPS` and `03-TESTS` is now `TESTS`. Scripts write to `$MEDIA_DIR/TESTS/<YYYY-MM>-<NAME>/`.
- **Media folder:** dial sweeps, the night A/B and the M3 eval write to `$MEDIA_DIR/03 TESTS/<YYYY-MM> <name>/` (synced Drive) when set. `data/raw/` is fetched on demand (`scripts/download_images.py`).
- **Docs:** the brief and exhibition contract hold the current state; decisions logs are one line per change; agent routing lives in `AGENTS.md`. Application material lives in the private studio repo.
- **Twilight honesty (#27):** night/twilight dial-0 anchors prefer the same USNO
  solar band and reject auto-exposed bright inits (`anchor_honesty` in
  `config/dream.yaml`). Sidecar records `anchor_reject_reasons` /
  `anchor_mean_luminance`. Empty honest night pool holds rather than inventing
  daylight.
- **Private archive browse (#37):** Access-gated studio at
  `dreamberry.adamsimms.xyz/archive/` (Cloudberry day-column gallery + full
  viewer). Thumbs at `archive/thumbs/*.webp` so the grid never loads full PNGs.
  Allowlist `hello@adamsimms.xyz`. Rebuild:
  `scripts/build_archive_index.py --upload-ui` and
  `scripts/build_archive_thumbs.py`.
- **Dual license (#39):** code/docs MIT; Cloudberry stills, public Dreamberry
  frames, and the private hourly dream archive CC BY 4.0. Sacred archive stays
  product ethics; reuse outside the piece is explicit (`NOTICE`, README, about,
  drawer). Weather upstreams and model weights unchanged.
- **Night lighting:** when `solar_elevation < −6°`, dial-0 keeps its public dial
  label but raises denoise and lowers ControlNet/IP (DREAM033 A/B values) so
  night hours darken instead of staying GoPro-bright
- **Cost cut:** hourly Modal path is **A10 + SDXL-native** (no SUPIR on cron);
  SUPIR ~4000×3000 via on-demand `upscale_archive`. Gate/publish failures →
  `signal_lost` noise for that hour (weather silence still holds)
- Public window: mid-join crossfade — `previous.webp` + wall-clock progress so a
  cold load at :30 is ~50/50; dream→dream ~1h; signal_lost in/out ~10s
- Hourly path: first-attempt seed is hour-derived (hash of the weather hour) so
  dial-0 frames can micro-vary between hours; same hour stays replayable
- Weather-NN: hard day/night gate at `solar_elevation < −6°` so twilight/night
  packets cannot anchor on dawn/day frames (dial-0 daylight leak)
- Repo docs: README architecture diagram, CONTRIBUTING, SECURITY, CODE_OF_CONDUCT,
  LICENSE, CHANGELOG, AGENTS

## M0–M6 (first public path)

- **M0** — Curated Cloudberry corpus + EXIF pairing + ERA5 weather packets
- **M1** — Weather schema (`compose_prompt` + weather-NN); train ≡ live vocabulary
- **M2** — SDXL + ControlNet + IP-Adapter dream engine; dial schedule; canonical frame
- **M3** — Identity-collapse + season gates; dial-0 eval baseline
- **M4** — Hourly path: weather → generate → gate → sidecar → SUPIR
- **M5** — Modal L40S cron + dedicated R2 bucket; hold vs signal-lost honesty
- **M6** — Public window under `art.adamsimms.xyz/dreamberry` (artist dial 0)

## Ahead

- **M7** — Containered dreams-about-dreams / forgetting arc (variable end timing)
