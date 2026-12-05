# Git Workflow Notes

## Typical Feature Workflow

1. Check the current branch with `git branch`.
2. Create a feature branch with `git switch -c feature/name`.
3. Review modified files with `git status`.
4. Stage selected changes with `git add`.
5. Review staged changes with `git diff --staged`.
6. Create a commit with `git commit`.
7. Publish the branch with `git push -u origin feature/name`.
8. Open a pull request on GitHub.
9. Merge the pull request after reviewing the changes.

## Good Commit Practices

- Keep each commit focused on one logical change.
- Use a concise, descriptive commit message.
- Review changes before committing.
- Avoid committing secrets such as `.env` files.
