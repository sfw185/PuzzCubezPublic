# PuzzCubezPublic

The website for PuzzCubez, a puzzle game for iOS and Android, at [puzzcubez.australian.software](https://puzzcubez.australian.software): its home, support and privacy pages. Everything in `site/` is published by GitHub Pages whenever `main` changes, and Cloudflare serves the domain. The game itself is in a private repository.

The home page has the App Store badge, linking to https://apps.apple.com/app/id6826485437. Beside it is Google's Get it on Google Play badge, linking to https://play.google.com/store/apps/details?id=com.wardan.puzzcubez. The PNG is Google's own, whose clear space `style.css` trims so that both badges stand the same height.

A shared link shows `site/share.png` with the title and description in the page's `og:` tags, which each page has its own of. The image is drawn from `share/share.html`, which takes the cube from the app icon in the game's repository, checked out beside this one, and its lettering from the font JetBrains Mono. To redraw it, save that page as a 1200 by 630 PNG, for example with Chrome's `--headless --screenshot=site/share.png --window-size=1200,630`. Apps keep an old image for a long time, so give a changed one a new name.
