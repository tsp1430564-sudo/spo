# ESP32-C6 application updates

Upload the contents of this folder to the top level of your GitHub repository. Enable Settings → Pages → Deploy from a branch → main → / (root). After deployment, open https://YOUR-USERNAME.github.io/esp32-c6-ota/latest.json and replace YOUR-USERNAME with your account name. Adjust the repository name if needed.

The board's separately installed updater checks the build number in latest.json and resolves each file URL relative to that manifest. The sample app prints a message when run. Keep Wi-Fi passwords and other device secrets on the board.

## Publish build 2

1. On your computer, copy releases/1 to releases/2 and edit app.py. Put any additional application modules in the new folder as well.
2. Open a terminal in the folder containing make_manifest.py. Run `python3 make_manifest.py 2` (on Windows, `py make_manifest.py 2`).
3. Upload the releases/2 folder into releases on GitHub, preserving its name. Wait for Pages to deploy and check that releases/2/app.py opens on the published site.
4. Upload the newly generated latest.json to the repository root. Once Pages deploys again, check the manifest URL for build 2.

Keep published release folders intact. Use a fresh, higher number for each update. Generate the manifest from the exact files you upload, since editing them afterward changes their hashes.
