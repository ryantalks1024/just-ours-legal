# Just Ours legal and support pages

Ready-to-host pages for the App Store's required links: a Privacy Policy, Terms of Use (EULA), and a
Support page. They are plain, self-contained HTML (no build step, no dependencies), so they work on
GitHub Pages with zero configuration.

## Publish them for free (no domain needed)

1. Create a **new public** GitHub repo named **`just-ours-legal`** (public so Pages is free; this
   keeps your app code in its own private repo).
2. Copy `privacy.html`, `terms.html`, `support.html`, and `index.html` from this folder into the new
   repo's root and push.
3. In that repo: **Settings -> Pages -> Build and deployment -> Deploy from a branch**, pick `main`
   and `/ (root)`, save. After a minute the pages are live at:
   - `https://ryantalks1024.github.io/just-ours-legal/privacy.html`
   - `https://ryantalks1024.github.io/just-ours-legal/terms.html`
   - `https://ryantalks1024.github.io/just-ours-legal/support.html`

These exact URLs are already wired into the app (`JustOurs/Services/AppLinks.swift`) and are what
you enter in App Store Connect for the Privacy Policy URL and Support URL. If you name the repo
differently or add a custom domain later, update `AppLinks.swift` (one place) to match.

## Before you publish

- The support email throughout is `ryantalks1024@gmail.com`. Change it if you set up a different
  address (also update `SupportContact.email` in `AppLinks.swift`).
- In `terms.html`, the Governing law section has a note to set your specific state or country. It is
  optional but good to specialize.
- Keep the Privacy Policy in step with the App Store Connect privacy labels and
  `JustOurs/PrivacyInfo.xcprivacy`.
