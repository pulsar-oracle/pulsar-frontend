# Pulsar Website

Landing page for [Pulsar](https://github.com/pulsar-oracle/pulsar-contracts), the decentralized oracle network for Soroban smart contracts on Stellar.

It's a single static page (`public/index.html`) deployed on Vercel. `vercel.json` serves `public/` as the output directory.

## Security Headers

`vercel.json` sets a strict Content-Security-Policy (`default-src 'none'`), so the page can't load scripts, fonts or remote images: styles are inline and the only image is the data-URI favicon. Keep new content inside those limits, or extend the policy deliberately.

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
