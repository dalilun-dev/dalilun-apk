# dalilun-apk

Release-asset storage for the [Dalilun](https://github.com/dalilun-dev/dalilun) Android build.
There is no source code here — this repo exists only to hold the APK outside the main repo's
git history, where it was previously committed on every push (~62 MB per push).

| Tag | Built from | Asset |
|---|---|---|
| `latest` | `master` (production) | `dalilun.apk` |
| `staging` | `develop` (staging) | `dalilun.apk` |

Both assets are published by the `build-apk` job in the main repo's `.github/workflows/ci.yml`
and replaced in place (`gh release upload --clobber`), so each tag always holds exactly one
current build. The Dalilun `web` container downloads its tier's asset at start-up via `$APK_URL`
(`infra/nginx/30-fetch-apk.sh`) and serves it at `/download/dalilun.apk`.

**Public on purpose:** the container presents no credential when fetching, and the same file is
already served publicly from the site's download link. The APK is debug-signed — sideload only,
not Play-Store-ready.

Don't commit anything here by hand, and don't delete the `latest`/`staging` tags: the deploy
depends on them existing.
