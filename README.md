# Flippening.money

Landing page for **Flippening.money**, an options vault on [Derive](https://www.derive.xyz) that earns ETH from BTC volatility.

Live site: <https://www.flippening.money>

## What the product does

Flippening.money is a non-custodial vault for ETH holders. Each week it:

1. Sells BTC call options 2% out of the money, sized to the dollar value of the vault's ETH, which backs them as collateral.
2. Collects the option premiums in USDC.
3. Swaps the USDC for more ETH when the calls expire worthless.

If BTC rises above the strike, the calls lose money. Gains on ETH usually offset that loss. A sharp BTC rally while ETH stays flat can still cost more than the premiums earned. The page's "What can go wrong" section lists the risks in full.

The vault itself runs on Derive at <https://app.derive.xyz/vaults/124028>. This repository holds only the marketing site.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The whole site: markup, CSS in a `<style>` block, and a small inline script. |
| `favicon.svg` | Browser tab icon: the ETH diamond on a yellow tile. |
| `CNAME` | Custom domain for GitHub Pages (`www.flippening.money`). |

There is no build step, package manager or framework.

## Previewing locally

Open `index.html` in a browser, or serve the folder so paths resolve the same way they do in production:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Fonts load from Google Fonts, so the page needs a network connection to render as intended.

## Deploying

GitHub Pages serves the site from the root of the `main` branch. Pushing to `main` publishes the change, usually within a couple of minutes. HTTPS is enforced on both `flippening.money` and `www.flippening.money`.

Keep the `CNAME` file. If it is deleted or renamed, Pages drops the custom domain.

## Editing the page

**Sections.** Each section of `index.html` starts with an HTML comment and has an `id` that the nav links to.

| Section | `id` | Content |
|---|---|---|
| Hero | `top` | Headline, deposit button, strategy status card |
| How it works | `how` | BTC price chart and the four steps |
| Compare | `compare` | Table against long ETH / short BTC perps and plain holding |
| Scenarios | `scenarios` | Markets where the strategy works or hurts |
| Risks | `risk` | "What can go wrong" list |
| FAQ | `faq` | Questions as `<details>` accordions; the withdrawal entry is commented out until filled in |
| Call to action | `start` | Closing deposit button over an animated backdrop |

**Design tokens.** Colors, font stacks, gutters and corner radii are CSS custom properties in the `:root` rule at the top of the `<style>` block. Change them there rather than in individual rules. Outfit sets the hero headline, Newsreader the section headings and Inter the body text.

**External links.** Search for these when they change, because they appear in more than one place:

- The Derive vault link (`app.derive.xyz/vaults/124028`) is on the hero button and the closing call to action.
- The Telegram invite (`t.me/...`) is on the "Join our Telegram" button in the nav.

**Quoted rates.** The comparison table and the risk list quote a 90% average premium APR and a 2% ETH staking APR. The page does not compute these. They depend on Derive and staking rates, so check them whenever the copy is updated.

**BTC price chart.** The chart under "How it works" is a hand-written SVG. The solid line is real BTC history up to 3 December 2026, and the dotted line after it is invented for illustration. To extend the history, edit the path coordinates and the chart's `aria-label`, which describes the same data for screen readers.

**Commented-out blocks.** Earlier ideas are kept as HTML comments: an announcement bar, an ETH/BTC ratio chart, a row of counters, alternative hero copy and extra risk items. The inline script still animates the counters (`#days` and `#prem`) if that block is restored.

**Motion.** The scroll reveal and the pill animation behind the closing call to action both switch off when the visitor's system requests reduced motion. New animations should respect the same setting.

## Disclaimer

Nothing on the site or in this repository is investment, legal or tax advice. Selling options can lose money, including more than the premiums collected. Keep the risk section and the footer disclaimer when editing the page.
