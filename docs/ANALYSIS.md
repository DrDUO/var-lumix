# VAR-Lumix: Descriptive and Technical Analysis

## The problem
Football officials must judge fast incidents with little time. VAR-Lumix is a prototype assistant that brings video analysis, AI review and match logging into one web application.

## Approach
A hybrid, human-in-the-loop design:
1. **Continuous computer vision** in the browser for tracking and rule-based alerts.
2. **AI vision review** of frame sequences against a football event list.
3. **Workflow automation** as an additional, independent analysis route.
4. **Official verification**: suggestions can be confirmed or dismissed.

## Algorithms
| Task | Method |
|---|---|
| Detection | People and ball located in a background Web Worker |
| Teams | Players grouped by kit colour |
| Tracking | Detections matched between successive frames |
| Possession | Nearest player to the ball over consecutive frames |
| Offside | Positions at the passer’s last detected touch, compared with the second-last defender; adjustable line |
| Foul and card flags | Player posture, proximity to opponent and ball, and relative movement |
| Goal | Change in the on-screen score |
| Score, clock, shirt numbers | Optical character recognition |

## Models
| Model or service | Role |
|---|---|
| COCO-SSD (TensorFlow.js) | Object detection |
| Tesseract.js | Text recognition |
| Google Gemini (gemini-3.8-flash) | AI vision review |
| OpenRouter | Routes AI review to an available model |
| Claude (claude-sonnet-5-6) | Optional AI review |
| AI by Zapier | Frame analysis in the automation |

These are pre-trained models; none was custom-trained for this project.

## AI automation
1. The app sends recent frames to a PHP endpoint, protected by a passcode.
2. The endpoint stores them temporarily and triggers a Zapier Catch Hook with a one-time callback address.
3. Zapier checks the input, analyses the frames and returns JSON: event, confidence, description and team or player.
4. The app retrieves the result and adds it to the officials’ predictions.

## Events covered by AI review
Kick-off, throw-in, corner kick, goal kick, free kick, penalty kick, penalty shootout, goal, own goal, assist, yellow card, second yellow card, red card, substitution, offside, foul, slide tackle, handball, goalkeeper save, clearance, pass, cross, shot on target, shot off target, header, dribble, interception, block, hit the post, hit the crossbar, injury stoppage, VAR review, half-time, full-time, extra time, dropped ball, advantage played, time-wasting, ball out of play, pitch invasion, crowd disruption, medical stoppage, cooling break, penalty missed, penalty saved, foul throw, encroachment, referee warning, captain change, equipment issue, kick-off after a goal.

## Unique features
- Three complementary analysis routes in one interface
- Runs in a web browser, with no specialist hardware
- Interactive offside line review
- Choice of AI services with automatic fallback
- Live commentary, event log and exportable report
- The official stays in control

## Scope and limitations
VAR-Lumix is a decision-support prototype, not a certified officiating system. Accuracy has not been formally measured. Camera angle, ball visibility and frame sampling affect results. AI confidence values are model estimates.

## Future work
Accuracy evaluation on labelled clips, multi-camera input, pitch calibration and a football-specific trained model.
