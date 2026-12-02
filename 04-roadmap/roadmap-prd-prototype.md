# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A frontline delivery driver, represented by Diego (UXR-01), who completes dozens of delivery stops every day, often outdoors, in challenging weather conditions and with his hands full.

His goal is to complete each delivery quickly, record it accurately and move on to the next stop without unnecessary administration.
- **Primary success metric (M3), your leading indicator:** Percentage of completed stops recorded directly in the RouteLogic app rather than reported through external messages to the dispatcher.

The target is to increase in-app delivery completion by simplifying the Mark Delivered process from three screens to one tap.

Secondary measures:
- Number of taps required to complete a delivery (3 → 1).
- Time taken to mark a delivery as completed.
The baseline and percentage improvement target must be established through instrumentation before the pilot.
- **Moment of misery (M2), the specific friction blocking the goal:** Standing at a customer's doorstep in the rain, holding a package in one hand, the driver must navigate three screens just to mark a delivery as completed.

This creates unnecessary friction at the most frequent point in the driver's workflow. As a result, drivers bypass the app and text their dispatcher instead. This leaves delivery records incomplete or delayed and creates additional reconciliation work for dispatchers.

Evidence: Diego (UXR-01) explicitly reported that he has started texting his dispatcher instead of using the three-screen process.
- **Guardrail metric (M3), what must not drop or break:** Two existing product performance indicators must be protected:
- Driver CSAT for Core Dispatch: minimum 4.3 – simplifying delivery completion must not negatively affect driver satisfaction.
- Live Dispatch Board adoption: minimum 88% – the improvement must not compromise adoption of this critical operational feature.
The objective is to simplify the driver's experience while maintaining the quality and reliability of existing core functionality

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B3 – Shift Handoff Wizard

Based on M2 user research.

Addresses a clear operational pain point by simplifying shift handoffs.

Saves approximately 6.8 minutes per day.

A guided workflow is achievable without complex AI development and delivers measurable time savings.

B1 – One-Click Compliance Checklist

Based on M3 data.

Targets the 14.6-minute compliance process, a significant source of operational friction.

Replacing the manual process with a smart, pre-filled form could reduce completion time and errors.

Delivers measurable efficiency gains using existing workflow improvements rather than introducing AI complexity.

Why these two?

Both address documented customer problems, have measurable potential impact and can be delivered with relatively contained engineering effort. They improve existing workflows rather than adding features simply to satisfy stakeholder requests.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I overrode the AI's scoring for several features:

- **B7 Contextual AI ETA Display:** Value 3 → 1. Although predictive ETA sounds innovative, current adoption is only 11%, and it does not directly improve my primary metric: the share of stops marked delivered in-app.
- **B8 Fleet Analytics Manager View:** Value 3 → 1. It serves management rather than my primary persona, the frontline delivery driver.
- **B1 One-Click Compliance Checklist:** Retained Value 2, Effort 2. Despite strong compliance evidence, it addresses a different user problem from the driver's core friction.
- **B3 Shift Handoff Wizard:** Retained Value 3, Effort 2. The 6.8 minutes saved daily is valuable, but it is secondary to improving delivery completion.

I also introduced B11 – One-Tap Mark Delivered (Value 5, Effort 2), because the existing backlog misses the most important problem identified in my M2 research.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes. The AI risks overvaluing B8 Fleet Analytics Manager View, B9 Compliance Audit Trail Export and B7 Contextual AI ETA Display because they reflect management, Sales or Engineering priorities rather than the frontline user's most significant pain point.

My M2 research identifies a clear problem: drivers need three screens to mark a delivery complete, so they often bypass the app and text their dispatcher instead.

I therefore prioritise evidence from actual user behaviour over stakeholder requests and technically attractive features. Features must solve a validated customer problem, not simply satisfy an internal request.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The AI underweighted the operational evidence around compliance and workflow friction.

M3 highlights:
- The compliance process takes approximately 14.6 minutes, creating a significant administrative burden.
- Compliance completion is only 48%, indicating an important workflow problem.
- Contextual AI ETA adoption is only 11%, suggesting that adding more AI functionality should not be the immediate priority.

B1 One-Click Compliance Checklist deserves further consideration because it addresses a measurable operational problem. However, I would keep it separate from the driver-focused pilot.

My decision is to prioritise the validated driver problem first, measure improvements in in-app delivery completion, and protect existing CSAT and Live Dispatch Board adoption.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** B11 – One-Tap Mark Delivered (Value 5, Effort 2)
My highest priority. Reduce delivery completion from three screens to one tap, directly addressing the frontline driver's biggest frustration and improving the percentage of stops recorded in-app.

B11 – Pilot instrumentation
Establish a baseline for in-app delivery completion and track completion time, adoption and driver feedback across the three pilot accounts.

I am deliberately keeping the pilot focused rather than forcing additional features into the sprint. B3 Shift Handoff Wizard and B1 One-Click Compliance Checklist remain candidates for later phases.
- **What I cut, and the “no” I’m protecting the scope from:** I am cutting B2 Smart Daily Report Auto-Fill, B4 Mobile-First Coordinator Dashboard, B7 Contextual AI ETA Display, B8 Fleet Analytics Manager View and B9 Compliance Audit Trail Export from the current initiative.

I am also deferring B10 In-App Coordinator Training.

My biggest "no" is to building features simply because Sales, Engineering or management requested them, or because they involve AI.

With only two engineers, one designer and one CS lead, I must protect the four-week pilot from scope creep. Every feature must contribute to solving the frontline driver's core problem.

I will only expand scope after demonstrating measurable improvement in in-app delivery completion without compromising CSAT (4.3) or Live Dispatch Board adoption (88%).
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/happyikeacustomer/pm-final-project/blob/main/04-roadmap/RouteLogic-Velocity-Roadmap.html
