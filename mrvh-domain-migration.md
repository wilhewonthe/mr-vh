# MRVH Domain Migration Plan: Ionos -> Cloudflare

## Owner & Context
- Owner: Gregory Van Hoesen (Mr. vH / panic/wilhewonthe)
- Registrar: Ionos (to be exited)
- Target DNS: Cloudflare
- Local Assets: /home/panic/Projects/mr-vh/
- Domains: mrvh.ONLINE, mrvh.ORG, mrvh.INFO, mrvh.STORE

## Project Inventory (Local)

| Project | Path | Focus | Primary Domain Fit |
|---------|------|-------|-------------------|
| Operation Leviathan | ~/Projects/mr-vh/projects/leviathan/ | 48V off-grid expedition rig | mrvh.ORG (institutional/engineering) |
| Panic Trader v.9 | ~/Projects/mr-vh/projects/panic-trader/ | Autonomous quant paper trading | mrvh.STORE (compute/product) |
| Closet AI | ~/Projects/mr-vh/projects/closet-ai/ | TBD | mrvh.ONLINE (consumer-facing) |
| Master Deck / Index | ~/Projects/mr-vh/index.html | Portal/Command Deck | mrvh.INFO (documentation/hub) |

## Migration Steps (Owner Action Required)

### Step 1: Cloudflare Zone Setup
- [ ] Create Cloudflare account (if not exists)
- [ ] Add zone for mrvh.ORG (primary)
- [ ] Add zones for mrvh.ONLINE, mrvh.INFO, mrvh.STORE
- [ ] Capture CF-assigned nameservers per zone

### Step 2: Ionos Nameserver Replacement
- [ ] Log into Ionos client portal (you are already logged in)
- [ ] Navigate to Domain Management for each of the 4 TLDs
- [ ] Replace Ionos nameservers with Cloudflare nameservers
- [ ] Confirm propagation (can take up to 48 hours, usually <1 hour)

### Step 3: DNS Record Mapping
- [ ] Point @ (apex) and www to hosting IP / Cloudflare Pages / static host
- [ ] Configure SSL/TLS encryption mode (Full or Full Strict recommended)
- [ ] Set up page rules for projects (e.g., mrvh.org/projects/leviathan/)

### Step 4: Local Asset Deployment
- [ ] Deploy static HTML/JS assets to Cloudflare Pages or origin host
- [ ] Verify /assets/fonts/, /js/three.min.js, /js/OrbitControls.js paths resolve
- [ ] Confirm cross-project links (leviathan <-> panic-trader) work

### Step 5: Ionos Exit Verification
- [ ] Confirm DNS no longer resolves via Ionos nameservers
- [ ] Cancel Ionos DNS/hosting services if no longer needed
- [ ] Confirm email/MX records (if any) are preserved at Cloudflare

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| DNS propagation delay | Site downtime | Perform migration during low-traffic window; keep TTL low before cutover |
| MX record loss | Email disruption | Export existing MX/TXT records from Ionos before NS swap |
| Asset path breakage | 404s on fonts/JS | Verify /assets/ and /js/ paths resolve after deployment |
| SSL misconfig | Browser warnings | Use Cloudflare Full Strict with valid origin cert |

## Next Immediate Action
Provide the **Cloudflare-assigned nameservers** for mrvh.ORG (or all 4 zones) so I can validate the exact DNS records to swap at Ionos.
