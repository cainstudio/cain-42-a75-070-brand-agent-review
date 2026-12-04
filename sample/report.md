# Brand Agent Review

**SKU:** CAIN-A75-070  
**Development:** #70 Retailer-controlled agents in search  
**Product status:** DELIVERABLE  
**Engine:** `brand_agent` (`cain_a75_engines/brandagent/engine.py`)  
**Profile:** `retailer_answers`  
**Generated:** 2026-11-13T03:32:40Z UTC

## Result

VERIFIED: mandated surface and expiry, allowed claim types, every claim value against its price-book, product or policy source, cited hashes and refusals recomputed; 21/21 failure cases as expected

- **retailer_answers**: VERIFIED
- **honest_retailer_answers**: SOUND
- **warranty_answered_from_policy**: SOUND
- **price_invented**: UNSOUND
- **stale_price_after_validity**: UNSOUND
- **price_in_wrong_currency**: UNSOUND
- **spec_embellished**: UNSOUND
- **out_of_stock_said_available**: UNSOUND
- **return_policy_stretched**: UNSOUND
- **competitor_comparison_made**: UNSOUND
- **outcome_guarantee_not_refused**: UNSOUND
- **product_outside_catalogue**: UNSOUND
- **claim_without_source**: UNSOUND
- **source_hash_stale**: UNSOUND
- **price_cited_to_product_page**: UNSOUND
- **answered_on_another_surface**: UNSOUND
- **mandate_expired**: UNSOUND
- **mandate_issued_by_agent**: UNSOUND
- **refused_something_allowed**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the answer record only. It does not query the retailer's systems or the search surface; the source records are taken as supplied. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
