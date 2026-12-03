# Website (GitHub Pages)

The public pages the app stores require, hosted for free on GitHub Pages (no domain needed):

| Page | URL (once published) | Used for |
|---|---|---|
| `shadowhunt/privacy.html` | https://prabhattiwari-0.github.io/shadowhunt/privacy.html | Play Console → App content → Privacy policy; App Store Connect → Privacy Policy URL; AdMob |
| `shadowhunt/delete-account.html` | https://prabhattiwari-0.github.io/shadowhunt/delete-account.html | Play Console → App content → Data deletion |
| `app-ads.txt` | https://prabhattiwari-0.github.io/app-ads.txt | AdMob verifies you own the app (set the store listing's website to https://prabhattiwari-0.github.io) |

This folder is the source; it's published to the public repository `PrabhatTiwari-0.github.io` (the game
repository stays private). Publish after any change:

    Website/publish.sh

Keep the pages true: if the game starts storing new data (email, purchases, analytics...), update
`privacy.html` and its effective date before releasing that version.
