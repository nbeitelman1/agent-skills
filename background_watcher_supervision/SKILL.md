# Background Watcher Supervision

## Build watchers as scripts, not scheduled agents

- Classify the trigger before building anything. A condition trigger, such as a new file, message, mail or changed state, gets a hook with a small polling script that spends no agent tokens while it watches and wakes an agent only when the condition actually fires. A time trigger, such as a reminder or a scheduled report, gets a cron.

- Never build a condition watcher as an interval agent cron at any cadence, including every 30 minutes. An agent run that usually finds nothing burns tokens on empty checks, and a longer interval only burns them more slowly.

- Dry run the script against the current source before enabling it, and prove it stays silent on everything already there and wakes once on a genuine new item, so the first real wakeup is a catch and not a backlog replay.

- Fire on a state transition, never on a persisting state. Fingerprint the condition that woke the agent, such as host unreachable plus watermark plus failing services, store that fingerprint with the wake time, and stay silent while the same fingerprint repeats. A condition that stays true for a day is one incident, not a wakeup on every poll.

- Back off while an incident persists and cap the wake budget. After the first wakeup, require a changed fingerprint, a recovery transition, or a long named interval before waking again, and audit the wake count per day against that budget. A watcher waking an agent hundreds of times in a day has failed even when every individual report was accurate and no user message was sent.

- Dry run the persistent failure case as well as the catch case. Simulate the source staying down, the host staying unreachable, and the service restart looping, and prove the script wakes once, suppresses the repeats, and wakes again only on recovery or a materially changed state before enabling it.

- Audit the existing watchers whenever you build a new one or the user states this rule, and convert every interval agent watcher the audit finds in the same pass instead of fixing only the one that was noticed.

## Watch a screen cheaply, and snooze your own driving

- Read text before pixels when watching a desktop. Window titles, process lists, settings and the accessibility tree usually answer the question for a few hundred tokens, and a full screenshot is for when looking is genuinely the job.

- When pixels are the signal, compare them locally on the host. A script captures a reduced frame, hashes it or diffs a thumbnail, masks the clock corner and cursor so they cannot trip it, and fires only when a real chunk of the screen changes. Send one readable capture on a genuine change, never a stream of frames and never a thumbnail too small to read.

- Keep a screen watcher armed by default and snooze it only while you are the one driving the desktop, for a named span of up to 30 minutes at a time, with automatic re-arming when the span ends. Your own clicks are not a change worth waking for, and an indefinite snooze is a watcher switched off under another name.

- Run each watchdog as a separate sub-task under one supervisor, with logs kept locally on the host so watching costs no agent tokens. Guard the supervisor itself, and when a death is proven and it is restored, report how long it was down from its heartbeat gap rather than only that it recovered.

## Detach the watcher from your session

- Start any watcher that must keep receiving after the conversation moves on as a detached local process or a login agent, never as a child of an agent session, a shell that a restart can cycle, or a background command tied to one turn.

- Name any restart path that stays unproven, such as reboot or host sleep, instead of calling the feed always on.

- Keep a parallel older route running until the new watcher has survived a restart and caught up, and retire the old route only on evidence from the new feed itself.

- Before the first launch of a replacement server, check its factory defaults for a public tunnel, proxy or listener and set exposure to none with authentication in place first. Verify again right after launch, because a default can open a public route before any password exists.

## Survive a machine replacement

- Keep the service definitions, the restore script and the watermark in persistent storage that survives a virtual machine replacement. Treat a systemd or launchd registration as a copy that a replacement can wipe, never as the only record of the service.

- Put the restore trigger outside the thing it restores, in a scheduled check or hook that itself survives replacement. A self-heal unit that the replacement deletes cannot reinstall itself.

- Add every new service to the restore list in the same turn it goes live, and remove it in the same turn the user orders it taken down, so a restore never resurrects a service that was stopped on purpose.

- After a restore, check for stale duplicate processes holding the watcher locks or ports before calling it healthy. Verify one owner, a current watermark and a fresh logged cycle.

## Prove liveness from the work, not the process list

- Give the watcher a heartbeat and a watermark that advance only when it has read its source, and judge health by their age against the source, because a live process can sit stuck behind its database.

- Check liveness with a lock file and a recorded process id that you verify belongs to the watcher, and never with a process search pattern that can match the checking command itself and report a dead loop as already running.

- Verify a fresh start or repair by its first logged cycle and a watermark current to the source, and treat an empty log after a claimed start as proof the start failed.

- Test the failure you claim to have fixed by stopping the watcher once and watching the supervisor restart it and close the gap, when stopping it cannot lose data.

## Verify a guard alarm and its fix in the live system

- Treat a guard down and restored pair as a claim, not a death. Before relaying that a watcher died, check process identity and start time plus the log for continuity, because the same process with an unbroken log means the guard cried wolf and no outage happened.

- Set a staleness threshold from the worst healthy cycle under real host load, never from an idle cycle, and keep it at about twice that worst cycle. Name the detection delay the wider threshold buys, so the tradeoff is chosen rather than discovered.

- Read the live guard file or config yourself after any threshold or repair change and confirm the exact value in place, then confirm the running guard reloads or restarts to pick it up and watch the next cycles stay quiet. A delegate report that a fix was applied and verified is a claim until that live read, and reporting it before the read is how a fix that never landed gets believed.

- Check the live value first when a false alarm repeats after a reported fix, before diagnosing the watcher again. A repeat of the same alarm shape usually means the change never landed or never took effect, not that the watcher found a new way to die.

## Repair locally, wake the agent rarely

- Put the frequent check and repair in a plain local script or hook that spends no agent tokens, covering dead process, stale heartbeat and watermark lagging the source beyond a named bound.

- Reserve agent wakeups for judgment, for reviving the local loop itself, and for telling the user about a break the local repair cannot fix, and state the wakeups per day a proposed cadence costs before setting it.

- Alert the user once when repair fails or the host is unreachable, with what is down, since when, what still covers them and what unblocks it, and do not repeat the alert on every cycle.

- Treat a known unfixable root cause as a circuit breaker. When repair cannot succeed until the host returns, a person acts, or a service recovers, stop agent wakeups for that incident, keep only the zero token poll and local repair attempts that can succeed, and wake once when the root cause clears or the coverage changes.

## Report coverage honestly

- Answer whether receiving works from a same day check of the database or source, the watermark and the last repair, and say plainly when the user asking is what caught an outage.

- Separate stored history from live receiving and from sending, and prove each direction on its own evidence before claiming the whole path works.

- Name the detection bound the supervision actually gives, such as repair within minutes and an agent alert within the hour, instead of promising instant notice.

## Alternatives for better results

- Prefer a source that pushes changes or exposes a change feed over polling, and keep the poll as the backstop that catches what the push missed.

- Keep the repair script beside the watcher it guards with one shared state file, so the two cannot drift into checking different watermarks.
