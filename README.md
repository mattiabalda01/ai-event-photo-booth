# AI Event Photo Booth

**An offline-first AI portrait booth for a live event: webcam capture with consent, an image-editing model, the event frame, operator approval and one email per guest.**

▶️ **[Interactive demo](https://mattiabalda01.github.io/demos/ai-photo-booth/)** · 📄 **[Full case study](https://mattiabalda01.github.io/projects/ai-photo-booth.html)**

> 🇮🇹 **In breve:** postazione fotografica con IA per l'assemblea nazionale di ottobre 2026. Scatta con la webcam, genera un ritratto illustrato, aggiunge la cornice dell'evento e lo invia via email a ogni partecipante. Funziona anche senza Internet, chiede il consenso a ogni persona e cancella le foto dopo 48 ore.

![Approval before email](docs/screenshot.png)

## Why I built it
The organisers of a national assembly wanted a personal souvenir for each guest, in the style of the event's artwork. Three constraints shaped it:
- guests must not queue while a portrait is generated;
- the venue's internet can't be trusted;
- only name, surname and email are collected, with explicit consent and short retention.

## What it does
- **Guest lookup and consent:** the email is confirmed and consent is never pre-ticked, for each person, in single or group (2-5) mode.
- **Capture:** USB webcam chosen directly, a face guide, a quality check and a light boost.
- **Second screen:** a teaser, a countdown and the shot, synced with the operator screen. The portrait is never shown there.
- **Generation:** six scenes, an image-editing model at 2K, the prompt version saved with each job.
- **Delivery:** a frame composed locally and one email per person.
- **Persistent queue:** resumes after network loss or a restart, and re-sends without duplicates.
- **Approval before email,** then "Switch to automatic".
- **"Check the station":** tests disk, webcam, AI service and mail without shooting or sending.

![Booth and wall screens](docs/booth.png)

## Architecture
```mermaid
flowchart LR
  subgraph ST["Booth PC"]
    CAM["USB webcam"] --> OP["Operator screen<br/>React + TypeScript"]
    OP <-->|"BroadcastChannel"| WALL["Wall screen"]
    OP -->|"shot + consent"| API["FastAPI<br/>localhost"]
    API --> DB[("SQLite<br/>guests, jobs, deliveries")]
    API --> F["Original photos<br/>deleted after 48 h"]
    WK["Queue worker<br/>resumes after network loss"] --> DB
    WK --> FR["Event frame<br/>(Pillow)"]
  end
  WK -->|"upload + edit + poll"| AI["Image-editing model API"]
  AI --> WK
  FR --> AP{"Approval?"}
  AP -->|"approved or automatic"| SMTP["SMTP"]
  SMTP --> P["One email per guest"]
```

## Tools and why I chose them
| Tool | Why |
|---|---|
| **FastAPI + async httpx** | The backend mostly waits on a remote image API. Async calls keep it responsive while jobs are polled. |
| **SQLite + a locked worker** | The queue must survive a crash or a reboot on one PC, with no server to install. |
| **React + TypeScript + Vite** | Two live screens with camera, countdown and dialogs are easier as typed components. |
| **BroadcastChannel** | Operator and wall are two windows of one browser, so they talk without a WebSocket server. |
| **Hosted image-editing model** | It starts from the real photo, so faces stay recognisable while the style changes. No GPU is needed at the venue. |
| **Pillow for the frame** | Composing locally keeps text and logos pixel-perfect; image models draw text badly. |
| **Playwright + a fake webcam** | The whole flow runs in a real browser without a camera, credits or emails. |

## Highlights
- **Offline-first, proven on site:** a no-internet run on the real station before the event, with the email delivered after reconnection.
- **Versioned prompts:** 15 prompt files; one revision fixed an anatomy error in a group test. Groups show exactly the people photographed.
- **Privacy in the code:**
  - minimal data and per-person consent;
  - photos expire after 48 hours;
  - a scheduled clean-up of the guest list.
- **Zero-cost testing:** the AI service and email are mocked; there's a 100-capture mixed run.

## Numbers
| | |
|---|---|
| Development | 16 commits in 4 days, the last on the morning of the event |
| Automated tests | 173 backend + 29 frontend, plus 10 browser runs |
| API endpoints | 24 |
| Prompt versions | 15 |

## Code
The source code, prompts and event artwork belong to my employer and stay private; this repository is a showcase. The demo uses made-up guests and drawn silhouettes, no real faces. I'm happy to walk through the code in an interview.
