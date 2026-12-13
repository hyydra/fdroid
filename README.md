# Waiting for the Sun — F-Droid repository

Self-hosted F-Droid repository for **Waiting for the Sun** (`app.waitingforthesun`),
a daylight and solstice home-screen widget.

* Repository URL: <https://hyydra.github.io/fdroid/repo>
* Signing key fingerprint:
  `C80D DB40 4047 0342 A1A3 D855 89CE 9FA0 D3B9 D93F FD26 34F4 4559 98A1 DB15 BF14`
* Add-repo link:
  `fdroidrepos://hyydra.github.io/fdroid/repo?fingerprint=C80DDB4040470342A1A3D85589CE9FA0D3B9D93FFD2634F4455998A1DB15BF14`
* App source: <https://gitlab.com/hyydra/waiting-for-the-sun> (GPL-3.0-or-later)

## What is in here

`repo/` is the generated F-Droid repository (index, icons and signed APKs).
The HTML files at the root are a landing page; GitHub Pages serves the whole
tree from `main`.

**Do not commit** `config.yml` or `keystore.p12` from the build machine here:
they contain the repository signing key. Without that key, no future index can
be signed, and clients would refuse the update.

## Publishing a new release

On the machine that holds `/home/peti/fdroid-repo`:

```sh
cd /home/peti/fdroid-repo
cp /path/to/app-release.apk repo/app.waitingforthesun_<versionCode>.apk
fdroid update
rsync -a --delete repo/ /home/peti/fdroid-pages/repo/
# keep index.html and .nojekyll at the root of the Pages tree
cd /home/peti/fdroid-pages
git add -A && git commit -m "Publish $(date +%F)" && git push
```

Then check <https://hyydra.github.io/fdroid/repo/index-v1.json> shows the new
version.
