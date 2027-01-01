# Voice Transcript Intake

## Start and deduplicate

- Start intake as soon as a recording or transcript arrives under a standing automatic-processing instruction. Do not ask the user to say the word or otherwise reauthorize a run they already ordered.

- Retry a stalled stage yourself through the established route before reporting it blocked. Report a blocker only with the stage that stalled, what you already retried and the one step that needs the user.

- Hash or otherwise fingerprint each arrival and check it against recordings already processed before transcribing, filing or extracting actions. Treat a byte-identical or clearly re-uploaded recording as a duplicate.

- Label a duplicate as a duplicate and keep it recoverable. Do not create a second summary, calendar event or action list from it.

## Preflight the run environment

- Before a long run or a model test, verify in one pass that the allocated hardware meets the tier floor, the installed package versions match the lock or last known good run, the config files the pipeline needs are present, and no shared library is pulled in two directions by different engines. Record what was actually allocated and installed.

- Align any drift to the lock during preflight instead of discovering it layer by layer hours into the run. Backport a one-off notebook fix into the permanent source the same day, or flag it as still owed, so the next fresh runtime does not repeat it.

- When the hardware is below the tier floor, do not run that tier as a test and do not let it degrade silently. Requeue for qualifying hardware, drop to a tier that fits under its own name, or run only for a usable transcript with the degradation named before the run starts.

- Check session and accelerator capacity before launching a second run beside one already going. Sequence the runs by the priority the user set instead of parking a task in a queue until it times out without running.

- Profile what a billed session actually spends its time on before blaming the transcription engine or sizing capacity from the total. Separate provisioning and model downloads, transcription, diarization, speaker matching, transfers and any serial network lookup, because a lookup step can dominate the session while the engines run many times faster than realtime, and an unmatched speaker stretch is not automatically a music candidate.

## Report each stage as it runs

- Report the stage and its estimated time remaining at the start of each stage and whenever the estimate moves materially. Name the recording, the stage, the elapsed time and what the run is waiting on, sorted by whose move it is.

- Separate setup and tooling time from transcription time in every progress report. Never describe setup movement, a notebook cell advancing or a window opening as transcription underway until audio is actually being transcribed.

- Volunteer the next update time before the user has to ask for status. Treat a user status or ETA chase as a missed report and answer it with the stage evidence, not a reassurance.

- State an estimate as an estimate with its basis, such as audio length and the last comparable run. Say the estimate is unknown when no stage evidence supports one instead of inventing a finish time.

## Run the chain hands off

- Design every file handling step so it needs no approval card from the user. Prove each operation class on the real route before calling the chain hands off, because creates and uploads can pass while a rename or update cards through every channel.

- Delete a cosmetic step that cards instead of asking the user to approve it repeatedly. Keep stable source file names, and put the content title in the filed note and the recording registry where it belongs.

- Keep real safety gates in place. Zero cards covers pipeline file handling only, and sending in the user's name or spending still needs their word.

- Answer any status ask from live stage evidence with the recording, stage, elapsed time, percent complete, estimated time remaining and what is queued behind it. A claim that work moved recently is not a status.

- Keep a stage timeline per recording with start, finish and elapsed time for each stage, so a status answer never has to be reconstructed from logs.

- Run a silence watchdog with a heartbeat of at most 5 minutes and a trip at 15 minutes of no stage progress. On a trip, repair or restart the stalled stage yourself first, then report the cause, what you already did and what prevents a repeat.

- Audit the failsafe mechanism itself before trusting it. A one shot re-wake latch, one re-wake per recording ever with no alert when it fails, never counts as a watchdog, however it is labeled in the runbook.

- Make the stall check persistent. Check every recording on every poll, re-wake any recording whose heartbeat is older than the trip with no landed transcript, escalate a second stall on the same recording to the user within the hour, and clear a recording only when its transcript has actually landed and been verified.

- Canary test the watchdog in both directions after building or changing it. A live run with a fresh heartbeat must be ignored, and a synthetic stalled recording must produce exactly one re-wake, then an escalation on a second stall, then clear when its transcript lands.

- Separate a dead heartbeat writer from a dead runner on a trip. Check whether the run itself is alive and progressing before starting a competing run, and restart only the heartbeat loop when the runner is healthy.

- Treat a hands off test as a test of the watchdog, not as permission to look away. Observe without stepping in while the chain is healthy, intervene yourself the moment a trip fires, and never let the user asking about a recording be the first alarm that it died.

- Make filing idempotent. Key the registry and the filed note to the source recording identity and hash, so a rerun updates the same note and index entry instead of creating duplicates.

- Verify the clock anchor before filing. Check the recording start from the source filename or metadata against the registry entry and the first and last line stamps, and flag a mismatch instead of filing shifted timestamps.

## Hold a personal span the user names

- Resolve which recording a hold order means from timing before acting on it. Compare the message time with each candidate recording end time and pipeline state, because a tape that stopped a minute before the message is a prime referent even when an earlier tape is the newest one filed.

- Hold the named span on every plausible candidate when the referent stays ambiguous, and never transcribe a held span to resolve the ambiguity. Retain every candidate audio in full so either window can run later on the user word.

- Treat a rapid reversal or an unsure answer as no decision. Keep every candidate held, put no clock on the question, and restore or transcribe a held span only on a clear later instruction naming that recording.

- Scope a hold to the recording and span it names and record that scope plus its basis on the registry entry. Do not generalize one tape hold to the next tape on your own, and do not report a mechanism for a hold you have not checked against the registry and timing.

- Remove an already transcribed held span from every written copy, covering the raw transcript, the summary, the index, daily logs, exported transcript sets and any voice clips cut from that span, then mark the registry do not restore so no later run re-transcribes it. Verify each destination, leave the original audio alone unless the user orders it deleted, and say plainly that the audio is retained.

## Apply vocabulary hints without rewriting the raw transcript

- Prime the listening pass with the vocabulary block that matches the recording topic when the user has supplied vocabulary hints. Do not force every block onto every recording, and keep a personal glossary separate from a work glossary.

- Sweep the full hints document again while writing the summary, checking for terms, names and phrases the listening pass may have missed or garbled. The summary sweep is a second chance to catch a miss, not a reason to constrain the first pass to one block.

- Flag a likely vocabulary miss in the summary with the heard form and the hinted form. Never patch a hinted term into the raw transcript, because the raw record stays what the engine heard.

## Verify coverage before filing

- Read the audio duration from media metadata or transcript timestamps. Never estimate duration from compressed file size.

- Check the first and last transcript timestamps against the audio duration and account for every chunk. Name any gap, truncated ending or disputed boundary instead of calling the transcript complete.

- Keep uncertain speaker labels unnamed and identify both speakers in overlapping speech where the audio supports it. Do not assign a name from a voice match alone when the match is weak or the speaker was not identified in the recording.

- Keep line-level timestamps exact to the line rather than splitting one segment across lines with a shared stamp. Flag any line whose exact stamp the route cannot support instead of presenting a segment stamp as line exact.

- Preserve the raw transcript untouched apart from removing a span the user ordered held. Put corrections, identifications and interpretation in the summary beside it, and credit the user when an identification came from them.

- Render line timestamps in the filed note as real clock times (MM/DD/YYYY hh:mm:ss AM/PM), using the recording start parsed from the original recorder filename at arrival and kept with the recording registry entry, plus the line offset. The Drive outputs keep their offset stamps for audio scrolling. In the summary, cite clock times for the moments that matter (medication taken, leaving or arriving, a conversation start and end) and state durations the tape supports, such as how long a conversation ran or how long the user was out.

## Identify speakers before finalizing

- Run a speaker identification round before calling a transcript final whenever a voice is unmatched or only weakly matched. Present each unmatched voice with your inference and the evidence for it, and ask the user who is speaking.

- Deliver clips for the user to judge as direct attachments in the chat where they will answer, each labeled beside the text it tests, and keep a drive copy as archive backup rather than the listening route, because a link sheet can open for you and still fail to play for them.

- Switch the whole packet to the other delivery route after the first clip fails to play for the user, instead of asking them to retry link by link, and use the route that last played for them first on the next packet.

- Build or update a voice profile only from a speaker the user confirmed. Never enroll a voice the user said not to profile, a stranger, or a speaker they marked unimportant, and record that exclusion with the recording.

- Carry a correction through every affected line and profile in the same turn. A speaker who changes partway through a label, such as a whisper at the start and a walk in at the end, gets split rather than renamed whole.

- Render the user-facing transcript with confirmed speaker names everywhere, including overlap annotations. Use an honest placeholder such as Unidentified for a voice with no confirmed name, and leave generic speaker labels only in the untouched machine record.

## File and extract commitments

- File the raw transcript and its summary together under a content-based title, add the index entry and place the summary where its topic belongs. Verify each destination holds the file before reporting it filed.

- Write the summary in depth at the top of the note, covering what was decided, what was meant between the lines and the action items, with every inference marked as inference rather than stated as fact.

- Keep song identification out of the default pipeline and out of any billed session. The transcript and note file complete without it, and the pass runs only when the user asks for the songs on a recording, after landing and off the billed clock, with candidates deduplicated and lookups timed out so a slow service cannot hold the note. Name the song where the route identifies it, and flag an unidentified stretch plainly instead of guessing.

- Extract only commitments, decisions and dates the recording actually states. Separate a discussed possibility from a decision and leave background conversation out of the action list.

- Check the calendar for an existing matching event before adding one. Put a known date with an unknown or unverified time on as an all-day event marked unverified, then refine it when the time is confirmed.

- Never calendar a date guessed from garbled or ambiguous audio. Flag that date for confirmation instead, and treat a later edit that only clarifies the event purpose as no confirmation of its date.

- Run the full completion check before reporting done. Confirm the transcript, speaker identification round, raw filing, summary, title, index entry, topical placement and every extracted commitment each landed, and name anything parked or blocked.

## Report timing and coverage

- Report audio duration and wall-clock processing time as separate figures in the same message. State the upload-to-transcript total, the setup time and the transcription time when those stages are known.

- State the transcript coverage beside the timing, including the last timestamp reached and the chunk count. A short processing total must never read as the length of the recording.

- Lead with what landed and what is still open. Keep the report to the filed title, the coverage, the timing split and any commitment or blocker that needs the user.

## Report model tests in plain English

- Lead a model test or leaderboard report with whether the work is improving or losing, then show what is winning and losing head to head and against where testing started. Keep the current production system named as the champion until a challenger beats it on a checked sample.

- Explain every metric in plain words the first time it appears, with no unexplained acronyms. Say what a difference score counts, such as how many of every 100 words differ from the reference transcript, and say plainly that different is not the same as wrong when the reference itself can err.

- Explain timing terms by what they do for the user, such as knowing when each word was spoken so clock times and speaker labels land on the right person. Give the measured figure after the plain meaning, not instead of it.

- Say for each model what job it is testing in plain English, such as writing the words, splitting the speakers, or timing the words. State what looks better, what looks worse, and what has not actually been tested yet.

- Separate a quality loss from a failure to start, install or finish. Name what is causing each loss or non-start, what adaptation is being tried for that model, and the plan and order of the next tests.

- Adapt the setup per model when a challenger needs special coding, isolation or a different dependency route, and report that adaptation as part of the test. Do not declare a winner from agreement with the reference alone when a hand checked sample against the real audio is still owed.

- Count a listening packet as handed over only when its clips and grading text are in the chat, not when the clips are built in a folder, and give the handoff its own stage and estimate separate from the build.

- Bypass a dragging link pasting or link verification step by attaching the clip files directly, rather than holding a built packet while its links are chased.

## Alternatives for better results

- Re-transcribe only the missing or disputed span when coverage fails at one boundary. Keep the verified remainder and its filing intact.

- Ask the user to confirm a garbled date after filing everything else. One narrow question beats holding the whole intake.
