# chalkdog-docs

**Spread picks with friends.** Pick NFL games against the spread and compete with your friends. No money involved.

Public pages for the ChalkDog iOS app, hosted with GitHub Pages. The App Store
requires a privacy policy and a support page. The app links to both from Profile → Settings.

| Page | File | Live at |
| --- | --- | --- |
| Home | `index.md` | https://mattgordon4.github.io/chalkdog-docs/ |
| Support | `support.md` | https://mattgordon4.github.io/chalkdog-docs/support |
| Privacy policy | `privacy.md` | https://mattgordon4.github.io/chalkdog-docs/privacy |

## Editing

- Pages are Markdown. GitHub Pages builds them with Jekyll and its plain
  `jekyll-theme-primer` theme (see `_config.yaml`); a push to `main` goes live
  in a minute or two.
- Links between pages use the `.md` file name (`[Support](support.md)`); GitHub
  rewrites them to the page addresses.
- This README is left out of the site (`exclude` in `_config.yaml`).

## Keep in step with the app

- The page addresses are set in the app and in App Store Connect. Renaming the repo or a page changes the address, so update both.
- When the app starts collecting something new, update `privacy.md` (and its
  "Last updated" date) and the App Privacy answers in App Store Connect.
