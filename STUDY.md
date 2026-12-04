# e459m-nonstationary-routing-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The world changed and the colony noticed: CUSUM routing under drift.

| | |
|---|---|
| OMEGA seal | OMEGA-000000776 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T14:12:36Z |
| Merkle root | `25338f72aab6f6205d1a4648328e8aa4299edf39ce3e7de2a66448b6a33b3e82` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NONSTATIONARY_GOVERNED_ROUTING_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e459m-nonstationary-routing-2026-11-28/`.

## Contents

- `E459M_ACCEPTANCE_REGISTRY.json`
- `E459M_DEVIATIONS.json`
- `E459M_EXTERNAL_REVIEW_STATUS.json`
- `E459M_FINAL_REPORT.md`
- `E459M_LIMITATIONS.md`
- `E459M_MANIFEST.json`
- `E459M_NEXT_PLAN.md`
- `E459M_OMEGA_SEAL.json`
- `E459M_PREREGISTRATION.json`
- `E459M_PREREGISTRATION_FREEZE.json`
- `E459M_PUBKEY.pem`
- `E459M_PUBLIC_SUMMARY.md`
- `E459M_RUN_REPORT.json`
- `E459M_SIGNED_BODY.json`
- `E459M_TAMPER_RESULTS.json`
- `E459M_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e459m_offline.py`
