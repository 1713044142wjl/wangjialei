# Assets

Annotated drawings used by the guides in this repository. Each drawing is a simplified illustration of the GitHub web interface, made for this guide with the labels that the live interface shows — they are not official GitHub screenshots. The orange numbered badges on a drawing match the step numbers in the guide that uses it.

| File | What it shows | Used in |
|---|---|---|
| [`01-create-menu.png`](01-create-menu.png) | The GitHub header with the **+** menu open and **New repository** highlighted | [`quick-start.md`](../quick-start.md), Step 2 |
| [`02-new-repo-form.png`](02-new-repo-form.png) | The *Create a new repository* form: owner, repository name, description, **Private** selected, **Add README** switched off, and the **Create repository** button | [`quick-start.md`](../quick-start.md), Steps 3–8 |
| [`03-repo-created.png`](03-repo-created.png) | The repository home page after creation: the **Private** badge and the **Quick setup** panel with the **creating a new file** link | [`quick-start.md`](../quick-start.md) (Result); [`user-guide.md`](../user-guide.md) (Task A, Step 2) |
| [`04-readme-editor.png`](04-readme-editor.png) | The new-file editor with the file name `README.md`, the Markdown template, the **Preview** tab, and the **Commit changes...** button | [`user-guide.md`](../user-guide.md), Task A, Steps 3–6 |
| [`05-commit-dialog.png`](05-commit-dialog.png) | The *Commit changes* dialog with a commit message, the option to commit directly to `main`, and the **Commit changes** button | [`user-guide.md`](../user-guide.md), Task A, Steps 7–9 |
| [`06-add-collaborator.png`](06-add-collaborator.png) | **Settings → Access → Collaborators** with the **Add people** search open and the confirmation button | [`user-guide.md`](../user-guide.md), Task B, Steps 2–6 |

## How the drawings are referenced

Every guide links to these files with a relative path from the repository root, for example:

```markdown
![The GitHub header with the + menu open and New repository highlighted](assets/01-create-menu.png)
```

- Paths stay valid in any clone or fork, because nothing depends on an absolute URL.
- Every image has alt text that describes what it shows.
- If a drawing is renamed, update this table and the guide that uses it.
