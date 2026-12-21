COURT ROTATION - put it on your iPhone

1. Go to github.com and sign up (free).
2. Tap "+" (top right) > New repository. Name it "courts". Leave it Public. Create.
3. On the repo page: "uploading an existing file" (or Add file > Upload files).
   Drag in ALL the files from this folder (not the folder itself). Commit changes.
4. Settings > Pages. Under "Build and deployment": Source = Deploy from a branch,
   Branch = main, folder = / (root). Save.
5. Wait 1-2 minutes. Your app is at:  https://YOUR-USERNAME.github.io/courts/
6. Open that link in SAFARI on your iPhone > Share > Add to Home Screen > Add.
7. Open it once from the Home Screen while online. After that it works offline too.

Updating later: upload the changed files to the same repo, and change VERSION in
sw.js (e.g. courts-v1 -> courts-v2). Open the app twice on your phone to get it.

Note: the repo is public, so anyone can see the code. Your players and scores are
never uploaded; they stay on your phone only.
