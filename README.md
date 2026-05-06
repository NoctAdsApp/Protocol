# NoctAds Protocol

> Advertise in the dark.

NoctAds is a privacy-first advertising network. No KYC. No tracking. No user profiles. Payments in BTC, ETH, or XMR. AI matching runs locally — campaign data never leaves NoctAds infrastructure.

This repository documents the protocol: how advertisers, publishers, and the matching layer interact without surveillance.

---

## Core principles

**No identity required.**
Advertisers pay on-chain. No name, no email, no verification. The payment is the credential.

**Publishers stake collateral.**
Every publisher locks collateral before joining the network. Fraudulent traffic triggers an on-chain penalty. Reputation is verifiable without a third-party audit.

**Matching stays local.**
NoctAds Intelligence (NAI) runs on local Llama/Mistral models. Campaigns are matched to publishers by context and creative fit — not by user profiling.

**Analytics without surveillance.**
Aggregate counts only. No user IDs, no session graphs, no cookies. Publishers can publish what is loaded, line by line, in their privacy policy.

---

## Architecture overview

```
Advertiser
  └── submits campaign (crypto payment, no KYC)
        └── NAI matches campaign to publisher set (local inference)
              └── Publisher serves ad (no tracking script)
                    └── Aggregate impression/click counts logged
                          └── Payout settled on-chain
```

---

## Publisher fraud model

Publishers stake collateral on-chain before joining the network. If fraud is detected:

1. Traffic anomaly flagged by NAI
2. Collateral slashed proportionally
3. Event signed and queryable on-chain

No black-box trust score. No appeals process to a central authority. The chain is the record.

---

## Status

**Pre-launch.** The network is not yet open. We are onboarding publishers and advertisers to a waitlist ahead of the beta.

→ [Join the waitlist](https://noctads.app)

---

## Contribute

This repository is open for review and discussion. If you find an issue with the protocol design, open an issue. If you want to build on NoctAds, open a discussion.

No contributor agreement required. No CLA. MIT licensed.

---

## Contact

Nostr: `npub1wjqgyf5ap862sk47mqq8r63rqjcrkrpkqqx2ftqypjjw2r2hegus3tx0tz`
Email: `info@noctads.app`
