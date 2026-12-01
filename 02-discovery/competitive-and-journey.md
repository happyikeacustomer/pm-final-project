# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A frontline driver who completes dozens of stops a day, often outdoors and with his hands full.
- **Goal, what is this user ultimately trying to achieve?:** Mark each stop delivered quickly so he can move on to the next one.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** At a doorstep in the rain with a package in one hand, he must tap through three screens to mark a stop delivered (UXR-01, BUG-2055). He has started texting his dispatcher instead, so the app is bypassed at its most frequent action
- **External tools, the outside platforms or tools the user is forced to use:** Text messaging to the dispatcher.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Reach the doorstep and hand off the package. The app isn't touched yet. His hands are full and it may be raining (UXR-01).
Skip the in-app flow. Marking the stop delivered takes 3 taps across 3 screens (BUG-2055), so he doesn't start it.
Text the dispatcher that the stop is done. This is the documented workaround. The research doesn't say what the message contains or which app carries it.
Move on to the next stop. The stop is delivered in practice but still open in the app.
Leave the dispatcher to reconcile. The dispatcher has to read the text and update the record, or it stays out of sync. Either way, the board lags (UXR-09, BUG-2072).
- **Core frustration, the exact moment the process feels most “broken”:** Standing at the doorstep, in the rain, with a package in one hand, facing three screens just to record a delivery that is already done.
- **The evidence, a specific quote or behavior from the research that proves this:** Primary evidence

"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01, Diego, delivery driver, 3 years)

This one quote proves three things at once:

The friction: three screens to complete the action.
The conditions: rain, doorstep, one hand occupied.
The behavior: he has switched to texting the dispatcher.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://claude.ai/artifact/Q9JffqZL3ikWDautvxsfvX#play-15dd8cd198dd
