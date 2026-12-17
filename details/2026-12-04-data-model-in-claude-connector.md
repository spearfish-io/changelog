# Your data model in the Claude connector

Released 2026-12-04.

## What changed

- Claude and other AI apps connected through the Claude connector can now read your tenant's data model: an overview, entities and their attributes, search across the model, value sets and where they are used, your custom fields, your wording for terms (glossary), categories, and reference sets.
- They can also change the parts of the data model that belong to your tenant: create, replace or delete your own value sets; save or delete your wording for a term; create, rename, move or delete categories; and create, update or delete reference sets, including your own version of a shared reference set.
- The connector includes a guide that teaches the AI app how the data model fits together and in what order to work with it.

## How to use it

- Ask Claude (or another connected AI app) about your data model, or ask it to make a change.
- For a change, the app first shows a plan of exactly what will change. Nothing is written until you confirm it.

## What it guarantees

- Every change is planned first and runs only after you confirm it.
- A change based on an out-of-date view is refused rather than overwriting a change someone else made in the meantime.
- Values maintained by a published signal cannot be changed or deleted by hand; the refusal names the signal to change instead.
- A value set cannot be deleted while a custom field or an active or draft ruleset uses it; the refusal names each one that uses it.
- Deleting a category covers everything under it, and the plan shows it.
- Saving your wording for a term lists any other term that already uses the same words.
- Reading the data model needs data model read access; changing it needs a tenant administrator.

## Limits

- Reference set names must be lowercase words joined by hyphens, and a reference set holds at most 500 entries.
- Very large reads are trimmed to a usable size for the AI app.
