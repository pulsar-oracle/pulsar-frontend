# Pulsar Website

Landing page for [Pulsar](https://github.com/pulsar-oracle/pulsar-contracts), the decentralized oracle network for Soroban smart contracts on Stellar.

It's a single static page (`public/index.html`) deployed on Vercel. `vercel.json` serves `public/` as the output directory.

## Files

| Path | Purpose |
|------|---------|
| `public/index.html` | The whole page: markup and styles in one file |
| `public/404.html` | Served for unknown paths |
| `public/sitemap.xml`, `public/robots.txt` | Search engine hints; bump `lastmod` when the page changes |
| `vercel.json` | Output directory and security headers |

## Security Headers

`vercel.json` sets a strict Content-Security-Policy (`default-src 'none'`), so the page can't load scripts, fonts or remote images: styles are inline and the only image is the data-URI favicon. Keep new content inside those limits, or extend the policy deliberately.

## Keeping It Accurate

The page states facts about the deployment, so update it when they change:

- **Testnet contract ID** appears in the Data Feeds note and in the command-line example in `index.html`. After a redeploy, change both.
- **Feed status** reads "Awaiting feeders" until three approved feeders are submitting. Change it to a live status only after reading a price from the contract.
- Bump `lastmod` in `public/sitemap.xml`.

## Local Preview

```bash
npx serve public
```

## Related Repositories

| Repository | Contents |
|------------|----------|
| [pulsar-contracts](https://github.com/pulsar-oracle/pulsar-contracts) | Soroban aggregator contract (Rust) |
| [pulsar-feeder](https://github.com/pulsar-oracle/pulsar-feeder) | Off-chain feeder node (TypeScript) |
| **pulsar-frontend** (this repo) | Landing page |

## License

MIT — see [LICENSE](./LICENSE).
