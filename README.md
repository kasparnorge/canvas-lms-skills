# Canvas LMS skills

Agent skills for building pages in [Canvas LMS](https://www.instructure.com/canvas). They work in Claude Code, in claude.ai and in other agents that read `SKILL.md` files.

## canvas-html

[`skills/canvas-html/SKILL.md`](skills/canvas-html/SKILL.md) is about what Canvas does to the HTML of a page, and how to meet WCAG 2.1 AA within that:

- **The sanitizer:** the official allowlist of tags, attributes and CSS, and what Canvas strips without saying so (`font-weight`, `letter-spacing`, `box-shadow`, `box-sizing`, `tabindex` and more), with what to use instead.
- **Dark mode in the Canvas apps:** which colours Canvas switches and which it leaves alone, and the three kinds of element that stay readable in both modes.
- **The Canvas Student app:** no jQuery UI, so tabs, drag-to-sort and popups stop working, and what to do about it.
- **`<details>`, tables and icons:** what survives the rich-text editor, and which icons work without an icon font.
- **Accessibility:** each WCAG 2.1 AA criterion that page content can pass or fail, what it means inside Canvas's limits, and a checklist.

It has no design recipes on purpose. It says what works in Canvas, not how a page should look.

The facts marked "verified" were tested on Nord University's Canvas, on the dates given in the file. Canvas changes, and other institutions may differ: if something no longer holds, please open an issue with what you tested and where.

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add kasparnorge/canvas-lms-skills
/plugin install canvas-lms@canvas-lms-skills
```

The skill is then called `canvas-lms:canvas-html`, and Claude uses it by itself when you work on Canvas HTML.

**claude.ai:** download [`canvas-html.zip`](https://github.com/kasparnorge/canvas-lms-skills/releases/latest/download/canvas-html.zip) from the latest release, or make it yourself from the `skills` folder (`zip -r canvas-html.zip canvas-html`), and upload it under your skills settings. The zip holds the folder `canvas-html` with `SKILL.md` inside.

**Other agents, or one project only:** copy the folder `skills/canvas-html` into the project's `.claude/skills/` (or your agent's skills folder).

## Related

- [Canvas Designer](https://learnsmith.eu/designer/) builds Canvas pages from blocks that follow these rules, in light and dark mode and in the Student app.
- The [Canvas Designer app kit](https://learnsmith.eu/designer/app-kit-en.html) is one theme file that makes Canvas's tabs, sorting and popups work in the Canvas apps.

## Licence

[CC BY-SA 4.0](LICENSE). Copyright © 2025–2026 Kaspar Bredahl Rasmussen. You may share and adapt the skill, also commercially, if you credit the author and share your changes under the same licence.
