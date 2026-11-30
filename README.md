# mojomole.github.io

Link pages for the Plan(s) app (Windows and Android). Nothing else lives here.

- `plans/` and `plans-test/`: a link such as `https://mojomole.github.io/plans/#event/abc123` opens that event in Plan(s) (or Plan(s) Test). Everything after the `#` stays on the device: browsers never send it to GitHub. The page works offline after the first visit (`sw.js`).
- `.well-known/assetlinks.json`: lets Android open these links in the app directly, without loading the page. It lists the apps' package names and their signing certificate's SHA-256 fingerprint (public information).
- `.nojekyll`: makes GitHub Pages publish the `.well-known` folder.
