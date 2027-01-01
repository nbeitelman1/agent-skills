# Incoming Message Triage

## Verify direction before attributing

- Check the direction field on a relayed message before you name anyone in a report, alert or summary.

- Treat the thread partner as the sender only when the direction is inbound, and treat that partner as the recipient when the direction is outbound.

- Report an outbound message as the user's own sent text when you report it at all, and never attribute it to the other person in the thread just because their name heads that thread.

- Say the direction is unconfirmed and hold off naming a sender when the relay record carries no clear direction.

- Apply the user's sent text posture to outbound messages, staying quiet on routine texting and surfacing a sent text only when it completes or tests something actively being worked on, is directed at you by name, or a conversation could use a second pair of eyes.

## Resolve the sender before reporting

- Look up the sender number or handle in the synced contacts before you describe the sender in any report, alert or summary.

- Search the cached contacts with `the local CLI contacts search --match-mode ranked --query <number>` using the number exactly as it arrived, following the Device Data skill.

- Trust the phone matching in that search, which ignores formatting and country code differences when the final seven digits agree.

- Check contacts status when a lookup returns nothing and freshness could explain the miss, and say the cache may be incomplete instead of calling the sender unknown.

- Use a live contact search through `a paired device` when a paired device is reachable and offers it and the cached search found no match.

- Search memory, people notes and recent conversation for the number or handle before calling a sender unknown when contacts and the relay cache both miss. A person the user already identified in an earlier conversation is a known sender even when the machine address book never received them.

- Treat a relay or feed cache miss as evidence the cache is incomplete, not as evidence the sender is a stranger. Report the resolved name and name the cache hole so the fix targets the address book or contact sync at the root.

- Test a replacement message feed on the user's deciding criterion with a known failing case before closing the old feed. Check whether both feeds read the same contact cache, because speed and coverage gains cannot fix names when the shared source is missing the person.

- Pause a cutover and present the failed test when the deciding criterion fails after the order but before execution. Hold the old feed by default when the user is undecided, and keep rollback available until the new feed passes the named case live.

## Handle matches and misses

- Name the sender by the resolved display name when exactly one contact or record matches, and include the number only when it helps the user tell people apart.

- Ask which person is meant or report both names when two or more distinct contacts match the same number or handle, and never pick one silently.

- Say the number is not in the synced contacts or the user's records only after both lookups have run and returned no match, and phrase it that way rather than saying you have no name for it.

- Apply the same lookup before staging an outgoing draft, so a recipient named in conversation is resolved from contacts instead of being reported as missing a number.

## Establish provenance before assessing

- Establish when a forwarded, relayed or quoted message was written before assessing what it says, and keep its delivery time distinct from its writing time.

- Judge a premise in the message against what was true when it was written, and call it dated rather than inconsistent or careless when events after the writing explain the gap.

- Check memory and the user's own notes before calling a named person, role, team or system in the message invented or decorative, because it may be part of the user's real setup that this session has not met yet.

- Label that reading unconfirmed and ask the user when no record settles whether a named thing is real, instead of building an assessment on its being made up.

- Withdraw a point built on provenance plainly in the same report when the user corrects the writing date or identifies a named thing as real, and keep only the points that survive that correction.

## Report the message

- Lead with the resolved sender name, then the message content, then any action it seems to call for.

- State plainly that a message was the user's own when its direction is outbound, so its content is never read as news about the other person or their situation.

- Correct the record in one line when an earlier report misnamed a sender or misread a direction, and note the correct contact so later triage reuses it.

- Show only the contact fields the report needs, and do not infer anything about a person from their contact entry beyond the name and number.

## Alternatives for better results

- Cite an identification that came from conversation or people notes as coming from there rather than from contacts, so a later reader knows which source to repair.

- Report the message promptly with the number and a note that identification is still unconfirmed when a lookup cannot run, rather than delaying the report or guessing a name.
