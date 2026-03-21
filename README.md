# AssignIQ Updates Repository

This is the private update delivery repository for **AssignIQ**.  
AssignIQ checks this repo for new releases and downloads + applies them automatically via the built-in Update Management system.

---

## How It Works

```
You make code changes locally
        ↓
Create a zip of only the changed files
        ↓
Create a GitHub Release tagged v1.x.x, attach the zip
        ↓
AssignIQ admin clicks "Check for Updates"
        ↓
AssignIQ fetches the GitHub Releases API, finds new versions
        ↓
Admin clicks "Install" — AssignIQ downloads the zip,
backs up current files, extracts & overwrites changed files,
runs new migrations, clears caches
        ↓
Done — rollback available if anything goes wrong
```

---

## One-Time Setup (AssignIQ Server)

Add these lines to the AssignIQ `.env` file on the live server:

```env
UPDATE_DRIVER=github
UPDATE_GITHUB_OWNER=Oratile33
UPDATE_GITHUB_REPO=assigniq_updates
UPDATE_GITHUB_TOKEN=ghp_xxxxxxxxxxxx
```

### Generating a GitHub Personal Access Token

1. Go to https://github.com/settings/tokens
2. Click **Generate new token (classic)**
3. Name it something like `AssignIQ Updater`
4. Select scope: **repo** (full repo access — required for private repos)
5. Click **Generate token** and copy it immediately (you won't see it again)
6. Paste it as the value of `UPDATE_GITHUB_TOKEN` in `.env`

---

## Release Structure

Each release must include a zip file attached as a release asset.  
The zip contains **only the files that changed**, structured exactly like the AssignIQ app directory.

### Required zip structure

```
update-v1.1.0.zip
├── update.json                          ← required metadata file
├── app/
│   └── Http/
│       └── Controllers/
│           └── SomeController.php       ← changed controller
├── database/
│   └── migrations/
│       └── 2026_03_21_add_feature.php   ← new migration (if any)
└── resources/
    └── views/
        └── some/
            └── view.blade.php           ← changed view
```

### update.json format

Every zip **must** contain an `update.json` in the root:

```json
{
    "version": "1.1.0",
    "type": "feature",
    "changelog": "Brief description of what changed in this release."
}
```

**type** options:
- `feature` — new functionality
- `bugfix` — bug fixes
- `security` — security patches (can be set to auto-install in AssignIQ settings)

---

## Creating a Release (Step by Step)

1. Make your code changes locally and test them
2. Identify which files changed (only include those in the zip)
3. Create the zip:
   - On Windows: select the files/folders → right-click → Send to → Compressed folder
   - On Mac/Linux: `zip -r update-v1.1.0.zip update.json app/ database/ resources/`
4. Go to https://github.com/Oratile33/assigniq_updates1/releases
5. Click **Draft a new release**
6. Set the tag to `v1.1.0` (must start with `v`)
7. Set the release title (e.g. `v1.1.0 — Feature: Agent Linking on User Create`)
8. Write the changelog in the description box
9. Attach the zip file under **Assets**
10. Click **Publish release**

AssignIQ will detect it on the next check (or immediately when "Check for Updates" is clicked).

---

## Version Numbering Convention

Use semantic versioning: `MAJOR.MINOR.PATCH`

| Segment | When to increment |
|---------|-------------------|
| MAJOR   | Breaking changes or major rewrites |
| MINOR   | New features, backward compatible |
| PATCH   | Bug fixes, small tweaks, security patches |

Examples:
- `1.0.1` — hotfix
- `1.1.0` — new feature added
- `2.0.0` — major overhaul

---

## What Gets Excluded from Zips

Never include these in an update zip — AssignIQ ignores them automatically:

- `vendor/` — Composer packages (not managed by updates)
- `.env` — Environment config (never overwrite this)
- `storage/` — User uploads and logs
- `public/index.php` — Entry point (only change manually)
- `composer.json` / `composer.lock` — Dependency files

---

## Migrations

If your update includes database changes:

1. Create the migration file locally with the correct timestamp filename
2. Include it in the zip under `database/migrations/`
3. AssignIQ will run `php artisan migrate --force` automatically during installation

**Important:** Never modify existing migration files — always create new ones.

---

## Rollback

AssignIQ automatically backs up the current files before applying any update.  
If something goes wrong, the admin can click **Rollback** on the update detail page to restore the previous state.

Backups are stored in `storage/updates/backups/` on the server and are retained for 30 days by default (configurable in Admin → Updates → Settings).

---

## AssignIQ Update Settings (Admin Panel)

Located at: **Admin → Updates → Settings**

| Setting | Description |
|---------|-------------|
| Enable automatic update checks | Checks GitHub on a schedule |
| Check frequency | Hourly / Daily / Weekly |
| Auto-install security patches | Installs `security` type updates without manual approval |
| Backup retention | How many days to keep pre-update backups |

The GitHub token and repo details are shown (masked) on this page for reference but must be set via `.env`.

---

## Troubleshooting

**"No updates found" after publishing a release**
- Confirm the tag starts with `v` (e.g. `v1.1.0` not `1.1.0`)
- Confirm the release is published (not draft)
- Confirm `UPDATE_GITHUB_TOKEN` is set and has `repo` scope
- Confirm `UPDATE_GITHUB_OWNER` and `UPDATE_GITHUB_REPO` match exactly

**"No .zip asset found in GitHub release"**
- The zip must be attached as a release asset, not just committed to the repo
- Make sure the file ends in `.zip`

**Update installs but app breaks**
- Use the Rollback button on the update detail page
- Check `storage/logs/laravel.log` for the specific error

**Migration fails during update**
- The update will be marked as failed automatically
- Fix the migration file, create a new patch release
- Rollback the failed update first before retrying
