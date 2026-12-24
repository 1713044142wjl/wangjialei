# Review of the documentation edit

## Scope

- **Assignment:** Session 3 homework, "A documentation edit" (`03standards-writing-style.pdf`, slides 32–34): use 150–250 words from the Chapter 2 guide, create six style rules with a before/after example, revise the guide and record at least six changes, add one peer comment and one result check.
- **Input passage:** [`before.md`](before.md), "Selected passage" = 205 words from the Chapter 2 one-page guide exercise (`02.fundamentals.pdf`, slides 19–20). The draft is kept unchanged; the revised text is in [`after.md`](after.md).
- **Rules used:** the six rules in [`style-guide.md`](style-guide.md), from the class six-rule style guide (slide 18) and the reusable task structure (slide 25).
- **Product context:** GitHub.com in a desktop browser, English interface, personal GitHub Free account.
- **Date and tool:** 24 December 2026; WorkBuddy (Tencent Hunyuan Hy) assisted with drafting and checking the wording. Exact UI labels and product facts were checked against [Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories), and [Creating new files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files).

## Six explained changes

| # | Rule | What changed | Why |
|---|---|---|---|
| 1 | 1 — State the starting point | Replaced "It is super easy … basically anybody can get a repository going" with a **Goal / Platform / Reader** block and a **Before you start** section that names the signed-in account, verified email, and desktop browser. | The original hid who the guide is for and what must already be true. |
| 2 | 2 — Begin steps with a verb | Rewrote "The user should proceed to open the + menu, and then the New repository item can be selected" as "1. Open the **+** menu … and select **New repository**", and did the same for the other four actions. | Passive wording and "can be selected" forced the reader to decode the action. |
| 3 | 3 — Keep key terms consistent | Removed "intro file" and "overview document"; the revision uses `README.md` for the filename and "the README file" for the object. | Three nouns for one file confuse a reader and a translator. |
| 4 | 4 — Put conditions first | Moved Prerequisites to **Before you start**, first sentence "If you do not have an account, create one and verify your email first"; deleted "Open the repository if you have access." | Conditions now come before the actions they control. |
| 5 | 5 — Use numbered steps | Turned the "and then / After that" paragraph into five numbered steps, one action each, and moved "if something does not work, ask somebody" into a three-row **If it fails** list. | Readers can track position and recover from a specific problem. |
| 6 | 6 — Name the result check | Replaced "Check it afterwards" with **Check the result**: "You should see the **Private** badge next to `docs-practice` and the contents of `README.md` displayed below the file list." | Success is now an observable screen state. |
| 7 | Fact check (outside the six rules) | Removed "the file can be saved with Publish README" and the "previewing … should be carried out" sentence; the revision ends with **Create repository** and a result check. | **Publish README** is not a control in GitHub's web editor (slide 30 uses it as the AI-hallucination example); commits are saved with **Commit changes…**. |

## One peer comment and the response

> **Peer comment (silent peer review, slide 21 format):** "At step 4, I need to know whether **Add README** should be on or off, because the project's quick-start.md leaves it off."

**Response:** added the **Scope note** to `after.md`, explaining that this Chapter 2 practice guide turns **Add README** on, while [`quick-start.md`](../../quick-start.md) deliberately leaves it off for a different task. No product fact or UI label was changed.

*Honest note:* this Session 3 package was written before a classmate's account was available, so the comment above is a second-reader check recorded by the author, not a classmate's own comment. The real peer feedback for this project is on the Session 7 PR (<https://github.com/1713044142wjl/wangjialei/pull/1>): `jbzy2phgvp-bot` left a specific comment and the author replied, accepted it, and revised `faq.md`; see [`review-report.md`](../../review-report.md).

## One result check

Starting from the revised guide, a reader should see the **Private** badge and the README contents on the repository's **Code** page. Evidence: [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories) states that the contents of the README file are automatically shown on the front page of the repository, and [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) explains that front-page behaviour. **Checked:** every relative link and anchor in the four submission files resolves, and the three GitHub Docs URLs above returned HTTP 200. **Not tested:** a live browser walk-through of the five steps with a second account; this environment has API/curl access only, so the labels come from the verified docs instead of a fresh product session.

## Verification and AI disclosure

- AI assistance: WorkBuddy (Tencent Hunyuan Hy) drafted the style rules, the revision, and this record; the author accepted each change after checking it against the six rules and the sources above. No full chat transcript is included.
- Product facts, exact UI labels, links, and file paths were preserved or verified; no new product behaviour was invented.
- Verification performed: word count of the selected passage (205), link/anchor check on all four files, HTTP check of the external docs links, and a rule-by-rule comparison of `before.md` with `after.md`.
- Limits: no live browser task test with a second account, no automated Markdown lint, and the peer comment in this package is a second-reader self-check (the real classmate comment is on PR #1). These are recorded as limits, not as passing checks.

## Submission files

| File | Content |
|---|---|
| [`style-guide.md`](style-guide.md) | Six rules, each with a before/after example and a reason |
| [`before.md`](before.md) | Unchanged 205-word Chapter 2 draft |
| [`after.md`](after.md) | Revised guide with prerequisites, five numbered steps, result check, and recovery steps |
| [`review.md`](review.md) | This record: seven explained changes, one peer comment, one result check, verification, and AI disclosure |

The four files are kept together under `practice/style-edit/` as one package, which is the local-folder/ZIP submission allowed on slide 33. They are earlier coursework, not an extra Session 8 deliverable; the Session 8 increment remains `AGENTS.md` and [`review-report.md`](../../review-report.md).
