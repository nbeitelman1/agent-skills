# Live Browser Session Recovery

## Recognize the jam early

- Treat a verification challenge as a jam after the second failed attempt on the same door.

- Stop looping observe, cooldown and login steps once the pattern is clear.

- Judge a running browser task by elapsed time against its normal duration and by outcome movement, never by the task still existing. A sign in that normally lands in about two minutes is stuck, not steady, at ten minutes with no code, page change or other outcome, so inspect the live window yourself before answering any status ask about it.

- Name the loop from what the window actually shows, such as cycling between a login form and a missing parameters error, and steer or switch doors in that same turn. Never report steady state from elapsed time alone and make the user ask whether it should take that long.

- Check which sign in doors the account actually has before spending attempts. A federated only account, such as one created through a Google button with no password login, will loop forever on an email and password form, so use the federated button on the page that carries the full parameters and type nothing into the password form.

- Treat a custom scheme redirect the browser silently swallows as a dead door after one clear proof. Switch to a real desktop browser or another route where the failed redirect stays visible instead of retrying the same browser, and verify a staged tab by its actual title and address before telling the user it is the sign in they need, because a consent window from another app can sit in front looking like the task.

## Restart intermittent identity prompts before escalating

- Restart the attempt with a fresh session and run the same authorized step again when an identity prompt is known to be intermittent, such as a phone approval prompt on a cloud notebook drive mount. Try up to about three fresh attempts before parking the run on the user.

- Escalate to the user only after those restarts all hit the same prompt, or when the site states a lock, attempt limit or other hard stop. Report how many restarts were tried and what each one showed.

- Keep a prompt number tied to the live page that issued it. Relay it only while that page still shows it, name how long it has been waiting, and withdraw an earlier number explicitly when a newer prompt replaces it.

- Never ask the user to tap a number from an earlier message without first checking that the live page still shows that same number. A stale number cannot approve the current challenge.

## Use saved credential fill before asking the user

- Check saved logins, the password manager and the browser saved password fill before telling the user a password is theirs alone to enter. A stored credential the browser or manager fills itself never passes its value through you, and asking for repeated manual entries when that lane exists makes the user bail out work you could clear.

- Verify the saved entry matches the intended account and service before any fill or submit, especially when two accounts share one login host.

- Separate a password fill from the steps that stay with the user. A password manager master unlock and a two factor step are theirs by design, so stop and name the exact one when it appears instead of treating the whole challenge as manual.

- Prove the fill on the exact challenge page that blocks the work. A step up password page inside a signed in session may accept a saved fill even when a code box on another challenge does not.

- Stage the work before clearing a short lived verification window, so the window is spent on the work itself. Queue the largest or most valuable items first, start them in rapid succession, checkpoint partial progress, and verify items actually growing or landing rather than counting starts.

## Click consent screens in flows you are running

- Treat an OAuth consent or Allow screen, an account chooser and an unverified app Advanced continue step as your clicks in a setup flow you are running for the user. Click through them in the same run and never park the flow at a consent screen waiting for the user to notice it.

- Keep the boundaries that stay with the user separate from consent. Password entry through the secure or saved lane, payment approval, a password manager master unlock or two factor step, and a legal attestation or signature are theirs, so name that exact one step when it appears, stage it front and visible, and resume the moment it is done instead of treating the whole flow as theirs.

- Verify the grant persisted before reporting authorization done. A success banner is a claim, so prove it from the token or config landing where the flow needs it, or from the downstream step actually working, and click through again when the first success did not stick.

## Create a new account without looping the card

- Name the exact user step before starting a registration the user authorized, including whether a password is generated inside the secure flow, whether the user must set it, and whether activation or search privileges can lag after signup. Authorization to create an account is not proof the secure route will complete without them.

- Present a secure entry card once for that account. When the user says the card will not work, repeats the instruction to make the account, or asks for the website, stop re-presenting the same card and arguing the mechanics. Give the direct registration link, the exact account type and fields to choose, and what to tell you when it is done, then resume from their confirmation.

- Keep the work moving while activation lags. Run the account free alternative, such as a public archive or a second source, prepare the searches the new account will run, and send any support message the user approves, instead of parking the whole task on privileges that may take days.

- List every portal that needs its own new account in one place with its state, so separate cards and logins do not arrive as unrelated surprises. Reuse a login the user just created only where that same account actually applies, and verify it on the next portal before claiming the search resumed.

## Prove authenticator automation on the exact challenge

- Check what the credential route can actually supply before promising automation. A vault that never reveals a stored value cannot be read back to compute a one time code, and a password manager fill that works on a sign in form may not fill a later step up code box.

- Test the authenticator route on the exact challenge type that blocks the work. A fresh full sign in and a step up challenge inside an already signed in session are different doors, and success or failure at one does not prove the other.

- Enumerate the options the challenge page actually offers before entering anything. Record whether an authenticator option appears at all, because enrolling an authenticator does not make every challenge offer it.

- Treat a warm signed in session as the working route when a fresh full sign in leaves one whose later mounts or steps complete with ordinary consent clicks. Batch related runs into that session instead of opening fresh sessions that invite new challenges.

- State approval limits exactly as observed, such as a per use approval with no always allow option. Do not promise unattended sign in while each use still needs the user to approve it.

## Use a fresh verification code

- Fetch the newest verification code immediately before you enter it, and check the time it was sent.

- Use only the newest code, and discard an older code once a newer one arrives.

- Do not spend a login attempt on an expired code, because a stale code burns the attempt and can close the session.

- When the only code you can find is expired, trigger one resend and wait for the new code.

## Report at once with a plan

- Report the jam immediately while the browser window is still open, leading with the plan to open another door.

## Switch doors in order

- Try the user's own trusted device browser first for bank sites that block cloud sessions.

- For banks that offer a choice, choose email delivery for a verification code when offered, text only when email is not offered, and never app push approval.

## Verify and close honestly

- Confirm success from the live account itself, and say plainly when no door opened.

## Alternatives for better results

- Do not re-probe a channel already proven absent on the current platform. Record the proof, use the channels that exist, and reopen the absent one only when the provider announces it.
