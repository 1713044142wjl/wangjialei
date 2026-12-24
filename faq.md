# FAQ: GitHub in the Browser

Three short answers for new documentation writers using [`quick-start.md`](quick-start.md) and [`user-guide.md`](user-guide.md). The full task steps stay in the guides; this FAQ answers questions about **starting**, **account limits**, and **task results**. Facts were checked against the guides and GitHub Docs on 24 December 2026, and each answer states its scope.

## Do I have to clone the repository or install Git to follow these guides?

No. All three tasks run on GitHub.com in a desktop browser on a personal account on the free plan. You create the repository with **New repository**, write `README.md` in the web editor, and save with **Commit changes**. Cloning, the Git command line, GitHub Desktop, and code editors are out of scope for this project.

**Action:** Start with [`quick-start.md`](quick-start.md). If you do not have an account yet, use [`practice/README.md`](practice/README.md) first.

**Check:** GitHub Docs, [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories) (Web browser) creates a repository and commits the first change in the browser, and [Creating new files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files) states that you can create new files directly on GitHub. The browser commit dialog also appears in [`assets/05-commit-dialog.png`](assets/05-commit-dialog.png).

**Scope:** GitHub.com in a desktop browser on a personal GitHub Free account; no paid plan, organization, SSH key, or local Git installation is required.

## Can I share the private repository just by sending its link?

No. A private repository is only accessible to you and the people you explicitly share access with; a signed-out or uninvited visitor gets a 404 page. To let a classmate read the README, invite them as a collaborator.

**Action:** Open **Settings**, click **Collaborators** in the **Access** section, then **Add people**, type their username, and click **Add `<username>` to `<repository>`** — the steps are in [Task B of the user guide](user-guide.md#task-b-invite-a-reviewer-to-your-private-repository).

**Check:** GitHub Docs, [About repository visibility](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility) ("Private repositories are only accessible to you, people you explicitly share access with...") and [Inviting collaborators to a personal repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository) ("If you're using GitHub Free, you can add unlimited collaborators on public and private repositories"). The visibility check in [`quick-start.md`](quick-start.md#result) uses an incognito window to confirm the 404.

**Scope:** Private repositories on a personal GitHub Free account; unlimited collaborators are included in the free plan, so no upgrade is needed.

## What should I see after creating the repository and after adding the README?

Two different results, one for each task. Right after **Create repository** with the **Add README** toggle off, the repository home page shows the **Private** badge and the **Quick setup** panel with the **creating a new file** link — the repository is empty. After `README.md` is committed, **Quick setup** disappears and the content you wrote is rendered below the file list; its layout depends on your file (for example, a large heading and a bordered table).

**Action:** Compare your screen with [`assets/03-repo-created.png`](assets/03-repo-created.png) and with the *Result* sections of `quick-start.md` and `user-guide.md`.

**Check:** GitHub Docs, [Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), step 12, describes the resulting Quick Setup page; [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories) says the contents of the README file are automatically shown on the front page of your repository; [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) explains that front-page behaviour.

**Scope:** Results of the two browser tasks on GitHub.com; the Quick setup panel appears only while the repository has no files.
