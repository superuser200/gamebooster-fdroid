# Game Booster — F-Droid repo

Your app is packaged in a ready-to-host F-Droid repo (folder: `repo/`).

## 1. Host it for free (GitHub Pages)

1. Create a GitHub account at https://github.com (free).
2. Click **New repository**, name it `gamebooster-fdroid`, set it **Public**.
3. Upload the **contents** of the `fdroid-repo/repo` folder to the repo root
   (drag and drop in GitHub's web uploader — keep the folder structure,
   including `icons/` and all the `index-*` files).
4. Go to the repo → **Settings** → **Pages** → under *Build and deployment*,
   choose **Deploy from a branch**, branch `main`, folder `/ (root)` → **Save**.
5. Wait ~1 minute, then your repo URL is:
   `https://superuser200.github.io/gamebooster-fdroid/repo`

> **Important:** replace `superuser200` with your real GitHub username. If your
> username or repo name differs, open `config.yml` and set `repo_url` to the
> real URL ending in `/repo`, then re-run `update-repo.bat`.

## 2. Add the repo on your phone (no USB)

1. On your Cricket Icon Plus, open https://f-droid.org in a browser and download
   the **F-Droid APK** (allow *Install unknown apps* for your browser once).
2. Open the F-Droid app → tap the gear / **Settings** icon (top right).
3. Tap **Repositories** → the **+** button → paste:
   `https://superuser200.github.io/gamebooster-fdroid/repo`
4. Go back. Tap **Search** and type **Game Booster**.
5. Tap **Install**. Done — no USB needed.

## 3. Publishing an app update later

The repo is set up for **automatic publishing** via GitHub Actions.

1. Edit the app code and build a new release APK
   (`GameBooster\app\release\app-release.apk`).
2. Copy the APK into the `apks/` folder of this repo, then commit and push:

   ```
   copy "GameBooster\app\release\app-release.apk" apks\
   git add apks\
   git commit -m "Publish new version"
   git push
   ```

3. The `publish.yml` workflow automatically adds the APK to the repo,
   regenerates and signs the index, and pushes the update. The phone's
   F-Droid app will then offer the update automatically.

> Manual fallback: run `update-repo.bat`, then commit and push the
> `repo/` and `metadata/` changes yourself.

## 4. Going on the official F-Droid.org later (optional)

F-Droid.org only hosts free/open-source apps built from public source.
If you want that: publish the source on GitHub under the MIT license (a
`LICENSE` file is included), then request inclusion via a merge request to
https://gitlab.com/fdroid/fdroiddata. This takes time and review; the own-repo
method above works immediately.

## Security notes — keep these safe

- `keystore/keystore.p12` + `keystore/repo-pass.txt` — signs your repo index.
  Without them you cannot publish updates.
- `GameBooster/release/gamebooster-release.keystore` +
  `release/keystore-password.txt` — signs the app itself. Keep both backed up.
