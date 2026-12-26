# What was done to make these games load faster

Produced by Jack Orville Rose Jr

Every page in this repo was loaded and timed. The slow ones were profiled, and the slowest start-up steps were rewritten. The numbered lists below say what was changed in each one. Levels, rules, sounds and pictures are meant to be the same as before.

**How it was timed.** The original page and the patched page were opened one after the other in Chrome with an empty profile, over a stand-in for GitHub Pages held to 100 Mbit a second and 30 ms, on a slow two-core computer with no graphics card. "Ready" is when the first screen is up and answers. Each figure is one visit, and two visits to the same page can differ by a tenth, so a small change either way means nothing. That computer cannot show what is gained from more processor cores or from a graphics driver that builds shaders side by side.

**Later visits.** What a game has downloaded is kept on the computer, so it starts without asking the site for each file again, and it also starts without a connection. A new publish clears it.

**If you build a game again** from its source folder, run `node speed/repatch.mjs ../JORJ1989F13/games/the-game` from the JORJ1989F10 repo afterwards. It puts the three.js patches back.

| Game | Ready before | Ready now | Changes |
|---|---:|---:|---:|
| Neon Borough: After Dark | 3.1 s | 2.5 s | 14 |

## Neon Borough: After Dark
`games/neon-borough-4k/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 16 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
6. 30 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 73 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 2 typeface files are fetched with the page, so words do not appear late.
9. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
10. Its libraries were shipped with every comment and space. They are now squeezed, which saves 13 KB of download.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. 2 PNG pictures are packed tighter with not one pixel changed, which saves 50 KB.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.
