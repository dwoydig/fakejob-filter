# fakejob-filter

LinkedIn Scam & AI Aggregator Job Blocker filterlist for your adblocker.

Blocks **predatory AI data harvesters** and **referral scam farms** that appear as job listings on LinkedIn Job Search.

## What it blocks

- **AI data harvester aggregators** — Sites that scrape job listings and harvest your resume/profile data to sell or use for AI training (e.g. Lensa, Jooble, Talent.com, Adzuna, etc.)
- **Referral scam farms** — Sites that post fake or misleading job listings to collect referral fees, leads, or clicks without real job opportunities

## Usage

1. Open your ad-blocker's settings (e.g. [uBlock Origin](https://ublockorigin.com/), [AdGuard](https://adguard.com/))
2. Navigate to **My Filters** (uBlock Origin) or **Custom Filters** (AdGuard)
3. Paste the contents of [`filters.txt`](./filters.txt) into the text area
4. Save / Apply

### Subscribe (auto-update)

You can add the raw URL of `filters.txt` as a custom subscription so your ad-blocker keeps the list up to date automatically:

```
https://raw.githubusercontent.com/dwoydig/fakejob-filter/main/filters.txt
```

## Compatibility

- ✅ uBlock Origin
- ✅ AdGuard (browser extension)
- ✅ Any ad-blocker supporting Adblock Plus cosmetic filter syntax

## Contributing

Found a new scam farm or AI harvester showing up on LinkedIn? Open an issue or submit a pull request adding the domain to `filters.txt`.
