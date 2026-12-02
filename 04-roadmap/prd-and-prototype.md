# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B11 – One-Tap Mark Delivered

Simplify the delivery completion process from three screens to a single tap, allowing frontline drivers to instantly record completed deliveries in the RouteLogic app instead of texting dispatchers. This directly addresses the driver's biggest frustration and improves our primary M3 metric: the percentage of completed stops recorded in-app.
- **My finalized Must-Haves (after overriding the AI):** One-tap completion action: Provide a single, clearly visible Mark Delivered button on the active delivery stop.



Correct stop identification: Automatically associate the action with the currently selected delivery, preventing completion of the wrong stop.



Immediate status update: Change the stop status to Delivered immediately after the driver's action.



Dispatcher synchronisation: Send the completed delivery status to the Live Dispatch Board so dispatchers do not need a separate text message.



Confirmation feedback: Show a clear success state so drivers know their delivery has been recorded.



Basic event tracking: Record completion events and timestamps to measure the percentage of stops marked delivered in-app.
- **What I demoted from Must → Should/Won’t, and why:** Must → Should Have

Undo or correction: Valuable for recovering from accidental taps, but the core feature can function without it. I would add it if sprint capacity allows.

Completion timestamp visibility: Useful for operational transparency, but immediate delivery status synchronisation is more important.

Advanced error handling and retry experience: Basic failure feedback is essential, but a more sophisticated recovery experience can follow once the core workflow is validated.

Pilot analytics enhancements: Detailed dashboards can wait; basic event tracking is sufficient to measure the primary metric.

Must → Could Have (V2)

Delivery photo and digital signature: Useful proof-of-delivery enhancements, but they add complexity and are not necessary to reduce the three-screen completion process.

Voice confirmation: Could improve hands-free usability, but is not essential to validate one-tap completion.

Must → Won't Have (Now)

AI delivery assistant and predictive ETA: Do not directly address the driver's moment of misery and would introduce unnecessary complexity.

Fleet analytics and coordinator dashboard redesign: Serve management and coordinator needs rather than the primary driver persona.

Gamification and driver rankings: Add functionality without improving the primary success metric.

Broader compliance and route optimisation features: Separate product problems that would dilute the four-week pilot.

My reasoning: I prioritised the minimum experience that allows a driver to mark the correct delivery complete in one tap and immediately synchronise that status with dispatch. Everything else must justify its inclusion through measurable impact, not stakeholder preference or technical novelty.

With two engineers, one designer and one CS lead, protecting the four-week pilot scope is essential.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** The PRD explicitly separates delivery completion from dispatcher synchronisation. A driver can mark a delivery complete with one tap, while the prototype simulates the dispatch update locally rather than requiring a real backend integration.

This is important because it preserves the core user experience without creating unnecessary technical dependencies or putting the four-week pilot at risk.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The biggest gap my prototype exposed was that my PRD explained how to complete a delivery, but not clearly what happens immediately after completion.
What I had to update
1. Next-stop progression was undefined.
The PRD included a “Next Delivery” action but didn't specify whether the next pending stop automatically becomes active or the driver must select it.

2. Route counters needed explicit behaviour.
I had to clarify that completing a delivery updates:
- Delivered stops (+1).
- Remaining stops (-1).
- Route progress.
- The active delivery status.
3. Dispatch synchronisation needed clearer feedback.
The prototype needed to distinguish between a locally completed delivery and a simulated dispatch update, without suggesting a real backend connection.

4. Duplicate actions needed protection.
The Mark Delivered button must become disabled after successful completion to prevent duplicate events.
The most important PRD update
I would add this acceptance criterion:
After successful delivery completion, the system updates route counters, records the completion timestamp, displays confirmation and makes the next pending delivery available as the active stop.

My reflection
The prototype exposed a gap between defining a feature and defining the complete user journey. My original PRD focused on the one-tap action, but the prototype made me consider the operational experience immediately before and after that action
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/happyikeacustomer/pm-final-project/blob/main/04-roadmap/RouteLogic%20Velocity%20App%20Screens.png
