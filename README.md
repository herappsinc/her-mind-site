# Her Mind — landing page

Static site for **Her Mind: AI Planner**, served by GitHub Pages at
https://herappsinc.github.io/her-mind-site/

| Page | What it is |
| --- | --- |
| `index.html` | Home page: App Store badge, the 7 features, Free / Lite / Pro plans, privacy |
| `support.html` | Support and FAQ |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of use |
| `delete-account.html` | How to delete your data |

No build step: edit the HTML and push. Every page carries its own styles (the calmer look: Inter text, Lora headlines, lavender `#6C60D6`).

The home page follows the Her Mind feature guide: the 7 headline features in order, then the Free, Lite and Pro plans. The phone pictures in `img/` (`today`, `space`, `chat`, `energy`, `reflect`, `agent`, `call`) are the lower part of the App Store pictures, 720 px wide. `img/favicon.svg` and `img/apple-touch-icon.png` are the dot-with-pulse-rings icon.

## App Store link

- App Store page: https://apps.apple.com/app/her-mind-ai-planner/id6836582992 (app id `6836582992`)
- `index.html` has two **Download on the App Store** badges (hero and under the plans). Both are `<a data-appstore>` links to the App Store page with `ct=website&mt=8`.
- The badge image is Apple's official artwork from Apple's marketing tools (`tools.applemarketingtools.com`). If that image can't load, a plain "Download on the App Store" pill shows instead, so the button never disappears.
- `<meta name="apple-itunes-app" content="app-id=6836582992">` shows Apple's Smart App Banner at the top of the page in Safari on iPhone.

## Bio links per channel

Put these in each profile bio. They open the landing page, and a small script at the bottom of `index.html` copies the `ct` value onto both App Store badges, so the download is tagged with the channel it came from.

| Channel | Bio link (landing page) | Direct App Store link |
| --- | --- | --- |
| Instagram | https://herappsinc.github.io/her-mind-site/?ct=instagram | https://apps.apple.com/app/her-mind-ai-planner/id6836582992?ct=instagram&mt=8 |
| TikTok | https://herappsinc.github.io/her-mind-site/?ct=tiktok | https://apps.apple.com/app/her-mind-ai-planner/id6836582992?ct=tiktok&mt=8 |
| Threads | https://herappsinc.github.io/her-mind-site/?ct=threads | https://apps.apple.com/app/her-mind-ai-planner/id6836582992?ct=threads&mt=8 |
| X | https://herappsinc.github.io/her-mind-site/?ct=x | https://apps.apple.com/app/her-mind-ai-planner/id6836582992?ct=x&mt=8 |

A visitor without `?ct=` stays `ct=website`. The script accepts letters, digits, `-` and `_`, up to 30 characters (Apple's campaign-name limit), lowercased, so a new channel needs no code change: just use `?ct=<name>`.

## Still to add: provider token (`pt`)

App Store Connect only counts a campaign when the link carries **both** the provider token (`pt`, one number for the whole developer account) and the campaign token (`ct`). Apple shows the provider token the first time you create a campaign link (App Store Connect → Apps → Her Mind → Analytics → Acquisition → Campaigns → +), and only once the app has some analytics data.

When we have it:

1. In `index.html`, add `pt=<token>&amp;` after the `?` in both `data-appstore` links.
2. Add `pt=<token>&` to the direct links in the table above.
3. Optional: to count Smart App Banner downloads too, change the meta tag to
   `content="app-id=6836582992, affiliate-data=pt=<token>&ct=smartbanner&mt=8"`
   (syntax from Apple's developer forums; check a few days later that a `smartbanner` campaign shows up).

Help: https://developer.apple.com/help/app-store-connect-analytics/acquisition/campaign-links/
