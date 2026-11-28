# Contributing

This project follows a unified development workflow shared across the
maintainer's repositories (adopted from aegis-app/aegis-bot).

## Development workflow

1. **Open an issue first.** Every change starts with an issue (use the
   issue templates). Describe the purpose, the planned work, and the
   definition of done.
2. **Create a branch from `main`** named `<type>/<issue-number>-<slug>`,
   e.g. `feat/12-test-command`, `fix/9-summary-resend`, `docs/3-readme`.
3. **Implement and test.** Run the project's checks locally; both must pass:
   - `npm run check` — JavaScript syntax check
   - `npm test` — unit tests for the pure diagnosis logic (Node's built-in
     test runner, no dependencies)
   - For the Windows companion under `windows/`, run `windows/build.sh`
     (or `build.bat` on Windows) and confirm the publish succeeds.
4. **Open a pull request.** Fill in the PR template and link the issue
   with `Closes #<number>`.
5. **Merge with "Rebase and merge"** to keep the history of `main`
   linear, then delete the branch.

## Commit messages

Commit messages use **Conventional Commits with English subjects**:

```
feat: add master data counts display
fix: persist the posted date to stop re-sending after restarts
docs: update documentation for v1.1.1
```

Types in use: `feat`, `fix`, `docs`, `test`, `chore`, `refactor`.

## Releases

Releases are cut from `main`: bump the version, tag `vX.Y.Z`, and publish
a GitHub Release with notes only (no binaries are attached).

## Notes

- Never commit secrets. This site has no build step and no runtime
  configuration; it is deployed as static files.
- The diagnosis data (themes and result texts) is content shared with the
  Windows companion. When editing it, keep both `app.js` and
  `windows/Program.cs` in sync — the unit tests pin the web copy.
