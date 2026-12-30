# Media Wall

**Catch the logo that's too close to the edge before three metres of vinyl get printed.**

Design an event press wall, see it on a 3D stage, and export print-ready files, in one place.

<a href="https://saravana.dznrfolio.in/demos/media-wall/"><img src="https://saravana.dznrfolio.in/github-profile/media-wall.gif" alt="Media Wall" width="100%"></a>

**[Try the live demo →](https://saravana.dznrfolio.in/demos/media-wall/)**

## The problem

Press walls bounce between design, the print vendor and the stage team, and mistakes only show up once the wall is printed and standing. By then, fixing it means reprinting.

## What it does

- Pick a wall size and lay out the grid
- Place repeating and centre logos
- Preview the wall on a 3D stage, with lighting and camera views, the way the press will see it
- Export print-ready CMYK files for the vendor

## The value

One person can take a wall from layout to print file without a round trip, and everyone sees the real result before anything is printed.

## How I built it

I design the way I'd brief a team, then let AI do the typing.

1. **Direction first.** Built for real Zoho ERP event walls: the sizes, logo rules and print constraints came from live events.
2. **Procedural passes.** Grid and logo layout first, then the 3D stage and lighting, then print export. Each pass is checked in the browser before the next one starts. No one-shot mega prompts.
3. **Decisions saved, not re-explained.** Every choice I approve goes into a saved decisions file and a reusable skill, so the next session starts from them instead of re-deciding. Fewer wasted tokens, and the design direction holds from the first pass to the last.
4. **Verified by running it.** Each pass is checked in the browser on a real wall size, and the export is opened and checked before it is called done.

---

<sub>Designed and built by [Saravanakumar](https://github.com/saravanakumar-ux) and [Deepika](https://github.com/deepika20400-arch), with AI as a building partner. MIT licensed.</sub>
