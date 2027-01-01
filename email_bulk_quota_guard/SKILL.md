# Email Bulk Quota Guard

## When this amendment applies

- Apply this correction to the Email Management skill whenever a job will read, download, send or file mail in bulk, such as collecting dozens of exported files, attachments or messages from one mailbox.

- Apply it also whenever a scheduled or frequent email watch shares that mailbox, because bulk work and the watch draw on the same connector quota.

- Keep the base skill for finding, triage, drafting and sending, and use this amendment only for how the work budgets quota and reports degradation.

## Budget before starting bulk work

- Estimate the request count before the first bulk call, counting one list or search plus a read and an attachment download for each item that needs them.

- Name every scheduled watch, send queue and other recurring job that shares the same account, and reserve enough quota for the priority watch to keep running for the rest of the quota period.

- Shrink the first batch when the estimate could approach the ceiling, and finish and file that batch before starting the next one.

- Tell the user before starting when the full bulk job cannot fit beside the priority watch, and offer the choice between a smaller batch now and the remainder after the quota resets.

## Spend quota once per item

- Run one list or search for the whole set and cache the message IDs, subjects and sequence numbers it returns in a persistent file, not in a temporary folder a restart can wipe.

- Read or download each item once, record its state in that cache as it lands, and resume from the cache after any interruption instead of rescanning the mailbox.

- Distinguish a message wrapper or text-only filing from a complete filing with its attachment, and never mark an item complete in an index until the part the job promised is actually saved.

- Process priority and time sensitive mail before the bulk backlog in every cycle, so bulk items never consume the last quota ahead of mail that needs action.

## Stop at the first rate limit

- Stop bulk calls at the first rate limit or daily cap response, and do not keep retrying the bulk job on a short watch cycle while the cap is in force.

- Queue one idempotent catch-up run for after the reset that re-derives what is missing from the persistent cache, files only the incomplete items and reports the final missing list.

- Consolidate or stagger watches that share one account so a bulk collection watch and a priority watch never hammer the same capped account in parallel, and make the bulk watch yield first.

## Surface degradation in the same turn

- Tell the user in the same turn the cap is hit, naming what is paused, how many items are queued, what still works and which fallback is already running.

- Never let the user discover a paused priority watch by asking whether mail is still being checked, and never describe a capped watch as merely waiting on the clock without naming the cap.

- State when the quota is expected to reset only when the connector or provider actually says so, and otherwise say the reset time is unknown.

- Report the catch-up result against the original total when it runs, naming complete, text-only and still missing counts separately.

## Alternatives for better results

- Move a large file transfer off email entirely when the sender can share a folder or repository instead, so attachments never spend mailbox quota.

- Collect only the wanted subset first when a full set is large, and let the user decide whether the remainder is worth a second quota period.
