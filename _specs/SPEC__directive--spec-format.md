# SPEC: Directive -- Software Specification Format

v1 | Jun 25 2026 - 08:20 PM (MDT)

Status: Active
Type: Directive
Created: Jun 25 2026
Spec-Version: 1

---

## Summary

This spec defines the document format for all software architecture and module specification files across the Flavio portfolio. It is the format standard for any `SPEC__` file that describes a system, module, or set of architectural decisions -- as opposed to directives, templates, or code specs, which follow `SPEC__directive--how-to-write-a-spec.md`.

The format is derived from two real-world standards: **Python PEP frontmatter** (colon-delimited key-value fields, no YAML fences, no blockquotes) and **Rust RFC section structure** (unnumbered H2 sections in a tested order). Google Design Doc contributes the explicit Goals / Non-Goals split. IETF RFC numbered sections are NOT adopted here -- numbering exists in RFCs for external citation by standards bodies; internal project specs have no such requirement.

## Why These Choices

- A. **PEP frontmatter** renders cleanly in any markdown viewer without renderer support. No triple-dash YAML fences, no blockquotes misused as info boxes, no invisible metadata. Plain text that any human or instance can read.
- B. **Rust RFC sections** are the only major spec format that is natively markdown. The section order (Summary -> Motivation -> Goals -> Non-Goals -> Design -> Drawbacks -> Alternatives -> Unresolved Questions) is proven: it front-loads what and why before how, and separates settled decisions from open ones.
- C. **No numbered H2 sections.** `## 1. Introduction` is an IETF-only convention for external citation. Descriptive section names (`## Design`, `## Goals`) are clearer and do not require maintenance when sections are reordered.
- D. **No blockquotes as preamble.** `>` is semantically for quoted content from another source. Using it as a styled info box is a misuse of the HTML element. Status and scope belong in the frontmatter fields.

## Frontmatter Fields

Place these fields immediately below the version stamp, before the first `---` divider. One field per line, no fences, no indentation.

**Required fields:**

```txt
**Status:** Draft | Active | Superseded | Deprecated
**Type:** Architecture Spec | Module Spec | Decision Record
**Created:** Mon DD YYYY
```

**Optional fields (add only when applicable):**

```txt
**Governs:** [what modules or specs this document is authoritative over]
**Replaces:** [filename of the spec this supersedes]
**See-Also:** [related spec filenames, comma-separated]
```

**Field definitions:**

- A. `Status` -- lifecycle state of the spec. `Draft` = in progress, not authoritative. `Active` = current source of truth. `Superseded` = replaced by another spec (point to it with `Replaces`). `Deprecated` = retired with no replacement.
- B. `Type` -- the category. `Architecture Spec` = system-wide decisions, topology, contracts. `Module Spec` = one module's design, contract, and acceptance criteria. `Decision Record` = a log of a discrete architectural decision with rationale.
- C. `Created` -- date the spec was first written, in `Mon DD YYYY` format. Never updates; the Change Log tracks revisions. The version number and edit timestamp live on line 3 (`vN | Mon DD YYYY - HH:MM AM/PM (TZ)`).
- D. `Governs` -- for architecture specs that are the source of truth for a set of modules (e.g. `All sol-bot modules and specs`).

## Section Structure

Sections are **unnumbered H2s** in the order below. Mark optional sections; omit rather than leaving them empty. All GC F markdown rules apply (no em dashes, no contractions, no 80-char line wrap, lettered dash lists with bold keyword per item).

### Required sections (every module and architecture spec)

```txt
## Summary
## Design
## Change Log
```

### Recommended sections (include when the content exists)

```txt
## Motivation
## Goals
## Non-Goals
## Decisions
## Unresolved Questions
```

### Optional sections (include only when applicable)

```txt
## Drawbacks
## Alternatives Considered
## Future Possibilities
```

**Section order** (skip any you omit -- do not reorder those you include):

- A. **Summary** -- one to three sentences. What this spec defines and why it exists. No design detail here.
- B. **Motivation** -- what problem this solves, what breaks without it, concrete examples. Optional if the Summary is self-explanatory.
- C. **Goals** -- lettered dash list of what this module or architecture achieves. Concrete and testable where possible.
- D. **Non-Goals** -- lettered dash list of what this spec explicitly does NOT cover. Each item should name the spec or module that owns the out-of-scope concern, if one exists.
- E. **Decisions** -- a locked-decisions table for authoritative, do-not-re-ask choices. Columns: `Decision`, `Value`. Use for architecture canonical specs. Optional in module specs.
- F. **Design** -- the meat. Subsections as needed (H3 or H4). Covers API contracts, data flow, storage, module topology, implementation rules. Code blocks and tables live here.
- G. **Drawbacks** -- honest trade-offs. Why someone might argue against this design. Optional; omit if there are no meaningful trade-offs worth recording.
- H. **Alternatives Considered** -- other designs evaluated and why they were not chosen. Optional.
- I. **Unresolved Questions** -- lettered dash list of open items. Questions that must be answered before the spec is `Active`, or known gaps to resolve later. This section makes `Draft` specs useful -- record what is not yet settled.
- J. **Future Possibilities** -- natural extensions once this is shipped. Ideas that widen scope beyond the current build; record here rather than expand the spec.
- K. **Change Log** -- a table with columns `Date`, `Version`, `Change`. One row per substantive revision.

## Normative Language

For module specs that describe system behavior, use RFC 2119 keywords in ALL CAPS for normative requirements:

- A. `MUST` / `MUST NOT` -- absolute requirements; a conformant implementation has no latitude.
- B. `SHOULD` / `SHOULD NOT` -- strong recommendations; deviation requires documented rationale.
- C. `MAY` -- optional behavior that is explicitly permitted.

Architecture specs (topology, decisions, contracts) may use these keywords but are not required to. Directive specs, decision records, and roadmap specs use plain prose.

When RFC 2119 keywords are in use, add this line at the top of the Design section:

```txt
The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119.
```

## Sample Skeleton

```txt
# SPEC: Module -- 300 state-machine (the one bot brain)

v1 | Jun 25 2026 - 09:00 AM (MDT)

**Status:** Draft
**Type:** Module Spec
**Created:** Jun 25 2026
**See-Also:** SPEC__sol-bot--architecture--000-canonical.md

---

## Summary

One to three sentences describing what this module does and why it exists.

## Goals

- A. **First goal** -- what it achieves.
- B. **Second goal** -- what it achieves.

## Non-Goals

- A. **No signing** -- signing lives in 500-custody.
- B. **No chain access** -- the executor port abstracts it.

## Design

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119.

### Contract

[TypeScript interface definitions or API surface.]

### Data Flow

[How data moves through this module.]

### Error Handling

[How this module signals failures.]

## Acceptance Criteria

- A. **AC1 -- description.** What a passing test looks like.
- B. **AC2 -- description.** What a passing test looks like.

## Unresolved Questions

- A. Should X be eager or lazy?
- B. Who owns Y when Z happens?

## Change Log

| Date | Version | Change |
|------|---------|--------|
| Jun 25 2026 | v1 | Initial spec. |
```

## Document Header Convention

Every spec file begins with exactly these three lines:

```txt
# SPEC: {Type} -- {Topic}

v{N} | {Mon DD YYYY} - {HH:MM AM/PM (TZ)}
```

- A. Line 1 is the H1 title. Uses `--` (two hyphens), never an em dash.
- B. Line 2 is blank.
- C. Line 3 is the version stamp. `v1`, `v2`, etc. followed by the date and time at last edit.
- D. The frontmatter fields follow immediately on line 4 and below.
- E. A `---` horizontal rule separates the frontmatter block from the first H2 section.

## What This Spec Does NOT Cover

- A. Directive specs (`SPEC__directive--*`) -- see `SPEC__directive--how-to-write-a-spec.md`.
- B. Template specs, code specs, watcher specs -- same.
- C. `DOC__` files -- see `SPEC__guideline--doc-writing.md`.
- D. FX file naming -- see `SPEC__directive--fx-naming.md`.

---

## Absorption Test

**Question:** What is the one major spec format that uses numbered H2 section headers, and what is the explicit reason it does so?

**Answer:** IETF RFC. The reason is external citation by standards bodies -- other documents reference RFC sections by number (e.g. "per RFC 9110 §5.2"). Internal project specs have no such requirement, so numbered sections are not adopted here.
