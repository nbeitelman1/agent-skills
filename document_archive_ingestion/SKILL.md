# Document Archive Ingestion

## Census the source before seeding

- Count every file in the source by type before ingestion starts, covering each mailbox, drive, folder pile and export product in scope, so the final tally has a denominator to be checked against.

- Name what a narrow sweep leaves out, such as one attachment type, document files only, or native files flattened to text, and never let a partial sweep be described later as the whole history.

- Dedupe by content hash before ingestion and keep the ledger, so duplicates removed, files seeded and files indexed stay three separate counts.

## Prove every format can get through the door

- Test one real file of each format in the census through the full pipeline before the bulk seed, covering office documents, spreadsheets, presentations, images and native cloud formats, because an archive that cannot parse a format fails those files silently at scale.

- Check that a converter service is the full build with its parsers present and answering, not a slim image that starts healthy and rejects the documents it exists to convert.

- Pin the converter and parser versions that passed the per format proof, and repeat that proof through the exact document endpoint the archive calls after any version or image change, because a service answering a health check can still have dropped the endpoint the pipeline posts to.

- Read the failure queue and the intake folder after the seed, grouped by cause, and report files that never entered beside files indexed, since seeded is not indexed and queued is not done.

## Verify the drain, not the queue

- Judge progress by the indexed count climbing and sampled documents opening with extracted text, and treat queue depth, task counts and a converter log claiming every file converted as activity only.

- Record the indexed count before a bulk drain or a repair restart, check it again within minutes of the start, and check it again mid run, so the first verification is never the scheduled report at the end.

- Call the run failed or stuck in that same check when the indexed count has not moved, then repair or surface it then instead of letting it run to the reporting stage.

- Schedule one dated verification that reports the final landed count against the census, finished or stalled, and keep it until the failure queue is empty or every remainder is explained by type.

- Reconcile the closing tally in one place, covering census, duplicates, indexed, failed by cause and intentionally excluded, and carry any unexplained remainder as an open item with an owner.

## Organize without touching the documents

- Keep originals unmodified and put explanation in the archive note or tag fields, or in a Markdown index beside each folder, never inserted into the documents themselves unless the user asks for that.

- Give each document a real title from its content and date rather than an export filename, and add provenance covering where it came from, its original path and when it was pulled.

- Classify by correspondent and document type with rules seeded for the large senders first, and report naming, notes and sorting as separate states from indexing, because searchable is not the same as organized.

- Route bulk collection through the cheapest door that covers it, such as a full export read locally, before spending a metered connector quota that a priority watch shares.

## Alternatives for better results

- Take a provider full export when the user wants all of history, and ingest the document portions while keeping the rest as untouched archive files until they ask for more.

- Sample search results for known documents after the drain, because a count can climb while extraction quality quietly fails on the files that matter.
