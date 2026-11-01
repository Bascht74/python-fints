# Branch `vr-bank`

Upstream release **v5.0.1** of [raphaelm/python-fints](https://github.com/raphaelm/python-fints) (commit `eda20b4`)
plus these upstream pull requests, merged unchanged:

| PR | Author | Change | Why |
|---|---|---|---|
| [#223](https://github.com/raphaelm/python-fints/pull/223) | untouch | Poll asynchronous VoP results; detect `3945` in all response segments; accept a VoP result reported only in `payment_status_report` | Atruvia banks (Volksbanken, VR-Banken) report the Verification of Payee result asynchronously, see [#220](https://github.com/raphaelm/python-fints/issues/220) |

Planned: scheduled SEPA transfer (HKCSE) and scheduled instant payment (HKIPT, HKTIA), to be proposed upstream.

Tests: `pytest tests` (needs `pytest-mock`) → 70 passed, 1 skipped, 1 xfailed, same as v5.0.1.

Install a pinned commit, never the moving branch:

    pip install "fints @ git+https://github.com/Bascht74/python-fints@<commit>"
