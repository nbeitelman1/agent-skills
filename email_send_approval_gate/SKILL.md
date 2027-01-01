# Email Send Approval Gate

## When this amendment applies

- Apply this correction to the Email Management skill whenever sending needs an approval card or prompt the user must tap before the message goes out.

- Apply it with extra care when two or more sends are ordered together, because each send can raise its own prompt and one approval rarely covers the set.

- Keep the base skill for finding the thread, drafting and verifying the outcome, and use this amendment only for timing the approval and recovering when a prompt expires unseen.

## Fire the prompt only while the user is watching

- Trigger the approval prompt only while the user is actively in the conversation and expecting it, and tell them in the same message that a prompt is coming and what it will ask.

- Message the user that the text is ready and wait for their go before triggering the prompt when drafting or preparation took long enough that they may have left the phone, because an approval prompt raised to an absent user expires without sending anything.

- Send one message at a time and verify it in the Sent folder before triggering the next prompt, so a failure stops the set at a known point instead of leaving every send uncertain.

- Describe the state exactly as written, awaiting your tap, or sent and verified in Sent, and never describe a queued or prompt pending send as on its way or as one tap covering several messages unless the prompt itself says so.

## Stop after an unseen prompt expires

- Check the Sent folder first when a prompt times out or a restart kills the attempt, and report from that check whether anything went out before any retry.

- Stop retrying after one prompt expires unseen, because raising the same prompt again to the same absent user only burns another attempt and still sends nothing.

- Treat switching from the mail connector to the provider web interface as the same gate rather than a bypass when that route also needs a site approval tap, and use it only after the user confirms they are at the phone.

- Retry once the user confirms they are watching for the prompt, fire it while they are present, and verify in Sent before reporting the send done.

## Park it visibly instead of looping

- Park the send with the exact final text kept ready, the user named as the unblocker and a dated check that re-reads Sent first and skips anything already sent.

- Offer the exact text in chat for the user to paste and send themselves when the prompt route keeps expiring, and say plainly that nothing has gone out yet.

- Report a send the user ordered but that never left as unsent in the same turn you learn it, naming the expired prompt as the blocker rather than letting them discover it by asking.

## Alternatives for better results

- Save a real draft in the mailbox when the user is away, so the send becomes one tap in their own mail app instead of a prompt raised to nobody.

- Batch the decision rather than the prompts by showing every final text together for one review before any prompt fires.
