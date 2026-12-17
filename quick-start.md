# Quick start: Create a private repository on GitHub

**Task:** Create a private repository called `docs-starter` in your personal GitHub account.  
**Platform:** GitHub on the web (desktop browser) · **Time:** about 5 minutes

## Prerequisites

Account requirements come first, then the few things you need to decide before you start.

- **A GitHub account.** If you do not have one yet, follow [`practice/README.md`](practice/README.md) first, then come back to this guide.
- **A verified email address on that account.** GitHub asks you to verify your email after sign-up; you cannot finish setting up the account without it.
- **You are signed in.** Open <https://github.com> and check that your avatar is in the upper-right corner of the page. If you see **Sign in** instead, sign in first.
- **A desktop browser with an internet connection.** The guide uses only the GitHub website; nothing needs to be installed.
- **A plan that allows private repositories.** GitHub Free already includes private repositories, so no paid plan is needed.
- **A repository name you can use.** A name can be up to 100 characters and may contain only ASCII letters, digits, and `.`, `-`, `_`. This guide uses `docs-starter`; if that name is already taken on your account, add a suffix such as `docs-starter-2026`.

## Steps

1. Open <https://github.com> in your browser and sign in with your username or email address and your password. Complete the two-factor step if you have enabled it, and wait until you land on your GitHub dashboard.
2. In the upper-right corner of any page, select **+**, then click **New repository**. (Shortcut: you can also open <https://github.com/new> directly; the form in Step 3 is the same.)

   ![The GitHub header with the + menu open; New repository is highlighted](assets/01-create-menu.png)

3. In the **Owner** dropdown of the *Create a new repository* form, make sure your personal account is selected. The drawing shows `1713044142wjl`; yours will show your own username.
4. In the **Repository name** field, type `docs-starter`. Optionally, add a short **Description** such as `Practice repository for my first documentation project`.
5. For the repository visibility, select **Private** (not **Public**). Private means you choose who can see the repository and commit to it.

   ![The Create a new repository form with the repository name filled in, Private selected, Add README switched off, and the Create repository button highlighted](assets/02-new-repo-form.png)

6. In the **Initialize this repository with** box, tick the **Add a README file** checkbox so that the repository already contains a README. Leave **Add .gitignore** and **Choose a license** set to **None**.
7. Leave the remaining optional settings — hash algorithm, GitHub Apps, and the Copilot prompt — at their defaults.
8. Click the green **Create repository** button.

## Result

You now have a **private** repository in your own account. The page should show:

- the repository name `docs-starter` with a **Private** badge next to it;
- one file, `README.md`, in the file list;
- the README text rendered below the file list.

![The repository home page after creation with the Private badge highlighted](assets/03-repo-created.png)

**Check that it worked**

- **Visibility check:** the **Private** badge is the evidence. To prove it, open `https://github.com/<your-username>/docs-starter` in a private or incognito window where you are not signed in — GitHub answers with a 404 page instead of the repository. That is the expected and correct result for a private repository.
- **README check:** `README.md` appears in the file list and its text is rendered on the page.

Continue with [Task A of the user guide](user-guide.md#task-a-add-a-readmemd-in-the-browser).
