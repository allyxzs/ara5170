# Mods & Communities Planner · ARA 5170

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5170/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5170/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Mods & Communities Planner logo">

**Local mods & communities planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local mods & communities planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A deadline becomes a weekly number: levels or sessions left divided by play weeks. Adjust the pace, never the rest day for hands, eyes and back.
- Mods thrive on credit and backups: note authors, versions and load order, and keep a clean save before the community masterpiece loads.
- Progress is information, not pressure: a slower play week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your saves, notes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:51700> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned mods and community projects** = `28.0`
- **Already done** = `7.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `10.0`

Outputs:

- **Still to do**: `21.0`
- **Needed per week**: `2.1`
- **Projected by the deadline**: `17.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5170 demo
Mods & Communities Planner
{"agent": "ara5170", "name": "Mods & Communities Planner", "inputs": [28.0, 7.0, 1.0, 10.0], "result": [21.0, 2.1, 17.0, 25.0]}
$ ./bin/ara5170 calculate 28.0 7.0 1.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5170","port":51700}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. No betting and no real money: records, rankings and personal bests are play notes only. Protected game content only as brief reference; play and share only what you own or are licensed for. Mods thrive on credit and backups: note authors, versions and load order, and keep a clean save before the community masterpiece loads.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (51xx · Video Games, Digital Worlds & Play).
