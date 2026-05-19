# Publishing a new version

> A quick reference for the maintainer (me, Walter). Five steps to ship a new version of Static Cling to this repo and onto the lyons.software landing page.

## 1. Drop the new HTML into the repo

Replace `static_cling.html` at the root of the repo with the new version. Keep the filename `static_cling.html` (not versioned) so the README/landing-page download links never break.

```bash
cd ~/path/to/static-cling-repo
cp ~/Downloads/static_cling_v3.20.0.html static_cling.html
```

## 2. Update the changelog

Add a new section at the top of `CHANGELOG.md` for the new version. Use the existing entries as a template:

```markdown
## V3.20.0 — YYYY-MM-DD

### Added / Changed / Fixed
- bullet points of what landed
```

Categories: `### Added`, `### Changed`, `### Fixed`, `### Removed`. Use whichever apply. Don't padd with categories you don't need.

## 3. Update the README's "Current release" line

In `README.md`, find the `**Current release: V3.x.y**` line and bump it. Also update the bullet list of major recent landings just below if the new version is significant.

## 4. Commit and push

```bash
git add static_cling.html CHANGELOG.md README.md
git commit -m "ship V3.20.0 — artifact-out feature"
git push origin main
```

The commit message convention is: `ship VERSION — short summary`. Use this for ship commits. For other commits (docs fixes, repo housekeeping), use a normal short subject.

## 5. Create a GitHub Release

Go to [github.com/roaderunner999/static-cling/releases/new](https://github.com/roaderunner999/static-cling/releases/new).

- **Tag**: `v3.20.0` (lowercase `v`, matching the version number)
- **Title**: `Static Cling V3.20.0 — short feature name`
- **Description**: Copy the relevant section from CHANGELOG.md
- **Attach binary**: drag `static_cling.html` into the assets dropzone — this makes it downloadable from the Releases page directly
- **Set as latest release**: ✅ checked
- Click **Publish release**

This is what makes the `https://github.com/roaderunner999/static-cling/releases/latest` link in the README work — it auto-redirects to whatever you marked as the latest release.

## 6. (Optional) Update the landing page

If `lyons.software/static/index.html` is hosting a download link, update it to point at the new version. Or just upload the new `static_cling.html` to the same place — the landing page's button uses a relative path.

---

## Common mistakes to avoid

- **Don't commit a copy of static_cling.html that has your API key in it.** The `.gitignore` excludes `static_cling_*.html` (with anything after the underscore) and `claude_seed*.txt` for exactly this reason. But the bare `static_cling.html` is whitelisted because that's the canonical file we ship. Before committing, **open the file in a text editor and grep for `sk-ant-`** to make sure no key snuck in.

  ```bash
  grep -c 'sk-ant-' static_cling.html
  # should return 0
  ```

- **Don't break the download link.** Keep the file at `./static_cling.html` (root of repo). The README and the landing page both reference that exact path. If you rename it, update both.

- **Don't tag versions without a leading `v`.** `v3.20.0`, not `3.20.0`. GitHub's release UI prefers it and the `/releases/latest` redirect expects it.

- **Don't squash sub-versions into one release.** V3.19.1 through V3.19.9 are nine separate releases in the GitHub UI, not one "V3.19" rollup. The release page is part of the changelog narrative.

---

## When you skip the release step

If you're just doing a docs fix or a small refactor that doesn't change the shipped file, just commit + push. No release needed. Releases are for shipped versions of `static_cling.html`.

---

## When this gets too tedious

Eventually we'll write a `release.sh` script that does steps 1-5 automatically. Until then, the five-step manual process is fast enough that adding tooling isn't worth it.
