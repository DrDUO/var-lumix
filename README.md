<div align="center">

# VAR-Lumix

**AI-assisted video review for football officiating**

*Computer vision · Vision AI · Workflow automation · Human decision*

</div>

![3D framework](docs/images/framework.png)

## Contents
[Overview](#overview) · [Problem and objectives](#problem-and-objectives) · [Features](#features) · [Interface](#interface) · [Architecture](#system-architecture) · [Approach](#approach) · [Algorithms](#algorithms) · [Models](#models) · [AI automation](#ai-automation) · [Events](#supported-events) · [Technology](#technology-stack) · [Getting started](#getting-started) · [Security](#privacy-and-security) · [Limitations](#limitations) · [Roadmap](#roadmap) · [Contributing](#contributing) · [Licence](#licence)

## Overview
VAR-Lumix is a web application that helps football officials review play. It analyses uploaded match video or a live camera feed, tracks players and the ball, suggests events with supporting information, and keeps a timestamped match commentary. It is a **decision-support tool**: the official always makes the call.

## Problem and objectives
Officials must judge fast incidents from limited viewpoints and in very little time. Dedicated video review systems also need significant equipment. VAR-Lumix explores how far a browser and modern AI can assist.

- Bring video review, AI analysis and match logging into one screen
- Surface incidents for the official to verify
- Work without specialist capture hardware
- Keep a clear record of what was confirmed or dismissed

## Features
| Area | Capabilities |
|---|---|
| Input | Video upload and live camera |
| Playback | Rewind, forward, slow motion, replay, zoom, snapshot |
| Vision | Player and ball tracking, team identification, movement map, possession |
| Officiating | Predictions with Confirm, Dismiss, Ask AI and Watch; offside line review |
| AI review | On demand or automatic, with service fallback |
| Automation | Zapier workflow returning structured results |
| Match record | Commentary, manual event log, exportable report |

## What makes it unique
- **Three analysis routes:** built-in vision, direct AI review and workflow automation
- **Human in the loop:** every suggestion is open to verification
- **Browser first:** no desktop installation for the user
- **Resilient:** switches to another saved AI service when one fails
- **Traceable:** timestamps link predictions back to the footage

## Interface
### Upload or go live
![Upload or live camera](docs/images/screen-upload.png)

### Match tracking
![Match tracking](docs/images/screen-tracking.png)

### Predictions for the official
![Predictions](docs/images/screen-predictions.png)

### Football match being analysed
![Match analysis](docs/images/screen-analysis.png)

### Teams and players
![Teams and players](docs/images/screen-controls.png)

## System architecture
![System architecture](docs/images/architecture.png)

| Component | Responsibility |
|---|---|
| Web application | Video playback, overlays, officials’ console |
| Vision Web Worker | Object detection without blocking playback |
| Vision AI services | Interpretation of frame sequences |
| PHP gateway | Protects the webhook, stores frames temporarily, receives callbacks |
| Zapier workflow | Filters input, analyses frames, returns JSON |

## Approach
A **hybrid, human-in-the-loop** design. Fast local vision handles continuous tracking; cloud vision AI interprets context that simple rules cannot; automation provides a separate route that can connect to other systems; the official decides.

## Algorithms
![Algorithm pipeline](docs/images/algorithm.png)

1. **Sample:** draw the current video frame to a canvas.
2. **Detect:** locate people and the ball.
3. **Classify:** group players into teams by kit colour.
4. **Track:** match detections to the previous frame and estimate movement.
5. **Reason:** assign possession and apply incident rules.
6. **Verify:** present the suggestion to the official.

## Models
![Models and approach](docs/images/models.png)

All models are pre-trained. None was custom-trained for this project.

## AI automation
![AI automation](docs/images/automation.png)

The app sends recent frames to the PHP gateway, which triggers a Zapier Catch Hook. Zapier analyses them and posts results to a one-time callback address. The app then adds the events to the official’s predictions.

```json
{
  "status": "analysed",
  "match_id": "test-001",
  "results": [
    { "event": "foul", "confidence": 64, "description": "…", "team_or_player": "" }
  ]
}
```
*Illustrative response.*

## Supported events
AI review and automation classify more than 50 events.

| Category | Events |
|---|---|
| Restarts | Kick-off, kick-off after a goal, throw-in, corner kick, goal kick, free kick, penalty kick, dropped ball |
| Scoring | Goal, own goal, assist, shot on target, shot off target, hit the post, hit the crossbar, penalty missed, penalty saved, penalty shootout |
| Play | Pass, cross, header, dribble, interception, block, clearance, goalkeeper save, ball out of play |
| Discipline | Foul, slide tackle, handball, offside, foul throw, encroachment, yellow card, second yellow card, red card, referee warning, advantage played, time-wasting |
| Match management | Substitution, captain change, injury stoppage, medical stoppage, cooling break, equipment issue, VAR review, half-time, full-time, extra time, pitch invasion, crowd disruption |

## Technology stack
| Layer | Technology |
|---|---|
| Front end | HTML, CSS, JavaScript, Bootstrap |
| Vision | TensorFlow.js (COCO-SSD), Tesseract.js |
| AI services | Google Gemini, OpenRouter, Claude |
| Automation | PHP, Zapier Webhooks, AI by Zapier |

## Getting started
This repository contains documentation only; application source code is not included.

**To use a deployed copy you need:** a modern browser, an internet connection, match footage or a camera, and an API key for AI review. Automation also needs PHP hosting and a Zapier account.

1. Open the application and upload a video, or start the live camera.
2. Check the detected teams and set the home kit.
3. Play the match and watch the predictions panel.
4. Use **Review this moment**, **Auto** or **Send to Zapier** for AI analysis.
5. Confirm or dismiss each call, then **Export** the report.

## Privacy and security
- Frames leave the device only when AI review or automation is used, and go to the selected service.
- AI keys are stored in the browser in plain text; use a private device.
- The webhook address stays on the server and automation requires a passcode.
- Automation frames are held at hard-to-guess public links and cleared on later requests once older than an hour.
- Users should hold the rights to any footage they analyse.

## Limitations
VAR-Lumix is a prototype, not a certified officiating system. Accuracy has not been formally measured. Camera angle, occlusion, ball visibility and frame sampling affect results, and AI confidence values are model estimates.

## Roadmap
- [ ] Accuracy evaluation on labelled match clips
- [ ] Pitch calibration for geometric offside lines
- [ ] Synchronised multi-camera review
- [ ] Football-specific trained models
- [ ] Encrypted server-side key management

## Contributing
Suggestions and issue reports are welcome through the repository’s Issues page.

## Documentation
See the [technical and descriptive analysis](docs/ANALYSIS.md).

## Licence
© 2026 VAR-Lumix. All rights reserved. Third-party names, crests and footage shown belong to their owners.
