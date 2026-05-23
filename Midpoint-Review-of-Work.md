# Tunnel — Midpoint Review of Work

## Setup
 
We ran the session at our LGM table using Scenario A from the test plan — the pre-populated Wine Find demo report. The setup matched the plan closely:
 
- The dashboard was pre-loaded with the Wine Find demo data so testers did not have to fill out the setup form themselves.
- PostHog was running in the background capturing session replays and the funnel events listed in the test plan (`dashboard_viewed`, `demo_mode_used`, model-tab interactions, etc.).
- A teammate served as a silent human observer, taking notes on verbal reactions and moments PostHog couldn't capture — confusion, hesitation, questions asked aloud.

We did not run Scenario B (live analysis on a tester chosen company). A few bugs in that flow weren't fully resolved in time, so we deliberately scoped the session to Scenario A to keep the experience clean.
 
## Goals & Expected Outcomes
 
Going in, the questions we most wanted to answer were:
 
1. Does the visibility score immediately communicate value to someone seeing Tunnel for the first time?
2. Is the multi-model comparison (GPT-4o / Claude / Gemini) legible, or does it add cognitive load?
3. Are the recommendations and missed opportunities sections actionable to a non-team-member?
4. Where do users slow down or get stuck on the demo dashboard?

Our prediction was that the dashboard layout would feel familiar enough (it borrows conventions from SEO and analytics tools) that testers would orient quickly, but that the meaning of specific metrics e.g. visibility score may need explaining.

## How It Went
 
Two testers participated. Both sat with us, worked through Scenario A, and gave verbal feedback throughout. The session ran without technical issues — the demo data loaded, PostHog captured cleanly, and the observer was able to take notes without interrupting.
 
### Validations
 
- The dashboard layout is legible. Testers oriented quickly. They could tell they were looking at a report about a company called Wine Find, and they understood that the page was showing them some kind of analysis output. No one stared at the screen trying to figure out what kind of app they were in.
- The model tabs (GPT-4o / Claude / Gemini) worked better than we feared. This was the UI element we were nervous about, and it turned out to be one of the clearest parts of the experience. Testers immediately read the tabs as a per-model breakdown and understood that each one showed how a different AI assistant talked about the company. 
- Curiosity was high. Both testers asked follow-up questions about how Tunnel works under the hood — how ranking in an LLM response is even measured, what the pipeline looks like. That's a positive signal: the product premise is interesting enough to make people want to know more.

### Surprises
 
- Testers were confused that they couldn't edit the seeded company info. Because we'd pre-loaded Wine Find for the demo, the setup form fields were filled in and not editable. Testers initially read this as a bug or restriction rather than an intentional demo state. 
- The visibility score didn't land as a value prop. Testers could see the number, but they asked, in their own words, "what does this actually mean for me as a brand, and why should I care?" The score communicated that something is being measured but not why measuring it matters. This was the most important finding of the session.
- Demo data on an unfamiliar company is hard to evaluate. Both testers said some version of "I don't know enough about Wine Find to tell whether these results are good or bad." They couldn't tell if a visibility score of X was strong, weak, or middling, because they had no prior intuition about how a wine pricing app sshould show up in LLM responses. 

## Data & Commentary
 
PostHog session replays were watched after the session and largely reinforced what the observer had noted live: testers spent the most time on the top of the dashboard (Visibility Score and the model tab area), clicked between the model tabs deliberately, and scrolled through the recommendations / missed opportunities sections more quickly. Observer notes captured the verbal questions PostHog can't see, particularly the recurring "what does the score mean to me?" and "how do you actually measure this?" questions. These were the highest-signal pieces of data from the session.
 
## Conclusions & Actions
 
### What we did well
 
- The dual feedback setup (PostHog session replays + human observer) worked. Each channel covered the other's blind spot: PostHog captured the behavior precisely; the observer captured the verbal reactions PostHog can't hear. When we went back to the replays after the session, they confirmed rather than contradicted the live notes.
- Pre-loading the demo data made the session start fast. Testers were interacting with substantive content within seconds rather than filling out a form.

### What we'd do differently next time
 
- Get Scenario B working. With Scenario B available, testers could have run an analysis on a company they actually know, which would have addressed the "I can't evaluate these results" problem directly.
- Make the demo-vs-real distinction obvious in the UI. Make it trivially clear at a glance whether you're looking at seeded demo data or your own analysis, with a clear path to "run your own."

### What we learned and how we'll use it
  
- Add a "what is this and why does it matter" explainer when users land on the dashboard. A short blurb, probably with an SEO analogy ("Tunnel is to AI assistants what SEO tools are to Google") to anchor an unfamiliar concept in a familiar one. The visibility score should not have to defend itself; it should arrive with context.
- Change the demo data to a well-known brand. Wine Find is too foreign for testers to evaluate intuitively. Swapping in a recognizable company (Notion, Spotify, or similar) will let new users immediately judge whether the results "feel right," which is the fastest path to building trust in the tool.
