# Quest — unslop pass (mockups only)

Before: screenshots of the real web build (390 px phone width).
After: `after.html`, rendered to `after-*.png`. Nothing in `lib/` has changed yet.

Method: [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (@heydamir), CC BY 4.0.

## Verdict

Light slop. Quest already has a clear identity (terminal, amber on night blue, `$` headers),
so this is a polish pass. Palette, type, layout and section order stay.

## Audit

| Sign | Where |
| --- | --- |
| Emoji as section icons (🌅 💻 🌙 📌) | habit sections on home |
| Icons in their own colours (red, blue, teal, green, purple) | habit rows, 90-day focus |
| Accent used everywhere: every `+xp` in amber | habit rows |
| Off-palette colours: purple bar, GitHub-green heatmap | stats |
| Greeting headline "good afternoon" | home header |
| A `//` quote on every card, with trailing periods | home, stats |
| Bold headings and names; hierarchy from weight | everywhere |
| Muted text #5C6577 at 3.1:1 contrast | subtitles, legends, locked items |
| Four equal stat cards; "level" repeated on three screens | stats |
| 126 px achievement cards holding two lines | profile |
| Truncated labels ("Creativity…", "attach exist…"), doubled "+ + habit" | stats, home |
| Mixed completion markers (check circle, flag, `[✓]`) | profile vs home |

## Direction

- **Product.** A personal habit tracker that turns daily routines into XP, streaks and a 90-day focus, for one person.
- **Character.** Exact, nocturnal, quietly rewarding.
- **World.** A terminal session late at night: amber phosphor on dark glass, a log you append to every day.
- **Moments.** Today's progress line on home; the contributions heatmap in an amber ramp on stats.
- **Signature.** The `[ ]` → `[✓]` bracket checkbox, used for every completion (habits and achievements).

## Passes

1. **Spacing.** 4 px grid; one row height per list; 12 px between cards, 20 px inside.
2. **Color.** Same night-blue surfaces; hairlines at 8 %; three text roles (#E7ECF5 / #A3ABBC / #7A8296 at 4.8:1).
   Amber only for: done items, the selected day, progress, the primary button and one key figure.
   Heatmap and bars use an amber ramp instead of green and purple.
3. **Icons.** Emoji gone; one line-icon set at 16 px in the muted colour.
4. **Copy.** "sat 19 dec" instead of a greeting; one quote per screen, no trailing periods;
   "+ habit", "reuse existing"; "1 of 14 done today" spelled out instead of "1/14".
5. **Type.** Regular weight, hierarchy from size and colour; tabular figures.
6. **Layout.** Section order kept. Stats: three compact numbers in one strip (level lives on profile).
   Profile: achievements as a compact list with progress (1/10, 0/7) instead of tall cards.
7. **Details.** Radii 12 (cards) / 8 (controls) / 6 (tabs); the selected day and period tab use a soft amber fill with a hairline.
8. **Visuals.** No images needed; the heatmap is the moment.
9. **Motion.** Not shown in static mockups; suggestion: only a short fade when a box flips to `[✓]`.
