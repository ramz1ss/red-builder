---
name: safe-deploy
description: "Publish changes to a live site safely: back up the current live version first, deploy only after approval, verify the live pages afterward, and keep a rollback ready. Use before any live deployment to Cloudflare Pages, Workers, or similar hosts."
---

# Safe deploy

Deploying to a live site needs the user's approval for that deployment.

## Before deploying

1. Identify the host, project name, and how deployments are made.
2. Record the current live deployment or version ID so it can be restored.
3. Back up the current live files or assets to a dated backup folder, and confirm the backup is complete (file count and a spot check).
4. Build and check the new version locally or on a preview URL: pages load, links work, and the intended changes appear.
5. Show the user what will change and ask for approval to deploy.

## Deploying

6. After approval, deploy the full set of assets. For hosts that keep existing assets between versions, do not combine a partial upload with an option to keep old assets, because missing files can disappear. For code-only changes, prefer a method that keeps the existing assets.
7. Record the new deployment or version ID.

## After deploying

8. Check the live pages: status codes, key content, titles and descriptions, assets, forms, and mobile layout. Bypass caches with a query string if needed.
9. If something is broken, tell the user and offer `rollback` to the recorded previous version.
10. Report the new version, the rollback version, the backup location, and the checks performed.
