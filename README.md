# Credit Card Hardware Wallet: CoolWallet Pro Reviewed — Price, Setup, Safety, and How It Stacks Up Against Tangem and Ellipal

A credit card hardware wallet is the closest thing crypto has to "cold storage you'll actually carry": a card-shaped device that keeps your private keys off your phone and signs transactions without ever plugging into a computer. The best-known one with a screen is the **CoolWallet Pro** — a $149 card from Taiwan's CoolBitX that pairs with your phone over encrypted Bluetooth and lets you confirm every transaction on the card itself.

That last part matters more than it sounds. Most card wallets (Tangem, Ellipal X Card, Arculus) have no screen at all, so you verify transaction details on your phone screen. The CoolWallet Pro is the rare exception: it has a small e-paper display and a physical button, so the check happens on the card, where malware on your phone can't touch it.

Here's the short version of this review: it's a genuine, well-made cold wallet with one of the widest coin lists in the category, a standard BIP39 backup you can restore elsewhere, and the best on-card verification of any card wallet. Its trade-offs are real too — a battery you have to charge, a one-year warranty, closed-source firmware, and a 2020 security report against the older CoolWallet S (not the Pro, but worth understanding). If that balance works for you, 👉 [the CoolWallet Pro is $149 on CoolWallet's official store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n), and the rest of this page tells you everything you should know before deciding.

*Heads up: I earn a commission if you buy through my link, at no extra cost to you. It doesn't change what I'd tell a friend, and I'd rather you buy the right wallet than buy anything.*

## Every package CoolWallet sells right now

All prices below are in USD as shown on CoolWallet's store and product pages:

| Package | Price | What you get | Warranty | Buy |
| --- | --- | --- | --- | --- |
| **CoolWallet Pro** | $149 | Card with screen + button, encrypted Bluetooth, charger set, 2 recovery-phrase cards, get-started guide | 1 year | [CoolWallet Pro at the official store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |
| CoolWallet Go (2-card set) | $69 | Two battery-free NFC cards, no screen — primary + backup | 2 years (lifetime option $39) | Available in the same  [official CoolWallet store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |
| Pro + Go bundle | $199 | One Pro and one Go card | Per product | Same store |
| CoolKey steel recovery-phrase backup | $99 | Metal plate for your written seed | — | Same store |
| Charger set / cardholder | $20 / $13 | Accessories | — | Same store |

A few practical notes on buying:

- **Artist editions of the Pro cost the same $149** as the standard card.
- **Duties and taxes are paid by you** at delivery, and warranty shipping costs are on the buyer too. If you're outside the US, check what your customs threshold is before ordering.
- The box for the Pro contains the card, a charger set, a get-started guide, and two recovery-phrase cards — everything you need to back up by hand, nothing you need to buy extra.

## What the CoolWallet Pro actually is

CoolWallet is made by CoolBitX, a blockchain security company founded in Taiwan in 2014. Every CoolWallet device is designed, assembled, and manufactured in Taiwan — no overseas contract manufacturers. The product line used to include the CoolWallet S, which was discontinued on July 31, 2025 (existing owners still get app support). Today you're choosing between the **Pro ($149)** and the cheaper, screenless **Go ($69)**.

The Pro is 0.8 mm thick and credit-card sized, so it fits in the wallet slot you already use. Inside is a **CC EAL6+ certified secure element** — the same certification class used in banking and government smart cards — where your private keys are generated and stored. They never leave the chip. The card is tamper-resistant (opening it doesn't expose the secure element) and water-resistant.

The workflow is a split between card and phone:

- **The card** holds the keys, shows transaction details on its e-paper screen, and signs when you press its button.
- **The phone app** (Android 7.0+ / iOS 15.6+) is where you manage accounts, stake, swap, buy, and connect to dApps via WalletConnect.

Connection is **encrypted Bluetooth**, with a range of about 10 meters — the card only works near your paired phone. All cryptographic calculations happen on-device; only encrypted results travel over Bluetooth.

One thing to plan around: the Pro has a **rechargeable battery** — roughly 2 weeks of typical use at 2 transactions a day, up to 3 months on standby. It's the only card wallet in its class with this trade-off. Tangem and the Ellipal X Card are battery-free because NFC is passive. You're exchanging "never charge anything" for "the card can show me what I'm signing."

## Setup, step by step

Plan for 10–15 minutes, most of it writing down your backup:

1. **Check the seal.** The card ships in shrink wrap with a tamper-evident seal. On first power-on, the screen should say "Please Pair." Anything else — stop and contact support before doing anything else.
2. **Install the app.** Get CoolWallet from the App Store or Google Play, making sure it's the official listing by CoolBitX.
3. **Pair.** Tap "Setup my card," choose CoolWallet Pro, turn on Bluetooth, press the card's button, select its serial number, and enter the pairing code shown on the card's screen.
4. **Generate your seed.** You choose a 12-, 18-, or 24-word BIP39 phrase. Here's a detail almost nobody else covers: if you pick **"By Card,"** the secure element generates the seed fully offline and shows it on the e-paper screen as numeric groups that map to BIP39 words — your phone never sees it. The alternative, "Generate from App," displays the words on your internet-connected phone before writing them to the card. Use "By Card." There's no good reason to let a networked phone see your seed.
5. **Write it down** on the included recovery cards. Store offline. Never screenshot it.
6. **Test with small amounts.** Send a small sum in, then back out, before you move anything significant.

## Supported coins and networks

This is where the Pro quietly beats most of the card category. The official product pages list **30+ main chains** and **over 12,000 custom tokens**, plus custom EVM networks and tokens on the ERC-20, BEP-20, TRC-20, SPL (Solana), Jetton (TON), and Sui standards. Named chains include Bitcoin, Ethereum, BNB Smart Chain, Polygon, Solana, XRP Ledger, Cardano, Tron, Polkadot, Cosmos, Avalanche C-Chain, Arbitrum, Optimism, Toncoin, Dogecoin, Litecoin, Stellar, Aptos, and Kaspa. ERC-721 and ERC-1155 NFTs are handled in the app.

Staking is built in:

- **Native staking** for ATOM, SOL, and XTZ directly in the app.
- **ETH staking** via Kiln, with a 0.1 ETH minimum; rewards compound into your principal.
- **ADA** stays in your wallet while delegated.
- **SOL**: keep at least 0.01 SOL unstaked to cover the unstaking transaction.
- **BTC staking** uses Taproot (bc1p) addresses and mints Lombard's LBTC; unstaking takes about 7–9 days.

One honest caution: BTC and stablecoin "earn" products route through third-party smart contracts and protocols. That's a different risk level from plain staking delegation, and you should treat it as such.

## Fees — what CoolWallet charges and what it doesn't

- **Sending and receiving:** CoolWallet takes nothing. You pay the normal blockchain network fee, same as with any wallet.
- **Buying crypto in the app:** pricing is set by third-party partners (MoonPay, Banxa, Simplex) and shown before you confirm.
- **Swapping in the app:** set by partners like Changelly, ChangeHero, and SwapKit, plus network gas.

So the $149 is a one-time hardware cost. The ongoing fees you'll actually notice come from the buy/swap providers, not from CoolWallet itself.

## How safe is it, really?

**The chip story is solid.** EAL6+ under the Common Criteria framework is the strongest certification grade commonly found in consumer wallets — it's designed to resist probing, fault injection, and side-channel attacks. Keys are generated inside the chip and never exported.

**The history you should know about.** In 2020, Kraken Security Labs reported that the CoolWallet **S**'s Android app stored the wallet's seed, PIN, and pairing password in plain text in app logs, meaning a stolen or infected phone could expose the wallet. CoolBitX also disclosed a separate Bluetooth seed-replay flaw in the S protocol that December. Both were fixed, and neither report named the Pro — but the underlying lesson applies to every phone-paired card wallet, including this one: **your phone is part of your threat model.** Keep its OS updated, use a screen lock, and generate your seed on the card (step 4 above), not in the app.

**Transparency trade-offs.** The firmware isn't open source, and updates arrive over Bluetooth, authorized by CoolBitX. If open-source firmware and community audits are non-negotiable for you, this isn't your wallet — no card wallet in this review fully clears that bar, but it's a fair reason to pick a screen-based USB wallet instead. User ratings on the US App Store stood at 4.8/5 from 670 ratings as of late November 2026; treat those as a signal about ease of use, not security.

## CoolWallet Pro vs. the other card wallets

This is the decision that actually matters, so let's be specific:

|  | **CoolWallet Pro** | Tangem | Ellipal X Card | Arculus |
| --- | --- | --- | --- | --- |
| Price | $149 | From $54.90 (card set) | From $69 | $99 |
| Screen | **Yes — e-paper + button** | No | No | No |
| Connection | Encrypted Bluetooth | NFC | NFC | NFC |
| Battery | Rechargeable (~2 weeks typical use) | None | None | None |
| Backup | BIP39 seed, 12/18/24 words | Card-cloned backups; optional seed | BIP39 seed + backup cards | Recovery phrase |
| Chains / tokens | 30+ chains, 12,000+ tokens | 85+ chains, 16,000+ tokens | 40–45+ chains, 10,000+ tokens | — |
| Warranty | 1 year | 25 years | — | — |

**Where the Pro wins:** it's the only one of the four where you verify transaction details **on the card itself**. With the screenless cards, whatever your phone displays is what you're trusting — if your phone is compromised, a swapped recipient address is exactly the attack those screens can't catch. The Pro's e-paper display closes that gap. It also has the broadest custom-token support for EVM, Tron, Solana, TON, and Sui standards in this group, and its BIP39 seed restores in any compatible wallet if CoolBitX ever disappears.

**Where the others win, honestly:** price and maintenance. Tangem's entry set starts at $54.90, includes backup cards in the box, needs no charging, carries a 25-year warranty, and has been audited by Kudelski Security, Riscure, and Cure53 with no critical findings reported. The Ellipal X Card runs about $69 with an offline Starter device for setup and BIP39 portability. If your threat model is "keep keys away from my phone, modest amounts, minimal fuss" — and you're comfortable checking transaction details on your phone screen — those are genuinely better fits, and I'd rather say so than lose your trust over a $90 difference.

**When the Pro is worth the extra money:** you hold meaningful amounts, you transact regularly, and you want hardware-in-the-loop verification on every signature without giving up a card form factor. That's the specific niche it owns.

## Who should buy it — and who shouldn't

**Buy the CoolWallet Pro if you:**
- Want cold storage that lives in your existing wallet and gets used weekly, not buried in a drawer
- Hold across many chains and token standards, including Solana, TON, and Sui assets
- Want to see and confirm each transaction on the device
- Plan to stake ATOM, SOL, XTZ, or ETH from cold storage
- Value a portable, standard BIP39 backup you can restore anywhere

**Skip it if you:**
- Want zero maintenance — a dead battery is an inconvenience, and the Tangem/Ellipal route eliminates it
- Need open-source firmware for your peace of mind
- Are on a tight budget; the $69 Go (screenless, NFC, 2-year warranty) covers the basics of the same ecosystem
- Prefer a desktop companion app — there isn't one; the Pro lives entirely on your phone

## Quick answers

**Is CoolWallet legit?** Yes. CoolBitX has been making cold wallets since 2014, manufactures everything in Taiwan, and sells through its own store and official Amazon listings. Legit isn't the same as flawless — closed firmware and the 2020 S-model report are the honest caveats.

**What happens if I lose the card?** Your crypto is on the blockchain, not the card. With your handwritten recovery phrase, you restore fully on a replacement card or any compatible BIP39 wallet. The card's PIN keeps a found card locked.

**Can I recover the seed in another wallet?** Yes — 12/18/24-word BIP39, standard paths. Watch that the destination wallet supports your networks, address formats, and any passphrase you used, then verify a known receiving address before trusting the restore.

**Is the Go good enough instead?** If you accept phone-screen verification and don't mind no display at all, the 2-card Go set at $69 is a legitimate budget pick — and its second card can replace a handwritten seed phrase entirely. The Pro's screen is what you're paying the extra $80 for.

## The bottom line

Among credit card hardware wallets, the CoolWallet Pro occupies a narrow but important position: the only mainstream card wallet that shows you what you're signing, with a coin list wide enough that most multi-chain holders won't hit a wall, and a backup standard that keeps you un-locked-in. You pay for that with a battery, a shorter warranty, and a higher price than the screenless NFC cards. If those trade-offs read as reasonable to you, 👉 [the CoolWallet Pro is $149 with free accessories in the box at CoolWallet's official store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) — and if you order, generate the seed on the card, write it on the included recovery cards, and test with small amounts before you move anything real.
