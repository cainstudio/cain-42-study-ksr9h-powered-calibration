# ksr9h-powered-calibration-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001612 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T22:16:39Z |
| Merkle root | `c38627dd33dff3a1ec534d32032d31da6b9cb085428b98259f349ce64453e816` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CALIBRATION_CLOSES_GAP_POWERED** |
| Files | 9 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr9h-powered-calibration-2026-12-01/`.

## Contents

- `KSR9H_HYPOTHESES.json`
- `KSR9H_REPORT.json`
- `KSR9H_REPORT.md`
- `KSR9H_RESULTS.json`
- `KSR9H_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr9h_offline.py`
