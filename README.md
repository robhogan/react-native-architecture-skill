# react-native-architecture skill

An agent skill describing the core architecture of [React Native](https://github.com/react/react-native) and the design principles behind it: the bridgeless runtime and its threads, the event loop, Fabric's immutable shadow trees and commits, mounting and view flattening, events, TurboModules and codegen, components and props, layout and text, animation, web APIs, DevTools, the public API, build and distribution, the Android and Apple platform layers, testing, and how changes are flagged, rolled out and removed.

It is written as the starting point for designing, reviewing or debugging changes to React Native core. It was built from the code, the commit history, pull request reviews, RFCs and the project's own docs, and every claim is pinned to a public commit of `react/react-native` (see the provenance note at the top of `SKILL.md`). When the code and the skill disagree, the code wins.

## Install

The repository root is the skill. Clone it into your agent's skills directory, e.g. for Claude Code:

```sh
git clone https://github.com/robhogan/react-native-architecture-skill.git ~/.claude/skills/react-native-architecture
```

## Layout

- `SKILL.md` — the problem shape, the architecture, twelve principles, the direction of travel, a design checklist, anti-patterns and the table of active seams.
- `references/` — one deep dive per subsystem (runtime, event loop, Fabric, mounting, events, native modules, codegen, components, layout and text, animation, web APIs, DevTools, public API, build, Android, Apple, testing, change management), plus `evolution.md`, the record of why the architecture is shaped this way.
