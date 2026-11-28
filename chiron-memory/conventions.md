# convention

A rule the codebase follows — naming, patterns, and where things live.

## The neon HUD restyle must preserve all existing behavior: copy/texts, timing, the 15,00 s…

What: The neon HUD restyle must preserve all existing behavior: copy/texts, timing, the 15,00 s target, sounds, controls, plus reduced-motion and accessibility support. · Why: Look-only change; gameplay and a11y must not regress. · Where: app/globals.css, app/layout.tsx, app/Juego.tsx · Learned: Replace emoji with CSS/SVG effects and icons rather than removing functionality. <!-- id: 2026-11-28T03:43:11.189Z-4 -->
