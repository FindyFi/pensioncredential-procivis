# Procivis One PensionCredential demo
Demo: Issue and verify a pension credential using Procivis One Desk.

Based on [Procivis One Desk API Reference](https://docs.procivis.ch/docs/desk-api).

Test a [running instance](https://issuer.procivis.pensiondemo.findy.fi/) with the [Procivis Wallet](https://walletoverview.info/wallets/procivis-one-wallet).

## Run

Copy `.env.example` to `.env` and fill in the settings (`.env` is not in git). Then run `npm ci` and start the issuer and the verifier with `node --env-file=.env issuer.js` and `node --env-file=.env verifier.js`.

## Run on a server with pm2

```sh
pm2 start ecosystem.config.cjs
pm2 save
```

After changing `ecosystem.config.cjs` or `.env`, re-create the apps:

```sh
pm2 delete ecosystem.config.cjs && pm2 start ecosystem.config.cjs && pm2 save
```
