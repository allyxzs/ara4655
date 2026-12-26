# DIY Solar Energy Planner · ARA 4655

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4655/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4655/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="DIY Solar Energy Planner logo">

**Local diy solar energy planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local diy solar energy planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A plan with a deadline becomes a weekly number: what remains divided by the weeks left. Adjust the pace, not the safety checks.
- Small off-grid solar is a great teacher: panel, charge controller, fused battery and low-voltage loads. Never connect DIY solar to household mains or the grid without a licensed professional and local approval.
- Progress is information, not pressure: a slower week is data for the plan, and safety checks come before speed on the bench.
- Everything stays on this device: export a local JSON backup you control; nothing about your projects or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:46550> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned solar setups** = `22.0`
- **Already done** = `5.5`
- **Done per week** = `1.0`
- **Weeks in the plan** = `7.0`

Outputs:

- **Still to do**: `16.5`
- **Needed per week**: `2.36`
- **Projected by the deadline**: `12.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4655 demo
DIY Solar Energy Planner
{"agent": "ara4655", "name": "DIY Solar Energy Planner", "inputs": [22.0, 5.5, 1.0, 7.0], "result": [16.5, 2.36, 12.5, 25.0]}
$ ./bin/ara4655 calculate 22.0 5.5 1.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4655","port":46550}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your maker data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: low-voltage electronics only (battery and USB), no accounts and no tracking. Never work on household mains wiring yourself: that belongs to a licensed professional, and drone flying follows your local rules. Small off-grid solar is a great teacher: panel, charge controller, fused battery and low-voltage loads. Never connect DIY solar to household mains or the grid without a licensed professional and local approval.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (46xx · Robotics, Electronics & Maker Culture).
