# OMP skills

Specialist agent cards, append-only specialist corpora, and the skills this
repo authors. This checkout stays the single source of truth; the skill is
exposed user-globally by symlink:

```sh
~/.agents/skills/shokunin -> <this repo>/.omp/skills/shokunin
```

`~/.agents/skills` is OMP's user-global skill source, so `/skill:shokunin`
loads from any directory. Editing the skill here propagates everywhere through
the link; moving or renaming this checkout breaks it. Shokunin lanes are not
symlinked: each lives in its own repo under the fleet root, and promoting a
trained lane into OMP (`~/.omp/agent/agents/`) is operator-owned.
