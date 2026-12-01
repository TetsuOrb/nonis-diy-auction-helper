# Noni's DIY Auction Helper

Version 0.7.24 of the auction helper for E-Hentai forum auction threads.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser and complete its browser setup instructions.
2. Open [Install Noni's DIY Auction Helper](https://raw.githubusercontent.com/TetsuOrb/nonis-diy-auction-helper/main/auction-helper.user.js).
3. Confirm **Install** in Tampermonkey, then open or reload an auction thread.

If the link displays source text, check that Tampermonkey is enabled and allowed to run userscripts in your browser, then reopen the link.

## Updates

The installation link stays the same for future versions. The script's `@updateURL` and `@downloadURL` both point to that file; Tampermonkey can check it for updates. Future releases must increase `@version` and replace the same file on `main`.

## v0.7.24 changes

- Listing tracking icons are available only when the page loads at or after the posted auction start plus 10 minutes. Reload the page after that time if icons are absent.
- Bid processing and the existing proxy start gate use the same 10-minute cutoff as the host tool. Bids exactly at that cutoff pass the timing check.
- Existing tracked items and the removal fallback are preserved. Auction end/runoff rules and refresh scheduling are unchanged.

## Credits

sparroff (original), SIRIUSs (current), CornerCactus (contributor).

## Historical versions

- [v0.7.23](versions/0.7.23/auction-helper.user.js): preserved exactly as previously published. Its update metadata still points to the current release.

Historical versions remain under `versions/`; the main installation link serves the latest release.
