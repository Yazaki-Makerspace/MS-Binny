# Ask Binny

Animated Binny, the Yazaki Makerspace mascot, for the Makerspace SharePoint site.
He bobs, blinks, taps his boots and talks while tips type out. Click him (or **Ask Binny**) to open the
Binny agent, which answers questions from the Makerspace pages and work instructions.

- `index.html` is one self-contained file. Embed it in a SharePoint **Embed** web part:
  `<iframe src="https://yazaki-makerspace.github.io/MS-Binny/" width="100%" height="460" style="border:0"></iframe>`
- `?agent=<url>` overrides where the button goes.
- The background is transparent, so it sits on the section color.

## Questions and answers (2026-12-17)

Click Binny to see common questions. Binny answers on the page. No AI, no sign-in and no license.

- The questions and answers are in `build/answers.json`. After a change, run `python3 build/build_binny.py`, then upload `index.html`.
- `q` = question, `a` = answer lines, `l` and `u` = button text and link, `k` = search words, `s` = words that put this answer first.
- Write answers in STE. Keep each answer short enough to show its button without a scroll.
- Binny closes after 2 minutes with no activity (shared consoles).
- When a class, a rule or a form link changes, update the answer.
- The version before this change is in `_backup-2026-12-17/`.
