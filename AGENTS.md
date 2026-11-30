# Agent instructions

This repository is human-assisted software development (HASD): the agent skills that other repositories copy. See [README.md](README.md) for the layout.

## The zspace: this repository's description of itself

This repository describes itself in its zspace, `.zazzcat-com/zspace.json`, in the directory form: one document per file at `.zazzcat-com/parts/<area>/<id>.json` (the root area's files are directly in `parts/`). The areas are the root and `Agents`. The format is [the zspace metadata standard](https://zazzcat.com/pearls/zspace-metadata-standard.md); its section 6 says which kind of document to write for what, and sections 7 and 8 say when to use each and what to use instead. The skills in `Agents/Skills/` say how to write each kind, and `populate-dev` decides what an area needs.

- Read an area's documents before changing it. Update them in the same commit as what they describe, and delete one that stops applying.
- Wanted work is a `backlog` record in the area that will own it, and a question only the owner can answer is a `decisions` record with `status: open`.
- Actors are records of the root's `actor` document, and other documents refer to them (`.#actor/coding-agent`).
- Your own fields are `x-<id>-<name>`; nothing else outside the standard's names is allowed.

## The skills

The skills in `Agents/Skills/` and the rules in `Agents/Knowledge/` are the originals. Other repositories copy `Agents/Skills`, `Agents/Zspace` and, if they want it, `Agents/Examples` unchanged to `Meta/Agents/`, so change them here, never in a copy, and do not add a `Meta/Agents` copy to this repository. The skills name `Meta/Agents/...` paths, which are where they live in other repositories; here they are under `Agents/`.

`Agents/Zspace/` holds copies of the standard's schemas and its checker; the standard is the source, so change them there and copy them here. Every file in `Agents/Examples/` is fictional and says so; never document it as part of this repository.

## Checking

Before finishing, run the checker from the repository root, with the `jsonschema` package installed, on this repository's zspace and on the example:

```bash
python3 Agents/Zspace/check.py .zazzcat-com/zspace.json
python3 Agents/Zspace/check.py Agents/Examples/zspace.json
```

A valid zspace is well-formed, not true; read what you wrote against the sources.
