# Maintenance: verifying the skill against reality

The skill references repo files and official docs wherever possible, but a few facts are
hard-coded. Each row pairs a claim with the command that re-verifies it — run from a
Gutenberg checkout. If a check fails, fix the corresponding phase file and bump the
plugin version in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`.

| Claim (where) | Verify with | Expect |
|---|---|---|
| `npm run other:changelog -- --milestone="Gutenberg X.Y"` exists (`setup`, `rc`, `stable`) | `grep '"other:changelog"' package.json` | script present |
| Changelog "Various" bucket = PRs without a mapped `[Type]` label (`setup`) | `grep -n "Various" tools/release/commands/changelog.js` | fallback to `'Various'` |
| `npm run other:cherry-pick` silently defaults to `Backport to WP Beta/RC` when no label is passed (`backport`, `patch`) | `grep -n "const LABEL" tools/release/cherry-pick.mjs` | `positionals[ 0 ] \|\| 'Backport to WP Beta/RC'` |
| Cherry-pick script has `--dry-run` and needs `gh` ≥ 2.73.0; only the RC label realigns milestones (`backport` step 2, `patch` step 2) | `grep -n "dry-run'\|MINIMUM_GH_VERSION =\|=== 'Backport to Gutenberg RC'" tools/release/cherry-pick.mjs` | all three present |
| Workflow name `Build Gutenberg Plugin Zip` (`rc`, `backport`, `stable`, `patch`) | `grep -h "^name:" .github/workflows/build-plugin-zip.yml` | exact name |
| Build workflow auto-generates the release notes into the draft release (`rc` step 1) | `grep -n "unreleased >\|release-notes.txt" .github/workflows/build-plugin-zip.yml` | `other:changelog … --unreleased` written to a temp file, trimmed into `release-notes.txt` |
| Next milestone auto-created + merged PRs auto-assigned after the RC1 version bump (`rc` step 7) | `grep -n "createMilestone\|due_on ||" tools/project-management-automation/src/tasks/add-milestone/index.ts` | creates `Gutenberg X.Y+1`, due = previous milestone (or today) + 14 days |
| Stable inherits RC1's changelog as published; later RC1 edits don't carry (`rc` step 5) | `grep -n "remembers" docs/contributors/code/release/plugin-release.md` | "only remembers the first version of the changelog" |
| Publishing the release triggers the wp.org upload workflow; skipped for pre-releases; trunk vs tag decided by comparing with the WordPress.org version, not the release label (`rc` step 5, `stable` steps 4–5, `patch` step 8) | `grep -n "types: \[published\]\|release.prerelease\|is_first_version_greater_than_second \"" .github/workflows/upload-release-to-plugin-repo.yml` | all three present |
| SVN publish lists `tags/`, treats a failed commit as a warning, verifies for 900 s, never rewrites an existing tag (`stable` step 5, `patch` gotchas) | `grep -n "'900'\|already exists. Verifying\|SVN reported a publish error" tools/release/publish-to-svn.mts` | all three present |
| npm publish (`WordPress packages`) and wp.org upload (`wp.org plugin`) environments need Gutenberg Core, WordPress Core or Gutenberg Release (`rc` step 2, `stable` step 5, `patch` step 9) | `gh api repos/WordPress/gutenberg/environments --jq '.environments[] \| {name, r: [.protection_rules[].reviewers[]?.reviewer.slug]}'` | both list those three teams |
| Stable needs a release confirmation on WordPress.org after the upload; empty milestone gives a placeholder, not an empty draft (`stable` step 5, `patch` step 6) | `grep -n "plugins/developers/releases\|could not be generated" docs/contributors/code/release/plugin-release.md` | both present |
| npm publishes only on `rc.1` — RC2+ and patch builds skip it (`backport`) | `grep -n "rc.1" .github/workflows/build-plugin-zip.yml` | npm-publish job gated on `endsWith(..., '-rc.1')` |
| The "Auto Cherry-Pick" action only matches `Backport to WP X.Y Beta/RC`, never Gutenberg labels (`patch` gotchas) | `grep -n "Backport to" .github/workflows/cherry-pick-wp-release.yml` | WP-only regex |
| PR #78879 (auto cherry-pick to Gutenberg release branches) is still open (`backport` step 2) | `gh pr view 78879 --repo WordPress/gutenberg --json state` | `OPEN` — **when merged, rewrite `backport` step 2: cherry-picks become automatic on label** |
| Labels `Backport to Gutenberg RC` and `Backport to Gutenberg Minor Release` exist (`backport`, `patch`) | `gh label list --repo WordPress/gutenberg --search "Backport to Gutenberg"` | both listed |
| Checklist template path (`setup`) | `ls .github/ISSUE_TEMPLATE/New_release.md` | exists |
| Minor-release doc section (`patch`) | `ls docs/contributors/code/release/plugin-release.md` | exists |

## Design rules that keep drift small

- **Reference, don't duplicate.** The skill reads repo files (issue template, docs) and links
  official documentation instead of embedding copies. If you find yourself pasting process
  prose into a phase file, link it instead.
- **State time-bound facts conditionally** ("once #78879 is merged, skip this step") so each
  session re-checks reality rather than trusting a snapshot.
- **All versions are placeholders** (`X.Y`, `X.Y.Z`) — never bake a specific release into the
  skill. Format conventions live in `SKILL.md` → Conventions.
