ETERNIAN CHESS — FRESH ANDROID INSTALL ICON FIX

This package contains the full current app with new, uniquely named icon files,
a uniquely named web manifest, and an explicit new manifest app id.

IMPORTANT: Replace the index.html and upload ALL new assets and the new
manifest-icon-refresh-20261203.webmanifest to the ROOT of the GitHub repo.
Keep the stockfish/ folder unchanged. Commit and push through GitHub Desktop.

After GitHub Pages has updated, open the site in Chrome and choose INSTALL.
Check the icon in the FINAL installation confirmation dialog before proceeding.
If the final dialog still shows the old black-corner image, cancel; an existing
service worker or Android WebAPK installation metadata may still be involved.
This update gives Chrome a fresh app id; it can create a separate installed
entry. Game data remains under the same site origin but saved progress is
not guaranteed across Android reinstallations.

The old manifest and old icon files do not have to be deleted from GitHub.
