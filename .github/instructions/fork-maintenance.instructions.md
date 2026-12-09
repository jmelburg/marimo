---
applyTo: "**"
---

# Fork maintenance (jmelburg/marimo)

This is a personal fork of `marimo-team/marimo`, used only locally. The only
consumer is `/Users/vanej/Code/cdh-audience-action-fit`, which installs this
checkout as an editable package
(`marimo = { path = "/Users/vanej/Code/sandbox/marimo/marimo", editable = true }`).
Hugging Face is blocked on this network, so the fork carries one patch that
removes the Hugging Face imports and tests.

## Branch model

- `main`: fast-forward mirror of `upstream/main`. Never commit to it.
- `remove-hf`: `main` plus a single commit, "remove main huggingface imports"
  (code changes and deleted `*huggingface*` tests). This is the branch to keep
  checked out. Rebase it on `main`; never merge `main` into it.
- `marimo/_static/` and `marimo/_lsp/` are gitignored build output. Never
  commit them. Rebuild them locally after every update.
- Do not create backup or "built" branches. Use `git reflog` to recover.

## Update from upstream

Run from this directory. Stop and ask before force-pushing.

```
git switch remove-hf
git status --short                      # must be clean; commit or stash first
git fetch upstream
git switch main && git merge --ff-only upstream/main
git switch remove-hf && git rebase main
make fe                                 # rebuild frontend + LSP (needs node/pnpm)
```

If the rebase conflicts, keep upstream's version of unrelated code and re-apply
only the Hugging Face removal: nothing under `marimo/` may import
`huggingface_hub`, `datasets` or similar at import time, and the
`test_huggingface.py` / `test_discovery_huggingface.py` tests stay deleted. After
resolving, `grep -rni huggingface marimo/ | head` should show no imports.

## Verify

```
uv run --no-sync python -m pytest tests/_data -q
test -f marimo/_static/index.html && echo frontend-ok
```

Then start any notebook (`marimo run <file> --headless --no-token -p 8533`) and
check `curl localhost:8533/` returns HTML, not
`index.html not found and no asset_url configured`. That error means
`make fe` was skipped.

## Publish (optional)

Pushing needs the `jmelburg` GitHub account, not `vanej_pega`.

```
git push origin main
git push --force-with-lease origin remove-hf
```

## Update the consumer

In `/Users/vanej/Code/cdh-audience-action-fit`, the editable path means code
changes need no reinstall. Run `uv lock` only when marimo's dependencies
changed (`git diff HEAD@{1} -- pyproject.toml` here), then commit `uv.lock`.
