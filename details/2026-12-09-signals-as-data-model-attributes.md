# Signals as attributes of your data model

Released 2026-12-09.

## What changed

- Every signal now names the data-model entity it describes, such as an interaction, a customer or an agent on a call. When it is published, the signal becomes a custom attribute of that entity in your data model.
- The signal form replaces the category and path builder with an **Attribute of** choice: a **Domain** picker narrows the list and an **Entity** picker chooses one. The list shows the entities that accept custom attributes, under the names your organization uses for them. An entity that stands for more than one role, such as a party to an interaction, appears once per role (for example customer and agent), so picking one says whose attribute it is.
- A new **Classification** answer type has the AI select exactly one option from a list of values you provide.
- On a new signal, the attribute ID is generated from its name as you type, and the storage path for its values is composed from the domain, entity and attribute.
- The signals list now shows **Attribute of**, **Answer**, **Version**, **Hits (30d)** and **Confidence** columns, adds an **Entity** filter, and wraps long descriptions to three lines (hover for the full text). The storage path is a column hidden by default; turn it on from **View**.

## How to use it

1. Go to **Signals** and choose **Add signal**.
2. Name the signal and, under **Attribute of**, pick the entity it describes. It defaults to **Interaction**.
3. Under the expected answer, choose **Classification** when the answer must be one of a fixed set, and list the options the AI selects from.
4. The generated ID and storage path can be overridden in **Expert settings** if you need to.

## What it guarantees

- Existing signals keep working unchanged: a signal that names no entity counts as an attribute of an interaction.
- A saved signal keeps its storage path even if you move it to another entity, so its values continue in the same series.
- A target entity that does not exist, or a role-based entity saved without a role, is refused.

## Limits

- The domain is only a filter for the entity list; it is not saved with the signal.
- The **Entity** filter on the signals list appears only when your signals describe more than one entity.
