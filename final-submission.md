# Final submission record — individual documentation project

**Repository:** <https://github.com/1713044142wjl/wangjialei> (public, default branch `main`)
**Product and platform:** GitHub on the web, in a desktop browser
**Reader:** New documentation writers writing project documentation on GitHub for the first time
**Tasks:** create a private repository (core task), add `README.md` in the web editor, invite a reviewer as a collaborator
**Retained Session 7 PR:** <https://github.com/1713044142wjl/wangjialei/pull/1> (`add-faq` → `main`, merged)
**Submitted before Session 9**, as required by `08.ai.pdf` p. 31, `07.github.pdf` p. 38, `04.toolbox.pdf` p. 33, and `05.open-source.pdf` p. 30.

## Final package checklist

The list below is the "final repository" list on `08.ai.pdf` p. 29. Every item is on `main` and opens from the README.

| Required item | File | Status |
|---|---|---|
| Product, reader, navigation, sources | [`README.md`](README.md) | Present; two-sentence reference note at the end |
| One core task | [`quick-start.md`](quick-start.md) | Present; prerequisites first, numbered steps, result check |
| 1–2 other related tasks | [`user-guide.md`](user-guide.md) | Present; Task A and Task B |
| 2–3 verified FAQ answers | [`faq.md`](faq.md) | Present; three answers with **Action**, **Check**, **Scope** |
| Short AI editing instructions | [`AGENTS.md`](AGENTS.md) | Present; includes pass / fail / not-tested criteria |
| Decisions, evidence, checks, limits | [`review-report.md`](review-report.md) | Present; one bounded review and a **revise** decision |
| Useful images, if needed | [`assets/`](assets/README.md) | Present; six annotated drawings with an index and alt text |
| Earlier GitHub tutorial, retained | [`practice/README.md`](practice/README.md) | Present |

Earlier graded coursework is also kept here, outside the final package: the Session 3 documentation-edit package [`practice/style-edit/`](practice/style-edit/style-guide.md) (`style-guide.md`, `before.md`, `after.md`, `review.md`). Slide 29 says no style guide is *compulsory* for Session 8; this package belongs to Session 3 and does not replace any item above.

## Final checks actually performed

- **Reader route:** start at `README.md` → open `quick-start.md`, `user-guide.md`, and `faq.md`; each guide has prerequisites, numbered steps, and a result check.
- **Links and anchors:** every relative link, heading anchor, and image reference in the Markdown files resolves; all six images in `assets/` are referenced with `assets/...` relative paths and alt text.
- **Sources:** the GitHub Docs links used by the guides, FAQ, and review report were opened and returned HTTP 200 (Creating a new repository, Quickstart for repositories, About repositories, Creating new files, Inviting collaborators to a personal repository, About READMEs, Hello World, Creating an account on GitHub).
- **Version history:** four sequential project commits plus the Session 7 branch/PR/merge, the Session 8 commits, the Session 3 / final-record commits, and one post-merge revision for the classmate's comment; the Session 6 saved revision ("Revise quick-start after testing against GitHub…") has a visible diff recorded in `README.md`.
- **PR review:** PR #1 contains the FAQ and its README link, a specific comment, an author response, a revision commit adding **Scope:** lines, and a merge into `main`; the FAQ is readable on `main`. A classmate's own account (`jbzy2phgvp-bot`) later left a second specific comment on the merged PR (<https://github.com/1713044142wjl/wangjialei/pull/1#issuecomment-8032365503>); I replied, accepted the suggestion, and revised the third FAQ answer on `main`. The PR and its real peer feedback are retained.
- **Public access:** the repository is public, so the URL can be shared with a classmate or the teacher for reader feedback (`07.github.pdf` p. 8).

Checked evidence and limits are kept in [`review-report.md`](review-report.md); the AI editing boundaries are in [`AGENTS.md`](AGENTS.md).

## What remains a limit, not a passed check

- **Revision after merge.** The classmate's comment arrived after PR #1 was merged, so the accepted wording fix is a commit on `main` instead of a commit in the PR's *Files changed*. The PR Conversation keeps the comment and my reply; the commit history keeps the fix.
- **Live browser task test with a second account.** Product labels and results were verified against GitHub Docs and the annotated drawings; a fresh signed-out/second-account walk-through of all three tasks was **not tested** in this API-only environment. `08.ai.pdf` p. 21 accepts "not tested" with the exact reason recorded.
- `assets/` holds simplified drawings of the interface, not official GitHub screenshots; no product behaviour is claimed from a drawing alone.

## Session 9: present and reflect

`04.toolbox.pdf` p. 33, `05.open-source.pdf` p. 30, and `07.github.pdf` p. 38 reserve Session 9 for individual presentations and reflection; no extra file or deployment is required. Points to present from this repository:

1. The reader and the three-task loop: an empty private repository → its first README → a second person who can read it.
2. The method borrowed from GitHub Docs Hello World: prerequisites before steps and a visible result at the end (`05.open-source.pdf` p. 11).
3. One saved revision and one reviewed PR: what changed, why, what the diff shows, and the post-merge revision prompted by a real classmate comment.
4. One check that passed (links, anchors, and source URLs) and one check that was not tested (a live second-account task test), with the reason.
5. One AI suggestion that was revised rather than accepted as-is: the **Scope:** lines in `faq.md`, recorded in `review-report.md`.
