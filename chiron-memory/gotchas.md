# gotcha

A non-obvious pitfall or trap, learned the hard way.

## The repo folder contains a `burrito-cronometro` symlink that points back to the same fold…

What: The repo folder contains a `burrito-cronometro` symlink that points back to the same folder, plus untracked AGENTS.md, CLAUDE.md and empty-template `chiron-memory/`. · Why: Looks accidental; noise when running git status. · Where: repo root · Learned: Don't treat the symlink as a separate project or directory to work in. <!-- id: 2026-11-28T03:43:11.189Z-0 -->

## Chiron has two duplicate empty projects linked to this repo: 'burrito' (id b90ef817-473c-…

What: Chiron has two duplicate empty projects linked to this repo: 'burrito' (id b90ef817-473c-4284-b8a1-6062e0d3fbde) and 'Burrito cronometro' (id 3fe37107-b46c-4365-a71a-64a056c36219), both with no work orders or milestones. · Why: Unclear which is canonical; user must choose before creating the work order (publishing to Chiron is outward-facing). · Learned: Ask the user which project to use before creating work orders; create as draft with no assignee and do not send to execution unless asked. <!-- id: 2026-11-28T03:43:11.189Z-2 -->

## The clock's fixed-width digit cells must be wider than the widest digit of its font

What: `.digito` in app/globals.css has a fixed width (0.86em) so the running clock doesn't jitter; with Orbitron 700 the widest digit measures 0.834em, so a narrower cell makes neighbouring digits overlap. · Why: the cell width is tied to the clock font's glyph metrics, not a free design value. · Where: app/globals.css `.digito`, font loaded in app/layout.tsx · Learned: when changing the clock font or weight, measure the digits (canvas `measureText` with the computed font) and resize `.digito`/`.coma`.
