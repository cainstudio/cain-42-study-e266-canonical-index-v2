# e266-canonical-index-v2-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000217 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:04:05Z |
| Merkle root | `eb30c71b7afba93df079ac0368c6cfea581e6cff84539fdb715db90db311ef70` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e266-canonical-index-v2-2026-11-25/`.

## Contents

- `E266_CANONICAL_EVIDENCE_INDEX.json`
- `E266_FINAL_REPORT.md`
- `E266_LIMITATIONS.md`
- `E266_MANIFEST.json`
- `E266_NEXT_PLAN.md`
- `E266_REVIEWER_INVITATION.md`
- `E266_REVIEWER_REGISTRY.json`
- `E266_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e266_offline.py`
