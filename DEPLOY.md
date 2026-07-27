# zavanteroyaltycorporation.com — deployment notes

Static site for **Zavante Royalty Corporation**, served by **GitHub Pages** on the apex domain
`zavanteroyaltycorporation.com`. Same pattern as the Asset Vault site (`smanogue/getassetvault-site`).

## Why this site exists

It is a **verification requirement**, built 2026-07-27:

1. **Google Play organization account** — Zavante Royalty Corp is the chosen publisher for Asset
   Vault on Android (decided 2026-07-27). Google's org verification wants a public company website,
   and a reported Sept-2026 developer-verification expansion wants it **Search-Console-verified**.
2. **Apple Developer Organization enrollment** — a Zavante Royalty website has been an open
   prerequisite since 2026-06-09 for the pending Apple Individual → Organization app transfer.

## Content decisions (Steve, 2026-07-27) — do not "improve" these without asking

- **Address: city/state only.** No street address published — the San Diego street address on file
  appears to be a home address. Verification relies on the D&B record and Google Payments profile,
  not the website.
- **Singular, not a portfolio.** The site says the company holds **a** pharmaceutical royalty
  interest (confirmed by Steve 2026-07-27). Don't pluralise it back into sounding like a portfolio.
- **"develops and publishes consumer mobile applications" is deliberately present tense** even though
  Asset Vault is currently published on the App Store by Stephen Manogue as an individual. Steve
  accepted this knowingly on 2026-07-27; it becomes accurate once the Play account exists. If Apple's
  or Google's verification ever queries it, that's the explanation.
- **No counterparties or products named.** The royalty business is described generically. CONTEPO /
  fosfomycin, Z1 and Meitheal are **deliberately NOT mentioned** — those agreements may carry
  confidentiality obligations that were not checked. Do not add them without Steve confirming the
  contracts permit public reference.
- **Mobile applications ARE mentioned**, with a link to getassetvault.app, specifically to help
  Google connect the Play developer account to this website.
- Explicitly states the company "does not offer securities or solicit investment" — describing a
  royalty-holding business without that line can read as investment solicitation.

🔴 **BEFORE PUBLISHING: create `info@zavanteroyaltycorporation.com`.** The site's only published
contact is `info@` (chosen 2026-07-27 so Steve's personal address isn't on a public page). In Google
Workspace add it as an **alias** on the existing `smanogue@` mailbox — aliases are free and do NOT
consume a paid seat; creating a new *user* would. **A bouncing contact address is worse than none** —
if a Google or Apple verifier emails it and it fails, that's an active negative signal. Send a test
message to `info@` and confirm delivery before submitting for verification.

✅ **Legal name CONFIRMED 2026-07-27:** "Zavante Royalty Corporation" is the correct listing on the
D&B website. Use this exact form in Play Console and the Google Payments profile — a name mismatch is
a common Google/Apple verification failure.

## Files

| File | Purpose |
|---|---|
| `index.html` | Single-page company site (self-contained CSS, dark-mode aware, no dependencies) |
| `privacy/index.html` | Privacy statement — accurate: collects nothing, no cookies/analytics |
| `CNAME` | `zavanteroyaltycorporation.com` — tells Pages the custom domain |
| `.nojekyll` | Skip Jekyll processing |
| `robots.txt`, `sitemap.xml` | Basic indexability |

No build step, no dependencies. Edit the HTML and push.

## One-time setup

### 1. GitHub repo

Create **`smanogue/zavante-royalty-site`** and push this directory to `main`.

⚠️ **The repo must be PUBLIC.** GitHub Pages from a private repository requires a paid plan.
`getassetvault-site` is public for the same reason. **Never commit anything sensitive here** —
royalty agreements, financials, personal address, credentials.

### 2. Enable Pages

Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch `main`, folder `/ (root)`.
Then set the custom domain to `zavanteroyaltycorporation.com` and, once available (can take up to
24 h), tick **Enforce HTTPS**.

### 3. DNS — Google Cloud DNS (NOT Cloudflare)

The domain's nameservers are `ns-cloud-b1..b4.googledomains.com`, i.e. **Google Cloud DNS** — a
different console from getassetvault.app, which is on Cloudflare.

🔴 **NEVER DELETE the CNAME `w4cwxzkv5767` → `gv-l6gcmv7mt3pcfv.dv.googlehosted.com`.** It looks like
junk but it is Google's domain-verification token and it is LOAD-BEARING for three things at once:
(1) Google Workspace domain verification (i.e. email), (2) **Google Search Console** site verification,
and (3) **Play Console organization website verification**, which sits downstream of Search Console.
Confirmed 2026-07-27: this CNAME alone verified the domain in Search Console — no
`google-site-verification` TXT record was ever needed. Deleting it silently un-verifies all three.

🔴 **DO NOT touch the MX or TXT records.** `zavanteroyaltycorporation.com` runs **Google Workspace
email** (`aspmx.l.google.com` etc., plus an SPF TXT record). Steve's business address
`smanogue@zavanteroyaltycorporation.com` depends on them. As of 2026-07-27 the apex had **no A
record at all**, so everything below is purely additive and cannot affect mail.

Add to the apex (`zavanteroyaltycorporation.com`) — four **A** records:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

Optionally also four **AAAA** records:

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

And one **CNAME** for `www` → `smanogue.github.io.`

(Verified against GitHub's live docs 2026-07-27.)

### 4. Verify in Google Search Console

Add `zavanteroyaltycorporation.com` as a **Domain** property and complete **DNS TXT** verification
in Google Cloud DNS. Adding a TXT record alongside the existing SPF TXT is safe — **add a new
record, do not edit or replace the SPF one.**

## Checks after DNS propagates

```bash
curl -sI https://zavanteroyaltycorporation.com/ | head -3          # expect 200
curl -sI https://www.zavanteroyaltycorporation.com/ | head -3       # expect redirect or 200
curl -s "https://dns.google/resolve?name=zavanteroyaltycorporation.com&type=MX" | head -c 300
```

That last one is the important one: **confirm the MX records still resolve to Google after the DNS
edits.** If they don't, email is down — restore them immediately.

## Still open

- Play requires a **web URL for account-deletion requests**. Asset Vault has in-app deletion (the
  `delete-account` edge function); the web URL is probably better placed on getassetvault.app than
  here, but it hasn't been built yet.
