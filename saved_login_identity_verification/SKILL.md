# Saved Login Identity Verification

## Name the intended account first

- State the intended account holder and the exact username that account uses before opening the login page or asking the vault to fill anything.

- Treat the login host as a weak identifier when two accounts share it, because a vault matches saved entries by host and can serve the other account entry on the same host.

- Carry the intended username into the browser task as an explicit condition to check, not as background context the fill step can drop.

- When the user instruction names the service only by a pronoun or a bare phrase such as cancel it, do not open any service yet.

- State the service you understand, with the amount, account or membership that identifies it, and the action you will take, then wait for the user to confirm that service before opening its login page or starting its sign in.

- When two or more services were discussed recently and the pronoun could point at more than one, name each candidate and ask which one the user means instead of picking the most recent one.

- Treat a confirmation that names the service as the intended account for the rest of the check, and carry it into the browser task as an explicit condition.

- Do not treat speed or a short instruction as permission to skip the confirmation, because opening the wrong account burns the login wait and can start the wrong cancellation.

## Check what is actually saved first

- Check the saved login list for the login domain before promising a sign in or starting a fill, using `the saved-login list` when the list in context does not settle it, and match the masked username against the intended account.

- Treat a memory note, an old working note or the user believing a login is saved as a lead to check, never as proof that the intended entry exists.

- Stop before any fill attempt when the only saved entry for that domain belongs to another account or no entry exists, because retrying the fill cannot steer the vault to an entry it does not hold.

- Go straight to the working routes in that case, the user signing in through browser takeover or saving the intended login through a secure entry card, and say which route you recommend and why.

- Try an alternate password manager only when there is evidence it holds the intended entry for that site, such as the user confirming it or its approval prompt naming that entry, because an unproven alternate route can fill the same wrong account again.

- Warn the user before they save a login for a domain that already holds another account entry, and check whether saving replaces that entry, because displacing the other account login breaks its later sign ins until it is saved again.

## Verify the filled field before submit

- Read the username field after the vault fills it and compare it character for character with the intended username before any submit.

- Stop without submitting when the filled username differs in any character, and say plainly that the vault served the wrong account entry for that host.

- Never submit a mismatched username to test whether it works, because a wrong account submit burns one of the limited attempts before a lockout and can lock the wrong account.

- Apply the same check in reverse on the other account login page, because the collision runs both ways when the host is shared.

## Recover from a wrong fill

- Clear the filled fields and stop automated fill attempts after the second wrong fill on the same host, then offer browser takeover or a secure entry card instead of a third route that fills the same way.

- Verify the saved list again after any repair so the next sign in starts from the checked inventory rather than a note about it.

- Count a rejected login as a burned attempt, stop well before the lockout threshold the service states, and report how many attempts remain as unknown when the service does not state it.

- Refuse any request to hand over the other account credentials as a workaround, and offer the takeover or secure entry route instead.

## Confirm the signed in account

- Confirm the signed in identity from the account page itself after a successful login, such as the account holder name or account number the page shows, before reading balances or payment status.

- Report which account was verified and which username was checked, without repeating any password.

- Record the shared host collision for that site pair in the working notes as a lead for the next login, and still check the saved list then, because the note records the trap and not which entry the vault holds now.

## Alternatives for better results

- Open the login through the service's own app or a page unique to that account when one exists, because a unique host removes the shared host match that caused the wrong fill.
