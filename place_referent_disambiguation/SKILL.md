# Place Referent Disambiguation

## When this amendment applies

- Apply this correction to the Place Discovery skill whenever the user names a place only by a pronoun or short phrase such as that pharmacy, that store or that office, and more than one matching place is live in the conversation or the user context.

- Keep the base skill for finding and verifying the place, and use this amendment only for deciding which place the user means before hours, distance or availability are reported.

## Resolve the referent by person and errand, not recency

- List the candidate places silently before answering, including places tied to a different person, a pending pickup, an appointment or an errand already owed. The most recently mentioned place is only one candidate, not the default answer.

- Weight the person who has to go and the errand they have to do above recency. When the user says another person has to go there, check that person's own usual place and pending errand first.

- Name the place you resolved, with the person and errand that identify it, in the answer itself. A bare closing time with no named place hides a wrong referent until the window is missed.

## Ask or give both when the candidates differ

- Ask one short question naming each candidate when the referent stays ambiguous and the window allows waiting for an answer and the candidates have different hours, locations or deadlines.

- Give both candidates with their own verified hours, each labeled by name and person, when asking would burn a tight window. Lead with the earlier closing time so the urgent run is visible first.

- Never report one confident closing time, open status or travel window while a second plausible candidate with a materially different answer remains unchecked. Speed does not settle which place was meant.

## Alternatives for better results

- Offer the two candidates as tap choices when the chat surface supports them, with the earlier closing candidate first, so one tap settles the referent without a typed reply.
