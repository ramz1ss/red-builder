---
name: rollback
description: "Restore the previous working version of a site or app when a change causes a problem, using the recorded previous deployment or a backup, then verify the restored site. Use when a deployment breaks a live site."
---

# Rollback

A rollback changes the live site, so it needs the user's approval unless they already asked to restore it.

## Steps

1. Confirm the problem: which pages or features fail, and since which deployment.
2. Find the restore point: the previous deployment or version ID recorded before the change, or a dated backup.
3. Check that the restore point is intact and is the version that worked.
4. Tell the user what will be restored, what newer changes will be undone, and ask for approval if not already given.
5. Restore using the host's rollback or by redeploying the backup.
6. Verify the live site: status codes, key pages, assets, and the feature that failed.
7. Keep the broken version available for diagnosis if the host keeps deployment history.
8. Report what was restored, the checks, and the likely cause if known.
