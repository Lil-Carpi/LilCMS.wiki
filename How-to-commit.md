Commits are one of the most important things to do before pushing. Is important to document properly the changes that you do, how it works, the reason of it and sometimes adding additional technical information so all the team (for now, is just for myself) can do they work properly.

Is also important, because it will end into the final product history. 

## Categories
For ordering purposes, I've categorized them into "_conventional commits_":
- **`feat:`** (Feature) For new characteristics.
- **`fix:`** (Bug fix) For fixing an error.
- **`docs:`** (Documentation) Changes into the documentation.
- **`style:`** Changes in the format that doesn't affect the logic (spaces, semicolons, etc.).
- **`refactor:`** Changes in the code that doesn't correct errors and doesn't add characteristics (ej. optimizing a function).
- **`test:`** Adding or correcting tests.
- **`chore:`** Maintenance tasks, dependency updates, etc.

### Example of a perfect commit:
`feat: Added password recovery system`

`The current login flow blocks the users if they forget their credentials. This change implements a system that sends a temporary token via email.`

`Closes #42`

## When and how
- Do _atomic_ commits: A commit must contain **just one whole logic change**. DO NOT mix the creation of a new view with the correction of a bug in the database on the same commit (don't mix two different changes on the same commit). If there is an error, you might want to be able to revert only that view without affecting the database.

- Do commits frequently: Saving your progress often makes commits smaller and independent.

- Test before doing a commit: This is important. Make sure that the code compiles (if it needs to), it doesn't break anything and passes the local tests. NEVER do a code commit if you don't finish it on the main branch.

- Check your changes: Before writing your changes, execute `git diff` or use your IDE interface to check what exactly what lines are you are about to save. Sometimes something slips in, like a `console.log()` or testing comments.