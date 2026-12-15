<p align="center">
  <img src="docs/assets/banner.svg" alt="Checkout.com · From tap to payout" width="100%">
</p>

<p align="center">
  <a href="https://jun-yap-cko.github.io/payment-and-lifecycle-enhancement-onboarding/"><img alt="Open the live page" src="https://img.shields.io/badge/OPEN_THE_LIVE_PAGE-186AFF?style=for-the-badge&labelColor=272932"></a>
  <a href="../../actions/workflows/deploy-pages.yml"><img alt="Deploy to GitHub Pages" src="../../actions/workflows/deploy-pages.yml/badge.svg?branch=main"></a>
</p>

# From tap to payout

An interactive, single-page architecture map for new joiners and show-and-tells. It follows one card payment from the customer to the merchant's bank account, and shows where our team's services fit in: **Vault and Tokens, Card Metadata, Network Tokens, the Real-Time Account Updater and Digital Wallets**.

> [!NOTE]
> Grey "other team" boxes on the map (payments, processing, settlement, pricing) are deliberately simplified. Treat their names and boundaries as approximate.

---

## What's on the page

| Section | What you can do |
|---|---|
| **The map** | Click any service or data-store box for what it does, why the business cares, what it connects to, its repos and stack. |
| **Scenarios** | Step through *New card payment*, *Apple Pay or Google Pay*, *Subscription on a saved card*, *Behind the scenes* and *Highlight our team*, with ← → keys or the buttons. |
| **Our five products** | One card per product; each lights up its services on the map. |
| **How the money moves** | Authorisation → capture → clearing → settlement → payout, with typical timings. |
| **Glossary** | PAN, BIN, network token, DPAN, cryptogram, ABU / VAU, CIT / MIT, interchange and more. |

## Our products at a glance

| Product | One line | Main repos |
|---|---|---|
| **Vault and Tokens** | Stores saved cards and swaps raw card data for tokens. | `gateway-vault`, `vault-portal`, `vault-cards-api`, `vault-tokens-api` |
| **Card Metadata** | Knows what a card is from its first digits. | `vault-cardmetadata-api`, `vault-cardmetadata-loader`, `vault-cardmetadata-sftp` |
| **Network Tokens** | Replaces card numbers with self-updating scheme tokens. | `vault-network-tokens-api`, `vault-network-token-requestor` |
| **Real-Time Account Updater** | Refreshes saved cards before a payment fails. | `vault-rtau-api`, `vault-rtau-onboarding`, `vault-rtau-events` |
| **Digital Wallets** | Decrypts Apple Pay, Google Pay and Samsung Pay tokens. | `wallet-applepay`, `wallet-googlepay`, `vault-apme-api` |

---

## Repository layout

```text
.
├── site/
│   └── index.html                 # the whole page: HTML, CSS and JS in one file
├── docs/assets/                   # README branding: banner and logo lockups
└── .github/workflows/
    └── deploy-pages.yml           # builds, deploys site/ to GitHub Pages, tags the release
```

## Editing the page

1. Edit `site/index.html`. The content lives in plain arrays near the bottom of the file:
   `N` (boxes), `DB` (data stores), `E` (arrows), `S` (scenarios), `PRODS`, `TL` and `GL`.
2. Preview by opening the file in a browser. There is no build step.
3. Open a pull request into `main`.

## Deploying

| Trigger | What happens |
|---|---|
| **Merge or push to `main`** | The workflow runs automatically and publishes `site/` to GitHub Pages. |
| **Manual run, any branch** | **Actions → Deploy to GitHub Pages → Run workflow**, pick the branch, run. |

## Releases

Every deploy from `main` is a release. After the page is live, the workflow tags the commit and creates a GitHub release with generated notes. The version is also stamped into the page footer.

| Commit message on `main` contains | Next version (from `v1.4.2`) |
|---|---|
| nothing special | `v1.4.3` (patch) |
| `[minor]` | `v1.5.0` |
| `[major]` | `v2.0.0` |

For a squash merge, put the marker in the PR title. The first release is `v1.0.0`.

- **Source:** the footer in `site/index.html` holds `<span id="appver">dev</span>`. Leave it as `dev`, because the workflow replaces it at build time. If the placeholder is missing, the build fails.
- **Branch previews:** a manual run from another branch shows `branch@sha` and creates no tag.
- **Re-runs:** re-running a commit that is already tagged keeps its version.
- **Failed deploys:** a failed deploy creates no tag.

> [!IMPORTANT]
> GitHub Pages hosts one site per repository. A manual deploy from a feature branch replaces the live page until the next deploy from `main`.

> [!WARNING]
> A GitHub Pages site is reachable by anyone with the URL, even when the repository is private, unless your plan supports private Pages. Keep secrets, account IDs and customer data out of `site/`.

---

## Brand

Styled with the Checkout.com master brand document system.

| Token | Hex | Used for |
|---|---|---|
| Blue 1 | `#186AFF` | Our team's services, links, active flow |
| Blue 5 | `#CFE5FF` | Our team's box fill, step and "why" callouts |
| Off Black | `#272932` | Text, outside-party outlines |
| Off White | `#F4F2F2` | Page background |
| Grey 1 | `#E8E6E6` | Other teams' boxes, hairlines |

Type: **Roboto Mono** in capitals for headings and labels, **Inter** for body copy.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
    <img src="docs/assets/logo-light.svg" alt="Checkout.com" width="180">
  </picture>
</p>
