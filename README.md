# plateonic.app

The public pages for Plateonic: home, support, the privacy policy, the Terms of Use and the health data page (`/health-data/`), and `/w/`, the page a shared workout's link opens when the app isn't installed. It reads the workout from the part of the link after `#` in the browser; the server never sees it. `.well-known/apple-app-site-association` lets those links open in the app instead.

`/privacy/`, `/terms/` and `/health-data/` are made by `docs/policy-drafts/make_pages.py` in the app's repo, from the texts beside it. Change the text there and run it again, not the pages here.
