# document_intake_protocol_v010

**id:** `document_intake_protocol_v010`
**version:** `v0.1.0`
**status:** `STABLE-DRAFT`
**type:** `protocol`
**branch:** `cross_cutting`
**domain:** `[repository_governance, intake, corpus_growth, glossary, cards, atlas, policy]`
**revision_note:** `v0.1.0 — minimal protocol for ingesting a document into the repository without losing layer discipline`

---

## I. Purpose

This protocol defines how a new document is to be ingested into the repository.

Its purpose is to ensure that document intake does not collapse into:
- raw storage,
- uncontrolled summary,
- silent canonicalization,
- or layer confusion.

The protocol exists to turn a source document into disciplined repository growth.

---

## II. Intake outputs

A document intake may produce one or more of the following:

- atlas update
- glossary additions
- new term candidates
- new or revised concept cards
- policy warnings
- bibliography additions
- formalization targets
- unresolved tension notes

Not every document should produce all of these.

---

## III. Intake questions

For each incoming document, ask:

1. What is the document mainly about?
2. Which zone or zones does it belong to?
3. What layer does it mainly affect?
   - Core
   - Bridge
   - Shell
   - Gate
   - Meta
4. Does it introduce new terms?
5. Does it sharpen existing terms?
6. Does it require new anti-confusion rules?
7. Does it support an existing card?
8. Does it require a new card?
9. Does it imply a policy change?
10. Does it define a possible formalization target?
11. Does it introduce an unresolved tension?

---

## IV. Required intake distinctions

During intake, explicitly distinguish:

- source content vs repository interpretation
- glossary term vs concept card
- concept card vs policy
- atlas mapping vs doctrine content
- promising idea vs canonical repository claim
- heuristic analogy vs formalization candidate

---

## V. Minimal intake decision classes

Each extracted item should be classified as one of:

- KEEP_AS_SOURCE_REFERENCE
- EXTRACT_TO_GLOSSARY
- EXTRACT_TO_TERM_CANDIDATE
- EXTRACT_TO_CARD
- EXTRACT_TO_ATLAS
- EXTRACT_TO_POLICY_WARNING
- EXTRACT_TO_BIBLIOGRAPHY
- MARK_AS_OPEN_PROBLEM
- DEFER

---

## VI. Intake workflow

### Step 1. Register the document
Record basic identity:
- title
- source type
- date if known
- relevance
- provisional zone assignment

### Step 2. Read for structural claims
Identify:
- central thesis
- main distinctions
- key terms
- possible bridges
- explicit or implicit failure modes

### Step 3. Check layer placement
Determine whether the document primarily contributes to:
- Core
- Bridge
- Shell
- Gate
- Meta

### Step 4. Extract terminology
List:
- new terms
- overloaded terms
- anti-confusion risks
- candidate glossary additions

### Step 5. Extract card candidates
Ask:
- is there a load-bearing concept here?
- is there a new card identity?
- is this only a refinement of an existing card?

### Step 6. Extract governance impact
Ask:
- does this require a new policy note?
- does this require a scope warning?
- does this change admission discipline?

### Step 7. Extract formalization impact
Ask:
- is there a strict formalization target here?
- is this only heuristic?
- does it belong to plain Agda, Cubical Agda, or not yet formalizable?

### Step 8. Record unresolved tensions
Capture:
- underdetermined notions
- ambiguous bridges
- overloaded vocabulary
- premature formalization risks

---

## VII. Promotion rules

A document mention should not automatically become:
- a canonical term,
- a card,
- an atlas node,
- or a formalization target.

Promotion requires explicit judgment.

Default principle:

> mention is not admission

---

## VIII. Minimal intake record template

Use the following structure when processing a document:

### Document
- title:
- source:
- provisional zone:
- primary layer:
- status:

### Extracted terms
- ...
- ...

### Candidate cards
- ...
- ...

### Policy / anti-confusion issues
- ...
- ...

### Formalization relevance
- ...
- ...

### Open tensions
- ...
- ...

### Recommended actions
- ...
- ...

---

## IX. Fail-closed rule

If it is unclear whether an extracted idea is:
- glossary material,
- card material,
- policy material,
- or merely heuristic,

do not promote it automatically.

Ambiguity blocks silent canonicalization.

---

## X. Repository role

This protocol should be used:
- before creating new cards from source material,
- before promoting terminology into glossary infrastructure,
- before using a document as justification for formalization direction.

It should not be skipped merely because a document looks promising.