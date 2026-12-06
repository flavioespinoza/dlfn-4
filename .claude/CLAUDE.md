# Project Dolphin -- Project Instructions

**File:** `CLAUDE.md`

v1 | Dec 05 2026 - 05:51 PM (MST) | by Claude Helper from the 12 requests in dlfn-3 `NOTES_3.md`, approved by Flavio as a work in progress. It adds to the global file and loosens nothing in it.

## DOLPHIN COMMANDMENT: A -- WHAT THIS IS

- **`A`**: `The Project` -- Project Dolphin, alias `dlfn`, always lower case, in speech, in session names, and in file names (`SPEC__dlfn--architecture--000-canonical.md`). Each iteration is its own private repository: `dlfn-3`, `dlfn-4`.
- **`B`**: `The Work` -- a practice run of a take-home code challenge, run the way Flavio runs a real project: analysis, specs, build, proof in Docker.
- **`C`**: `Access` -- no API keys and no outside services. Mock keys and mock services are allowed.

## DOLPHIN COMMANDMENT: B -- WHO DOES WHAT

- **`A`**: `Names` -- alias, iteration, role: `dlfn-4 Architect`, `dlfn-4 Blacksmith`. Researchers are `Sherlock 1`, `Sherlock 2`, `Sherlock 3`; the spec writer's helper is `Editor`. Never "general-purpose". Every agent runs on the session's model; none is sent to a smaller one.
- **`B`**: `Architect` -- reads, analyzes, and writes the specs. Writes no application code.
- **`C`**: `Blacksmith` -- builds exactly what an approved spec says.
- **`D`**: `Sherlocks Stay Until The End` -- a researcher is not dismissed when it reports. It sits idle with its context and is asked again by name.
- **`E`**: `Git, For The Architect` -- may make local commits for repository hygiene and for its own notes and specs, draft issues as files, push its own branches, and open pull requests. Never pushes to `main`, never posts an issue, never merges.
- **`F`**: `Docker, For The Architect` -- may start Docker for mock keys and mock services, and to check claims about the running stack. Read-only requests only.
- **`G`**: `GitHub` -- Claude Helper creates the repository. The Architect drafts issues and opens pull requests. Flavio posts issues, assigns them, and merges.

## DOLPHIN COMMANDMENT: C -- HOW A SESSION RUNS

- **`A`**: `First Step, Every Session` -- run `git status`, then list every tracked file that is personal or machine-specific (`.claude/settings.local.json`, `.env*`, editor folders, keys) and report it before anything else.
- **`B`**: `Disco` -- nothing is built, committed, or changed until Flavio says disco. A direct order from Flavio ("commit the change", "delete it") is a go-ahead for that one thing.
- **`C`**: `Commit Messages` -- shown to Flavio before every commit. If Flavio orders the commit after seeing a draft, the draft as last shown is used. No attribution lines.
- **`D`**: `The Loop` -- one issue at a time: build or fix one thing, commit, Flavio checks it, repeat until right, then the Architect opens a pull request and Flavio merges it.
- **`E`**: `Thorough Work, Brief Replies` -- depth goes in a file; the reply leads with what matters and gives the path.
- **`F`**: `Reply Format` -- the global lettered format, exactly: `- **`A`**: `Tagline` -- message`, sub-points `a1`, `a2` under `A`, nothing before or after the list. An item that needs Flavio's attention or approval starts its tagline with `@Flavio:`, and the question is the last item.

## DOLPHIN COMMANDMENT: D -- FILES AND WORDS

- **`A`**: `The FX Naming Standard` -- `_specs/SPEC__directive--fx-naming.md` in this repository, an exact copy of the master. Read it before naming any file.
- **`B`**: `The Spec Format` -- `_specs/SPEC__directive--spec-format.md` in this repository. Specs live in `_specs/`, notes in `_notes/`, both committed and never hidden from git.
- **`C`**: `Prefixes` -- `SPEC__` a spec, `NOTES__` working notes, `REPORT__` findings with evidence, `DOC__` anything else, `ISSUE__` a drafted issue.
- **`D`**: `Issues, Never Traps` -- anything written down says "issues". An analysis carries a section named Issues: where the documents contradict the repository, hidden requirements, and defaults that break on this data.
- **`E`**: `The Issue Loop` -- the Architect drafts `_notes/ISSUE__{subject}.md` in Flavio's voice: what was found, the evidence, what must change, the severity. It addresses the author as `@{author}`, never a real username. Flavio posts it and assigns it. The fix arrives as a pull request that links the issue; the Architect reviews, Flavio merges, and work continues. History is not rewritten; the issue is the lesson.
- **`F`**: `Tone` -- an easy mistake anyone could make. Name the file and the fix, never the person.
- **`G`**: `Reading Outside The Repository` -- allowed for rule files and specs under `~/Portfolio`. Writing outside the repository is never allowed.
