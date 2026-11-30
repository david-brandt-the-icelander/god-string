# Agent instructions

god-string is a recreation of the god-string used in iPulse: *The Great String War*, a series of articles about
GString, in `articles/the-great-string-war/`, and a speculative reconstruction of GString's headers, in `src/gstring/`.
`README.md` is the page a person reads first.

- **The articles are working copies.** The published parts are in the icelander.net repository, under
  `articles/the_great_string_war/`, and have been edited there since they were copied; see the open decision
  `working-copies` in `.zazzcat-com/parts/articles/the-great-string-war/decisions.json` before changing a part.
- **The headers are a reconstruction, and say so.** Every header opens by saying it is speculative, and marks what is
  memory and what is invented. Keep it that way: do not present an invented name or rule as the original. They
  declare an interface and implement none of it, in the C++98 and Win32 style of 1999.
- **Check the headers** after changing them, from the repository root, as C++98 and as C++17, with GCC and with Clang:

  ```bash
  echo '#include "gstring/all.hpp"' | g++ -x c++ -std=c++98 -DGSTRING_SYNTAX_CHECK -Wall -Wextra -pedantic -Isrc -fsyntax-only -
  ```

## The zspace: this repository's description of itself

This repository describes itself in its zspace, `.zazzcat-com/zspace.json`, in the directory form: one document per file
at `.zazzcat-com/parts/<area>/<id>.json` (the root area's files are directly in `parts/`). The areas are the root,
`src`, `src/gstring`, `articles` and `articles/the-great-string-war`. The format is
[the zspace metadata standard](https://zazzcat.com/pearls/zspace-metadata-standard.md); its section 6 says which kind
of document to write for what. The skills in `Meta/Agents/Skills/` say how to write each kind, and `populate-dev`
decides what an area needs. Today the areas have:

- Component diagrams for the root and `src/gstring`, and a class diagram for `src/gstring`. No state or deployment
  diagram: the headers implement nothing and nothing here is built or deployed.
- The reader's journey through the series, a user journey in `articles/the-great-string-war`. The headers get no use
  cases, because they declare behavior and implement none of it.
- Knowledge documents (requirements, decisions, glossary, limitations, references, verification) in the area that owns
  them, and a `pipeline` document in the root for the check step in `.zazzle/zizd/`, which runs the headers' check and
  the zspace checker. Wanted work is a `backlog` record in the area that will own it, and a question only the owner can answer is a
  `decisions` record with `status: open`; the articles' open questions for their author are in
  `.zazzcat-com/parts/articles/the-great-string-war/decisions.json`.
- Actors are records of the root's `actor` document (`.zazzcat-com/parts/actor.json`), and other documents refer to
  them (`.#actor/reader`).
- Your own fields are `x-<id>-<name>`; nothing else outside the standard's names is allowed.

Read an area's documents before changing it. Update them in the same commit as the code or text they describe, and
delete one that stops applying. Before finishing, run the checker from the repository root, with the `jsonschema`
package installed:

```bash
python3 Meta/Agents/Zspace/check.py .zazzcat-com/zspace.json
```

A valid zspace is well-formed, not true; read what you wrote against the sources.

The skills, the knowledge rules and the checker come from
<https://github.com/david-brandt-the-icelander/human-assisted-software-development> (`Agents/Skills`,
`Agents/Knowledge` and `Agents/Zspace`). Change them there and copy them here unchanged, so there is one version.
