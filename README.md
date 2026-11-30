# human-assisted-software-development
A methodology for software development in an age where AI has taken the driver's seat, and humans have become the tour guides

## Layout

```
.zazzcat-com/              what this repository records about itself: its zspace, in the directory form
AGENTS.md                  instructions for agents working in this repository
Agents/
  Skills/                  agent skills: one per kind of document an agent writes into a zspace
                           (the diagrams, the behavior views, actors and knowledge), and populate-dev,
                           which decides what an area needs
  Knowledge/               the rules for writing knowledge: one owner per fact, evidence or a label,
                           work ends by being deleted
  Zspace/                  copies of the standard's schemas and of its checker
  Examples/                a fictional zspace with a document of every kind the skills write
```

The format the skills write is defined by [the zspace metadata standard](https://zazzcat.com/pearls/zspace-metadata-standard.md). [`Agents/Skills/`](Agents/Skills/README.md), [`Agents/Knowledge/`](Agents/Knowledge/README.md) and [`Agents/Zspace/`](Agents/Zspace/README.md) each have a `README.md` saying what is in them and how to use them.

The zspace-explorer, the page that shows a zspace, lives in its own repository.
