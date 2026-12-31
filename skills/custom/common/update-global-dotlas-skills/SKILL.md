---
name: update-global-dotlas-skills
description: Sync the globally-installed dotlas/skills catalog and prune stale remnants. Previews the catalog diff (including vendored script skills) before installing, then detects skills installed from dotlas/skills that no longer exist in the catalog and removes them (with confirmation). Use when the user wants to update, refresh, or clean up their global Dotlas skills, or invokes /update-global-dotlas-skills.
---
# Update the global Dotlas skills

Bring the machine’s **global** skill install back in line with the current
[`dotlas/skills`](https://github.com/dotlas/skills) catalog: preview what changed on
`main` (including any vendored skills that ship scripts), install/refresh the chosen
scope, then remove **remnants** — skills that were installed from `dotlas/skills` but
have since been renamed or dropped from the catalog.
`npx skills add` never prunes, so remnants accumulate silently.

Run one **spine**: **locate lock → fetch & preview diff → confirm scope & sync → confirm
& remove stale → report**.

Two hard rules, both from `dotlas/skills`’s
[`INTERNAL.md`](https://github.com/dotlas/skills/blob/main/INTERNAL.md):

- **Agent scope is always `-a claude-code`.** Never `-a '*'` — not for install, not for
  removal.
- **Only ever touch skills whose lock `source` is `dotlas/skills`.** Skills installed
  from any other owner (`mattpocock/skills`, `LottieFiles/...`, etc.)
  are out of scope and must never be removed, even if they look unfamiliar.

## 1. Locate the global lock file

The global manifest is **`~/.agents/.skill-lock.json`** (note the leading dot; version 3
schema). This is *not* the per-project `skills-lock.json`. If it is missing, the machine
has no global skills installed — report that and stop; there is nothing to sync or
prune.

```sh
LOCK="$HOME/.agents/.skill-lock.json"
test -f "$LOCK" || echo "No global lock at $LOCK — nothing to do."
```

Each entry looks like:
`{"source": "dotlas/skills", "skillPath": "...", "updatedAt": "...", ...}` keyed by the
skill’s frontmatter `name:`.

## 2. Fetch catalog and preview before syncing

The lock records what is *installed*, not what `main` *now contains* — and `-s '*'`
installs unpinned from `main`, including vendored `community/` skills that ship
executable scripts (`*.js`, `*.mjs`, `*.ts`, `*.py`, `*.sh`). Shallow-clone the catalog
into scratch first so the user can see the exact commit and diff before anything is
installed:

```sh
git clone --depth 1 https://github.com/dotlas/skills "$SCRATCH/catalog"
git -C "$SCRATCH/catalog" log -1 --format="%h %cs %s"
```

Inspect new, changed, script-bearing, and stale skills against the lock and
`~/.agents/skills/` (edit `$SCRATCH` to the real path):

```sh
python3 - "$HOME/.agents/.skill-lock.json" "$SCRATCH/catalog" "$HOME/.agents/skills" <<'PY'
import hashlib, json, os, re, sys
lock_path, catalog_root, installed_root = sys.argv[1:4]
SCRIPT_EXTS = {".js", ".mjs", ".cjs", ".ts", ".py", ".sh"}

def tree_hash(path):
    if not os.path.isdir(path):
        return None
    h = hashlib.sha256()
    for r, dirs, fs in os.walk(path):
        dirs[:] = sorted(d for d in dirs if d != ".git")
        for fn in sorted(f for f in fs if f not in (".DS_Store", "metadata.json")):
            full = os.path.join(r, fn)
            h.update(os.path.relpath(full, path).encode())
            h.update(open(full, "rb").read())
    return h.hexdigest()

catalog, scripts, folders = {}, {}, {}
for root, _, files in os.walk(os.path.join(catalog_root, "skills")):
    if "SKILL.md" in files:
        with open(os.path.join(root, "SKILL.md")) as f:
            m = re.search(r"^name:\s*(.+)$", f.read(), re.M)
        if not m:
            continue
        name = m.group(1).strip()
        catalog[name] = os.path.relpath(root, os.path.join(catalog_root, "skills"))
        folders[name] = root
        count = sum(
            1 for r, _, fs in os.walk(root) for fn in fs
            if os.path.splitext(fn)[1] in SCRIPT_EXTS
        )
        if count:
            scripts[name] = count

lock = json.load(open(lock_path))["skills"]
dotlas = {k for k, v in lock.items() if v.get("source") == "dotlas/skills"}
added = sorted(set(catalog) - dotlas)
stale = sorted(dotlas - set(catalog))
changed = sorted(
    k for k in (dotlas & set(catalog))
    if tree_hash(folders[k]) != tree_hash(os.path.join(installed_root, k))
)
script_changes = [(k, scripts[k]) for k in (added + changed) if k in scripts]

print(f"catalog skills: {len(catalog)} | installed dotlas: {len(dotlas)}")
print("NEW:", added or "none")
print("CHANGED:", changed or "none")
print("SCRIPT SKILLS CHANGED/NEW:", script_changes or "none")
print("STALE (removed from catalog):", stale or "none")
PY
```

**Guard against false positives.** If the clone failed, the catalog set is tiny/empty,
or the stale list contains *most* of the dotlas-sourced skills, something went wrong
(bad clone, layout change) — **do not install or delete**. Report the anomaly and stop.

## 3. Confirm scope, then sync

Show the preview (commit SHA, new/changed skills, and any new or modified script skills
such as `vercel-optimize` or `impeccable`) and wait for confirmation before running the
install:

- **Full catalog (default):**
  ```sh
  npx skills add dotlas/skills -s '*' -a claude-code -g -y
  ```
- **Custom only (`--custom-only` — Dotlas-authored Markdown skills, skipping vendored
  `community/` scripts):**
  ```sh
  npx skills add https://github.com/dotlas/skills/tree/main/skills/custom/common -a claude-code -g -y
  npx skills add https://github.com/dotlas/skills/tree/main/skills/custom/coding -a claude-code -g -y
  ```

## 4. Confirm, then remove stale skills

Show the exact stale list from Step 2. **Wait for explicit confirmation before removing
anything.** On approval, remove each stale skill — one call per skill, scoped to
`claude-code`:

```sh
npx skills remove -g -a claude-code -s <name> -y
```

The skill name **must** go behind `-s` — passed positionally the CLI mis-reads it as an
agent name and fails.

If the list is empty, say so and skip this step.

## 5. Report

Summarise: commit synced, scope (`full` or `custom-only`), skills added or updated, and
each stale skill removed (or “none — global install already matched the catalog”). Leave
non-`dotlas/skills` skills untouched and unmentioned.
