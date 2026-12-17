# User guide: Add a README and share your private repository

This guide continues from [`quick-start.md`](quick-start.md). When you start it, you already have an empty private repository called `docs-starter`, created with the **Add README** toggle off. The two tasks below turn that empty repository into a documented one and then let a second person read it.

| Task | What you will have when it is done |
|---|---|
| [Task A — Add a README.md in the browser](#task-a-add-a-readmemd-in-the-browser) | `README.md` committed to `docs-starter` and rendered on the repository home page |
| [Task B — Invite a reviewer to your private repository](#task-b-invite-a-reviewer-to-your-private-repository) | one invited collaborator who can open the private repository and read the README |

**Before you start**

- `docs-starter` exists as a **private** repository (finish [`quick-start.md`](quick-start.md) first).
- You are signed in to GitHub as the account that owns the repository.
- For Task B you also need the GitHub username of the person you will invite.

---

## Task A: Add a README.md in the browser

**Task:** Create the first file in `docs-starter` — a `README.md` written in Markdown, committed with a meaningful message — so that GitHub shows it on the repository home page.

![The new-file editor opened from the "creating a new file" link](assets/04-readme-editor.png)

### Prerequisites

- The private repository `docs-starter` from the quick start, still empty and showing the **Quick setup** panel.
- You are signed in as the owner of the repository.
- The short Markdown text you want to publish. The template in Step 4 is enough for this task; copy it as it is or change the names.

### Steps

1. Open your repository in the browser: `https://github.com/<your-username>/docs-starter`. Because the repository is empty, the **Quick setup** panel is visible.
2. In the **Quick setup** panel, click the **creating a new file** link (marked 2 in [Drawing 03](assets/03-repo-created.png)). GitHub opens the new-file editor.

   *Using a repository that already has files?* Open the **Add file** dropdown above the file list and click **Create new file** — it opens the same editor.

3. In the file name field at the top of the editor, type `README.md`. Use exactly this name and extension: GitHub shows a file called `README.md` on the repository home page automatically, and other names are not displayed there.
4. Click in the large file contents box and paste this template:

   ```markdown
   # docs-starter

   A practice repository for my first documentation project.

   ## About this project

   This repository is where I practise writing documentation on GitHub.
   It currently contains this README only.

   ## How this repository is organised

   | File | What it contains |
   |---|---|
   | `README.md` | Short project description and orientation |

   ## Contact

   Written by <your name> (<your GitHub username>) as part of a documentation course.
   ```

5. *(Optional)* Click the **Preview** tab above the text box to check how the Markdown renders before you save it. Click **Edit** to go back to the text.
6. Click **Commit changes...** in the upper-right corner of the editor. The *Commit changes* dialog opens.
7. In the **Commit message** field, type `Add project README`. A short message in the present tense describes the change for anyone reading the history later.

   ![The Commit changes dialog with the message "Add project README", "Commit directly to the main branch" selected, and the Commit changes button highlighted](assets/05-commit-dialog.png)

8. In the dialog, select **Commit directly to the `main` branch**. This is a single small edit on your own repository, so a new branch and a pull request are not needed.
9. Click the green **Commit changes** button in the dialog and wait for the repository home page to reload.

### Result

You are back on `https://github.com/<your-username>/docs-starter`, and the repository is no longer empty:

- The file list contains exactly one file, `README.md`, with your commit message *Add project README* beside it.
- Below the file list, the README is rendered: **docs-starter** appears as a large bold heading, and the table has visible borders and two columns.

**Check that it worked**

- You see the formatted heading and the bordered table, not the raw text `# docs-starter` with a visible `#`.
- The **Quick setup** panel is gone, because the repository now has a file. That is expected.

### If something goes wrong

| What you see | Why it happens | What to do |
|---|---|---|
| The home page shows the README as raw text, with `#` and `|` visible, or shows nothing at all | The file is not named exactly `README.md` (for example `readme.md`, `README.txt`, or `README` without an extension) | Open the file, click the pencil icon to edit it, correct the name in the file name field to `README.md`, and commit the change |
| The **Commit changes** button does nothing or the dialog reports no changes | The file contents box is empty or unchanged | Make sure the template from Step 4 is in the text box, then try again |
| The repository URL returns a 404 page | You are signed in to a different account, or the URL has a typo | Check the avatar in the upper-right corner and the spelling of the repository name |

---

## Task B: Invite a reviewer to your private repository

**Task:** Invite one classmate to `docs-starter` as a collaborator, so that they can open the repository and read the README you wrote in Task A.

A private repository cannot be shared by sending its link: anyone who has not been invited sees a 404 page, even if they are signed in to GitHub. Adding a collaborator is therefore the way to give a reviewer read access. GitHub Free includes unlimited collaborators on private repositories, so no paid plan is needed.

![Repository Settings, Access section, Collaborators page with the Add people search open](assets/06-add-collaborator.png)

### Prerequisites

- `docs-starter` is a private repository that contains `README.md` (Task A is finished).
- You are the owner of the repository. The owner can always open **Settings** and invite people.
- The GitHub username of the reviewer. If they do not have an account yet, ask them to follow [`practice/README.md`](practice/README.md) first.
- The reviewer has access to the email address on their GitHub account, because that is where the invitation arrives.

### Steps

1. Open your repository: `https://github.com/<your-username>/docs-starter`.
2. Under the repository name, click the **Settings** tab. If the tab row is too narrow to show it, open the `…` dropdown at the end of the tabs and choose **Settings**.
3. In the **Access** section of the settings sidebar, click **Collaborators**.
4. Click the green **Add people** button.
5. In the search field that opens, start typing the reviewer's GitHub username. When matches appear, click the right person in the list.
6. Click **Add `<username>` to `docs-starter`**. The button uses the reviewer's name and your repository name; the drawing shows the example `docs-reviewer`.
7. Ask the reviewer to open the invitation email from GitHub and accept it. Until they accept, they cannot open the repository.

### Result

- **On your side:** **Settings → Collaborators** now lists the reviewer. The entry shows a pending status until the invitation is accepted, and then shows them as a collaborator of the repository.
- **On the reviewer's side:** after accepting, they open `https://github.com/<your-username>/docs-starter` while signed in to their own account and see the repository with the rendered README from Task A.

**Check that it worked**

- Before the reviewer accepts, signing in as a different account and opening the repository link still returns a 404 page — the invitation alone does not open the repository.
- After they accept, the same link opens the repository for them and the README is readable. That change is the proof that the task is complete.

### If something goes wrong

| What you see | Why it happens | What to do |
|---|---|---|
| You cannot find the **Add people** button | You are not signed in as the repository owner, or you are on the Collaborators page of another repository | Sign in as the account that created `docs-starter`, and check the repository name in the page header |
| The reviewer's name does not appear in the search list | The username is misspelled, or you are typing a display name instead of the username | Ask for the exact username, or type the email address connected to their GitHub account instead |
| The reviewer opens the link and gets a 404 page | They have not accepted the invitation yet, or they are signed in to a different account | Ask them to accept the invitation from the email, and to check which account is signed in |

---

**Where to go next:** both tasks are finished when `README.md` is rendered on the home page of `docs-starter` and one collaborator has accepted the invitation. The saved revision for this week is described in [Section 4 of the README](README.md#4-saved-revision).
