# plateonic.app

The public pages for Plateonic: home, privacy policy and support, and `/w/`, the page a shared workout's link opens when the app isn't installed. It reads the workout from the part of the link after `#` in the browser; the server never sees it. `.well-known/apple-app-site-association` lets those links open in the app instead.
