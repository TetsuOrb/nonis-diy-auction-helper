# Noni's DIY Auction Helper

Version 0.7.26 of the auction helper for E-Hentai forum auction threads.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser and complete its browser setup instructions.
2. Open [Install Noni's DIY Auction Helper](https://raw.githubusercontent.com/TetsuOrb/nonis-diy-auction-helper/main/auction-helper.user.js).
3. Confirm **Install** in Tampermonkey, then open or reload an auction thread.

If the link displays source text, check that Tampermonkey is enabled and allowed to run userscripts in your browser, then reopen the link.

## Updates

The installation link stays the same for future versions. The script's `@updateURL` and `@downloadURL` both point to that file; Tampermonkey can check it for updates. Future releases must increase `@version` and replace the same file on `main`.

## v0.7.26 changes

- Tracker links now come from lots listed in the auction host’s opening posts. Later submissions using the same code can no longer replace the equipment link.
- Opening page one, including URLs with `&st=0`, rebuilds the link cache. After updating, visit page one once in each auction tab if tracked names appear without links.

## v0.7.25 changes

- Bid and start-price parsing now converts decimal amounts directly into integer credits with strict format validation. Malformed values ​​are skipped instead of overwriting tracked start prices or bids.
- 5% minimum bid checks, manual increment buttons, and proxy auto-bid calculations now use integer arithmetic to prevent floating-point rounding mismatches (such as `4.1m`).
- Proxy bid limit input now accepts `k`, `m`, `b`, and `t` unit suffixes and rejects partially numeric unitless entries; unitless values ​​`>= 100000` still map to raw credits.
- The 10-minute start gate, bid step brackets (20k/50k/100k), auction end/runoff rules, and refresh scheduling are unchanged.

## v0.7.24 changes

- Listing tracking icons are available only when the page loads at or after the posted auction start plus 10 minutes. Reload the page after that time if icons are absent.
- Bid processing and the existing proxy start gate use the same 10-minute cutoff as the host tool. Bids exactly at that cutoff pass the timing check.
- Existing tracked items and the removal fallback are preserved. Auction end/runoff rules and refresh scheduling are unchanged.

## Credits

sparroff (original), SIRIUSs (current), CornerCactus (contributor), ericeric91 (contributor).

## Historical versions

- [v0.7.25](versions/0.7.25/auction-helper.user.js)
- [v0.7.24](versions/0.7.24/auction-helper.user.js)
- [v0.7.23](versions/0.7.23/auction-helper.user.js)
