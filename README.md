# cozyhost-web

Website for the Cozyhost iPhone app: landing page, privacy policy and support.
Plain static HTML and CSS, no build step, no third-party requests.

| Page | File |
|---|---|
| Landing | `index.html` |
| Privacy Policy | `privacy.html` (linked from the app and App Store Connect) |
| Support | `support.html` (linked from the app and App Store Connect) |

Hosted with GitHub Pages from the `main` branch, root folder:
https://app-works-247.github.io/cozyhost-web/

The privacy policy must match what the app does. When the app adds ads,
analytics or any network feature, update `privacy.html` (and the app's
`PrivacyInfo.xcprivacy`) before that version ships.
