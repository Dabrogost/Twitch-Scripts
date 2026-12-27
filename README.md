# Twitch Ad Skip Script

A standalone Twitch live-stream ad-skipping scriptlet for [uBlock Origin](https://github.com/gorhill/ublock).

The script hooks Twitch's player Web Worker `fetch`, pre-opens anonymous backup sessions (with a spare, and a fallback to Twitch's own picture-by-picture player stream when every session gets hit), rewrites HLS playlists without breaking sequence numbers, and temporarily steps down 1440p to a shared quality like 1080p during ad breaks.

## Install

Use the following Raw HTTPS URL for `twitch-ad-skip.txt`:

```text
https://raw.githubusercontent.com/Dabrogost/Twitch-Scripts/refs/heads/main/twitch-ad-skip.txt
```

1. Open the uBlock Origin dashboard → **Settings** and enable **I am an advanced user** if it is not already enabled.

2. Click the advanced-settings cog, find `userResourcesLocation`, and add:

   ```text
   https://raw.githubusercontent.com/Dabrogost/Twitch-Scripts/refs/heads/main/twitch-ad-skip.txt
   ```

   > **Note:** uBlock Origin caches custom `userResourcesLocation` resources. If the script has been updated but uBlock still appears to use an older version, append a cache-busting query string such as `?v=2`, apply the advanced-settings change, and reload Twitch.

   If you already use `userResourcesLocation` for other custom resources, keep the existing URL(s) and add this one separated by a space. **Remove VAFT or any other Twitch worker-hooking scriptlet URL first** — they modify the same `window.Worker` hook and will conflict.

3. Open **My filters** and add:

   ```adblock
   www.twitch.tv##+js(twitch-ad-skip)
   ```

   *(Or `twitch.tv##+js(twitch-ad-skip)`.)*

4. Click **Apply changes**, then fully reload Twitch.

uBlock Origin's regular filter lists continue to handle banners and trackers separately — no exception rules are needed. Full uBlock Origin is required (not uBlock Origin Lite).

A `[twitch-ad-skip] Loaded.` message in the browser console confirms that the scriptlet was injected.

## Status & limitations

* Applies only to live streams on `www.twitch.tv` (leaves VODs, clips, embedded players, and mobile/TV apps alone).
* 1440p temporarily drops to 1080p during an ad break (Twitch limits 1440p to logged-in sessions), then restores your quality afterward.
* Fails safely: if no ad-free backup stream is available, the ad plays rather than freezing the player.
* No popup, counter, or report UI; warnings appear in the browser console under `[twitch-ad-skip]`.
* Use only one Twitch live-stream ad blocker at a time.
* To disable it, remove the rule in uBlock Origin and reload Twitch. Already-open tabs retain the injected hook until reloaded.

## Credits and license

This project is adapted from [adparry/adparry](https://github.com/adparry/adparry) (v1.2.4, `Copyright (C) 2026 Grene98 and AdParry contributors`), which is distributed under the GNU General Public License v3.

This adaptation (modified `2026-12-25`) bundles the playlist parser, Web Worker fetch hook, and worker wrapper into a single standalone scriptlet resource (`twitch-ad-skip.txt`); removes the extension UI, background script, bridge, counters, and report notes; adds `www.twitch.tv` top-frame and duplicate-injection guards; and renames runtime identifiers generically to `twitch-ad-skip`.

Upstream also credits the foundational work of others on Twitch's player:
* [pixeltris/TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions)
* [scamorza/TwitchAdBlock](https://github.com/scamorza/TwitchAdBlock)
* [wojciechjablonski96/twitch-adswap](https://github.com/wojciechjablonski96/twitch-adswap)

The modified work is distributed under the **GNU General Public License v3 (GPL-3.0)**. See [`LICENSE`](LICENSE) for the complete license terms.

## Disclaimer

This project is independent of Twitch Interactive, Inc. and Amazon, and is not affiliated with, sponsored by, or endorsed by Twitch.
