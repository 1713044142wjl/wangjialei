# Review report

## Scope and sources

- Selected passage: the first question and answer of `faq.md` on the `add-faq` branch — "Do I have to clone the repository or install Git to follow these guides?" — plus the new FAQ link in `README.md`.
- Product context: GitHub.com in a desktop browser on a personal GitHub Free account; the three tasks are documented in `quick-start.md` and `user-guide.md`.
- Verified sources (opened 24 December 2026): [About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories), [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories), [Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), [Creating new files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files), [Inviting collaborators to a personal repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository), [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes); course slides `07.github.pdf` (pp. 10–12, 20–31, 37) and `08.ai.pdf` (pp. 12, 15, 17–18, 25–28, 32).
- Borrowed content: the "no clone needed" question follows the course-rule example in `07.github.pdf` p. 12; the answer wording is mine, checked against the docs above and the project's own scope section.

## AI review and my decision

- Tool and date: WorkBuddy (Tencent Hunyuan Hy) chat, 24 December 2026. One bounded request: review only the selected passage for the reader and platform above, follow `AGENTS.md`, use only the supplied passage and source evidence, propose at most three small changes, keep exact UI labels and product facts unchanged, and return suggestions first without claiming tests passed.
- One real suggestion: "The answer gives a **Check** with evidence but never states the platform or account limits; add a short **Scope:** line so the FAQ satisfies the scope rule on `07.github.pdf` p. 10."
- Decision: **revise** (accepted with a small change). Reason: the suggestion is about completeness, not facts — the "no clone needed" claim was already supported by GitHub Docs "Creating new files" and "Quickstart for repositories". I added a **Scope:** line to all three answers (commit `268251fc9a` on `add-faq`) instead of changing only one answer, so the pattern stays consistent. No UI label, link, image path, or product fact was altered.
- The original and revised text are visible in the PR's *Files changed* and commit history; the suggestion and my reply are in the PR Conversation.

## Feedback and checks

- Session 7 PR: https://github.com/1713044142wjl/wangjialei/pull/1 — added `faq.md` and the README FAQ link through branch `add-faq`, reviewed and merged into `main` on 24 December 2026.
- Feedback: the PR has two specific comments. The first proposed the **Scope:** lines and was posted with the author account as a self-check; my response records the decision and the revision on the `add-faq` branch. The second is the classmate's comment described below. No new PR was needed.
- Classmate's comment: `jbzy2phgvp-bot` posted on the merged PR on 24 December 2026 (<https://github.com/1713044142wjl/wangjialei/pull/1#issuecomment-8032365503>), suggesting that the third FAQ answer add "or the content you wrote" because "the rendered README (large heading and bordered table)" describes one specific README layout. Decision: **accepted**. I replied on the PR and changed the sentence to "the content you wrote is rendered below the file list; its layout depends on your file (for example, a large heading and a bordered table)", so the heading and table are an example, not a requirement. No UI label, link, or product fact changed. The fix is the commit "Revise the third FAQ answer after classmate feedback and update the final evidence files" on `main`, because the PR was already merged when the comment arrived.
- Actual checks and results: **pass** — every relative link and anchor in `README.md`, `quick-start.md`, `user-guide.md`, `faq.md`, and `assets/README.md` resolves; all six images in `assets/` are referenced; all six GitHub Docs links above returned HTTP 200; the PR diff contains `faq.md` and the working relative README → FAQ link; after merge, `main` contains `faq.md` and the README opens it.
- After the peer-driven wording fix, the local link and anchor check was run again on `main`: every relative link, heading anchor, and image reference still resolves, and the README → FAQ link still opens `faq.md`.
- **Not tested** — a live browser walk-through of the three tasks with a second account (`08.ai.pdf` p. 21). This environment has API/curl access only, so UI labels and results were verified against GitHub Docs and the recorded drawings instead of a fresh product session.

## Limits

- A peer comment from a classmate's own account was received on PR #1 and answered; the PR is retained with that real feedback as required by `08.ai.pdf` p. 31. Because the comment arrived after the merge, the accepted wording fix is a commit on `main` rather than a commit in the PR's *Files changed*; the PR Conversation holds the comment and my reply. The classmate's account was not used to run the three tasks in a live browser (see **Not tested** above).
- No GitHub Actions run, Markdown lint, or repository-side link checker was executed; the link check was done locally by script. A green check could not prove that product instructions are correct (`07.github.pdf` p. 32).
- `assets/` contains simplified drawings of the interface, not official GitHub screenshots; no product behaviour is claimed from a drawing alone.
- Session 8 added no Issue, new PR, `SKILL.md`, style guide, or website deployment; the existing guides, FAQ, and links were checked and completed instead.
