Drop new release APKs in this folder, then commit and push to master.

GitHub Actions (`apks/**` triggers `.github/workflows/publish.yml`) will
automatically add the APK to the F-Droid repo, regenerate and sign the index,
and push the update. The phone's F-Droid app will then offer the update.

Example:

    copy "C:\...\app-release.apk" apks\
    git add apks\app-release.apk
    git commit -m "Publish new version"
    git push
