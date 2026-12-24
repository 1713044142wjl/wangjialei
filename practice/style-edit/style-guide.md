# Project style guide — six rules for task instructions

This style guide was written for the Session 3 "A documentation edit" homework (`03standards-writing-style.pdf`, slides 18–20, 32–34). It applies to the 150–250-word Chapter 2 guide in [`before.md`](before.md) and to its revision in [`after.md`](after.md). The six rules come from the class "Our six-rule style guide" slide (18), which adapts the four editing checks on slide 10 from the Google developer documentation style guide. They are reused for later task topics in this project (`quick-start.md`, `user-guide.md`).

## The six rules

| # | Rule | Before (from `before.md`) | After (from `after.md`) | Why it helps the reader |
|---|---|---|---|---|
| 1 | **State the starting point.** Name the reader, platform, and what must already be true. | "It is super easy to update your intro file, and basically anybody can get a repository going…" | "**Reader:** A first-time GitHub user who is signed in to a personal account." plus "**Before you start** … Sign in at github.com in a desktop browser." | The reader knows whether the guide is for them before step 1. |
| 2 | **Begin steps with a verb.** One clear action per step, in the imperative. | "The user should proceed to open the + menu, and then the New repository item can be selected." | "1. Open the **+** menu in the upper-right corner and select **New repository**." | The reader can see the action without decoding passive wording. |
| 3 | **Keep key terms consistent.** One object, one chosen term. | "The README, intro file, or overview document should then be visible…" | "`README.md`" (filename) and "the README file" everywhere else. | A global reader is not left guessing whether three nouns mean three files. |
| 4 | **Put conditions first.** State the condition before the action. | "Open the repository if you have access." | "If you do not have an account, create one and verify your email first." | The condition is checked before the reader acts, not after. |
| 5 | **Use numbered steps.** Sequential actions become a numbered list. | A single paragraph joined by "and then", "After that", "and the repository is made". | A five-item numbered list under **Steps**, one action per item. | The reader can track position and resume after an interruption. |
| 6 | **Name the result check.** Say what the reader should see or obtain. | "Check it afterwards." | "You should see the **Private** badge next to `docs-practice` and the contents of `README.md` displayed below the file list." | Success becomes observable instead of a vague instruction to check. |

## How the rules were applied

The draft was edited rule by rule; every accepted change is listed with its rule number in [`review.md`](review.md). Conditions, prerequisites, and numbered actions were checked against the reusable task structure on slide 25 (Goal → Before you start → Steps → Check → If it fails). Exact interface labels (**+**, **New repository**, **Repository name**, **Private**, **Add README**, **Create repository**) were kept unchanged and verified against [Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) and [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories).

## One fact check outside the six rules

The draft said the file "can be saved with Publish README". Slide 30 of the same lesson uses that phrase as an example of an AI-suggested control that does not exist. GitHub's web editor saves with **Commit changes…**, not **Publish README**, so the phrase was removed from `after.md`. This is a product-fact check, not a style rule: a style rule cannot make a false control true.
