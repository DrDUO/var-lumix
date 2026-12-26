# VAR-Lumix: Technical and Descriptive Analysis

## 1. What VAR-Lumix is
A browser-based assistant for football officiating that combines computer vision, vision AI and workflow automation. It turns match footage into reviewable suggestions, commentary and a report.

## 2. Approach
![Framework](images/framework.png)

| Layer | Role | Output |
|---|---|---|
| Capture | Accept video or camera input | Frames |
| Perception | Detect, track, read text | Positions, teams, score |
| Intelligence | Apply rules and vision AI | Suggested events |
| Automation | Run the Zapier route | Structured JSON |
| Decision | Official review | Verified log |

The layers are complementary. Local processing gives continuous feedback; cloud AI adds context; the official supplies judgement.

## 3. Algorithms
![Pipeline](images/algorithm.png)

| Function | Method | Main sensitivity |
|---|---|---|
| Detection | Pre-trained object detector in a Web Worker | Small or hidden ball |
| Team identification | Kit-colour grouping, adjustable by the user | Similar kits, lighting |
| Tracking | Frame-to-frame matching | Camera cuts and pans |
| Possession | Nearest player over consecutive frames | Ball visibility |
| Offside | Passer’s last detected touch; second-last defender; adjustable line | Perspective; halfway line is not detected |
| Foul flag | Player goes down near an opponent and the ball | Posture is only a proxy |
| Card flag | Fast relative movement in that contact | Prompts a replay check, not a sanction |
| Goal | Change in the on-screen score | Score graphic quality |
| Text | Optical character recognition | Resolution and fonts |

## 4. Models
![Models](images/models.png)

- **COCO-SSD:** general object detector used for people and the ball.
- **Tesseract.js:** reads score, clock and shirt numbers.
- **Gemini, Claude:** interpret several frames together.
- **OpenRouter:** routes a request to an available vision model, which can differ between requests.
- **AI by Zapier:** classifies frames inside the automation.

## 5. AI automation
![Automation](images/automation.png)

1. Recent frames are captured in the app.
2. The PHP gateway checks the passcode and stores the frames.
3. It calls the Zapier Catch Hook with frame links and a one-time callback address.
4. The workflow filters empty requests and analyses the frames.
5. It returns event, confidence, description and team or player.
6. The app displays the events for verification.

## 6. Unique features and value
- Combines three analysis routes in one interface
- Keeps the official in control
- Continues with another service when one fails
- Uses ordinary cameras and browsers
- Produces an exportable match record

Potential users include referee training programmes, academies and grassroots competitions, subject to validation.

## 7. Evaluation plan
Accuracy should be established before match use: label test clips, run each route, then compare precision, recall, false alarms and response time for each event type.
