# GitHub in the Browser — A Starter Guide for New Documentation Writers

This repository is my individual project for the course. It is a short, browser-only guide that takes a new documentation writer from a verified GitHub account to a private repository that contains a README and has a reviewer invited to it.

## 1. Project proposal

| Item | Choice |
|---|---|
| **Product** | GitHub |
| **Platform** | Web (github.com in a desktop browser) |
| **Target reader** | New documentation writers — students who are writing project documentation on GitHub for the first time and have never used Git from the command line |
| **Core task** | Create a private repository |
| **Related tasks** | Add a README file in the browser; invite a reviewer as a collaborator |
| **Guides** | [`quick-start.md`](quick-start.md) (core task) and [`user-guide.md`](user-guide.md) (two related tasks) |

### Target reader

New documentation writers who need to publish a small piece of internal documentation on GitHub this term. They have a GitHub account (or can create one with the practice tutorial in [`practice/README.md`](practice/README.md)), they work in a desktop browser, and they do not want to install Git or a code editor first. They use a personal account on the free plan, so every instruction has to work with the features that plan already includes.

### Tasks

1. **Create a private repository (core task).** Start signed in to a verified account and finish on the empty repository's *Quick setup* page with the **Private** badge visible. → [`quick-start.md`](quick-start.md)
2. **Add a README file in the browser.** Create `README.md` in GitHub's web editor, write a short project description in Markdown, preview it, and commit it with a meaningful message. → [`user-guide.md`](user-guide.md#task-a-add-a-readmemd-in-the-browser)
3. **Invite a reviewer as a collaborator.** A private repository cannot be opened from a shared link, so invite one classmate to the repository so they can read the README and give feedback. → [`user-guide.md`](user-guide.md#task-b-invite-a-reviewer-to-your-private-repository)

The three tasks are related on purpose: Task 1 creates the empty private repository, Task 2 gives it its first document, and Task 3 lets a second person see that document. Together they cover the smallest complete documentation loop on GitHub.

### Why I chose GitHub on the web

I chose GitHub on the web because the target reader has to use GitHub anyway, and the browser interface covers the whole documentation loop — create a repository, write a README, and invite a reviewer — without installing Git or a code editor. Private repositories and collaborator invitations are included in the free plan, so all three tasks can be completed and checked with the features already available in my own account. The steps also stay close to the live product, which makes every instruction easy to verify against the interface.

### Scope

**In scope**

- One personal GitHub account on the free plan, used in a desktop browser (Chrome, Edge, Firefox, or Safari).
- Creating one private repository named `docs-starter` with no files in it.
- Creating and committing `README.md` in GitHub's web editor.
- Inviting one collaborator to a private repository.
- Checking each task on its result screen, including the first and the last action.

**Out of scope**

- Git command line, GitHub Desktop, GitHub CLI, and code editors such as VS Code.
- Organizations, teams, branches, pull requests, forks, and issues.
- GitHub Pages, websites, and deployment.
- General writing style or a full Markdown reference beyond the small template used in Task A.
- Repository settings other than visibility and collaborators.

## 2. Document plan

| File | What it contains | When it is used |
|---|---|---|
| [`README.md`](README.md) | Proposal, scope, document plan, links, tool choice, reference note | Start of the project |
| [`quick-start.md`](quick-start.md) | The core task only: create a private repository | Session 5 homework |
| [`user-guide.md`](user-guide.md) | Two related tasks beyond the quick start: add a README, invite a reviewer | Session 6 homework |
| [`assets/`](assets/README.md) | Annotated drawings used by the guides, with an index in `assets/README.md` | Session 6 homework |
| [`practice/README.md`](practice/README.md) | The earlier GitHub tutorial: register and log in to a GitHub account | Earlier practice, kept under `practice/` |
| [`faq.md`](faq.md) | 2–3 verified short answers; opened from the README | Session 7 homework |
| [`AGENTS.md`](AGENTS.md) | Short instructions for constrained AI editing | Session 8 homework |
| [`review-report.md`](review-report.md) | Evidence, decisions, checks, and limits for one AI review | Session 8 homework |
| [`final-submission.md`](final-submission.md) | Final package checklist, checks, limits, and Session 9 notes | Final submission before Session 9 |
| [`practice/style-edit/`](practice/style-edit/style-guide.md) | The Session 3 documentation-edit package: six rules, `before.md`, `after.md`, `review.md` | Earlier graded coursework |

### How every task guide is built

Each task in the two guides follows the same order, so a reader can scan it:

1. **Task** — one sentence on what the reader will have when the task is finished.
2. **Prerequisites** — account requirements first, then anything the task depends on.
3. **Steps** — numbered actions that use the labels shown in the GitHub web interface.
4. **Result** — what the screen should show, and how to check that the task worked.
5. **If something goes wrong** — the two or three problems a first-time reader most often meets.

### Asset and link rules

- Every image lives in `assets/` and is referenced from a guide with a relative path (for example `assets/02-new-repo-form.png`), so the guides keep working in any clone or fork.
- Every image has alt text that describes what it shows.
- [`assets/README.md`](assets/README.md) lists each image, what it shows, and which guide uses it.
- External links point to GitHub Docs pages that were opened and checked when the guide was written.
- Internal links use relative paths; the anchor links in the task list above point to the headings in `user-guide.md`.

## 3. Guides

| Guide | Task | Start here if… |
|---|---|---|
| [`quick-start.md`](quick-start.md) | Create a private repository | you are new and want the one core task |
| [`user-guide.md`](user-guide.md) | Add a README; invite a reviewer | you finished the quick start and want the next steps |
| [`practice/README.md`](practice/README.md) | Register and log in to GitHub | you do not have a GitHub account yet |
| [`faq.md`](faq.md) | 2–3 short answers about starting, account limits, and task results | you have a question the guides do not answer directly |

The [FAQ](faq.md) collects short, verified answers; the complete numbered steps stay in the guides.

Earlier graded coursework is kept in [`practice/style-edit/`](practice/style-edit/style-guide.md); the final package checklist and Session 9 notes are in [`final-submission.md`](final-submission.md).

## 4. Saved revision

The project keeps its history in commits. The saved revision for Session 6 is the commit **"Revise quick-start after testing against GitHub: correct the README toggle wording and add troubleshooting"**. After walking through the draft in the live product, the wording for the *Add README* option in [`quick-start.md`](quick-start.md) was corrected (the current interface shows a toggle, not a checkbox, and the task needs it left off so the repository starts empty), and an *If something goes wrong* table was added. Open the repository's commit history to see the diff and its visible change. The Session 7 FAQ was added through one reviewed pull request (`add-faq` → `main`); its revision after review and the Session 8 final checks are recorded in [`review-report.md`](review-report.md). Before Session 9 the final package was checked against the course checklist; [`final-submission.md`](final-submission.md) records the files, the retained Session 7 PR, the checks that passed, and the limits that were not tested. After a classmate commented on the merged PR, the third FAQ answer was revised on `main` so it describes the README content rather than one particular layout; the feedback and response are recorded in [`review-report.md`](review-report.md).

Reference: GitHub Docs, "Creating a new repository" (https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) and "Quickstart for repositories" (https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories). I put account requirements before the steps in my guide.
