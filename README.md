# Just Ours legal and support pages

The App Store's required legal and support pages for **Just Ours**, a private space for two people.
Plain, self-contained HTML (no build step, no dependencies), hosted free on GitHub Pages.

## Live pages

These are published and live, and are the URLs entered in App Store Connect (Privacy Policy URL and
Support URL):

- Privacy Policy: https://ryantalks1024.github.io/just-ours-legal/privacy.html
- Terms of Use (EULA): https://ryantalks1024.github.io/just-ours-legal/terms.html
- Support: https://ryantalks1024.github.io/just-ours-legal/support.html

The Privacy Policy and Terms URLs are also wired into the app in `JustOurs/Services/AppLinks.swift`.
If you rename this repo or add a custom domain, update that one file to match.

## Editing

Edit the `.html` files in the repo root and push to `main`; GitHub Pages redeploys automatically.
Keep two things in sync when you change anything:

- The support email is `ryantalks1024@gmail.com` across all pages and in `SupportContact.email`
  (`AppLinks.swift`). Change it in both places if you move to a different address.
- The Privacy Policy must match the App Store Connect privacy labels and
  `JustOurs/PrivacyInfo.xcprivacy`.

The Terms are governed by the Commonwealth of Massachusetts (Governing law section).

## Contact

Questions or support: ryantalks1024@gmail.com
