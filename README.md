# Noni's DIY Auction Helper

Noni's DIY Auction Helper lets you follow HentaiVerse lots and place bids directly in Noni's auction threads on the E-Hentai forums.

**[Install v0.7.26](https://raw.githubusercontent.com/TetsuOrb/nonis-diy-auction-helper/main/auction-helper.user.js)** · Requires [Tampermonkey](https://www.tampermonkey.net/)

## Features

- **Track lots.** See the leading bidder, current bid, and time remaining for each lot you're following. Click an equipment name to open its HV page.
- **Prepare a bid.** Use the bid buttons to calculate the next valid bid or raise your offer.
- **Set a proxy limit.** If you've been outbid, the Helper can **automatically post a bid when you reload the page**. It bids the next minimum amount up to the limit you set for that lot.

Tracking icons appear when you load the thread at least 10 minutes after the posted start time. If you opened the auction early, reload the page once those 10 minutes have passed.

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/) and follow the setup instructions for your browser.
2. Open the [Auction Helper installation link](https://raw.githubusercontent.com/TetsuOrb/nonis-diy-auction-helper/main/auction-helper.user.js) and click **Install** in Tampermonkey.
3. Open an auction thread or reload one you already have open.

If you see the script's source code, check that Tampermonkey is enabled and has permission to run userscripts in your browser. Then reopen the installation link.

## Updates

Tampermonkey can check for and install new versions automatically. You can manage automatic updates in Tampermonkey or use the installation link above to get the latest version.

## Version history

### v0.7.26

- Fixed a bug that could send you to the wrong piece of equipment when a later submission reused a lot code. The tracker now takes equipment links only from the host's official listings.
- If tracked names are missing links after the update, open the first page of the auction once in each affected tab. This refreshes the links even when the address ends in `&st=0`.

### v0.7.25

- Fixed rounding errors that could affect the 5% minimum bid, manual bid increments, and proxy bids for amounts like `4.1m`.
- The tracker now ignores invalid amounts so they can't replace a valid starting price or bid.
- Proxy limits accept `k`, `m`, `b`, and `t`. Without a suffix, amounts of 100,000 or more count as credits. The Helper rejects entries with stray characters.

### v0.7.24

- Tracking icons, bid tracking, and proxy bidding now follow the host's 10-minute waiting period. Bids placed exactly 10 minutes after the posted start meet the timing rule.
- You can still view and remove previously tracked lots during the wait.

The 20k, 50k, and 100k bid increments, auction end times, runoff rules, and refresh schedule stayed the same in these releases.

## Credits

Originally written by sparroff and currently maintained by SIRIUSs, with contributions from CornerCactus and ericeric91.

## Previous versions

- [v0.7.25](versions/0.7.25/auction-helper.user.js)
- [v0.7.24](versions/0.7.24/auction-helper.user.js)
- [v0.7.23](versions/0.7.23/auction-helper.user.js)
