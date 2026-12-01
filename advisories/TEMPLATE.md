---
id: ACK3-YYYY-NNN
title: <Short weakness> in <Product>
status: published            # published | updated | withdrawn
cve: CVE-YYYY-NNNNN
cwe: [CWE-NNN]
cvss:
  version: "3.1"
  vector: CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_
  score: 0.0
  severity: <None|Low|Medium|High|Critical>
vendor: <Vendor>
product: <Product>
affected: "< X.Y.Z"           # every version before the fix
fixed: "X.Y.Z"
reported: YYYY-MM-DD         # date the vendor received the finding
fix_released: YYYY-MM-DD
published: YYYY-MM-DD
credit: ack3 (ACK3 LTD)
---

# ACK3-YYYY-NNN: <Short weakness> in <Product>

| | |
|---|---|
| **CVE** | [CVE-YYYY-NNNNN](https://www.cve.org/CVERecord?id=CVE-YYYY-NNNNN) |
| **Product** | <Product> (<platforms / editions>) |
| **Affected** | all versions before X.Y.Z |
| **Fixed in** | X.Y.Z |
| **Severity** | <Severity> — CVSS 3.1 <score> (`<vector>`) |
| **Weakness** | CWE-NNN: <CWE name> |

## Summary

One paragraph a non-specialist can follow: what an attacker can do, to whom,
and under what condition. No exploit steps here.

## Impact

Who is affected and what they lose (for example: data of one tenant readable by
another). State preconditions plainly
(user interaction, configuration, attacker position).

## Technical details

Enough for a defender to verify the issue and the fix: the component, the
missing check, the vulnerable flow. A minimal proof of concept is fine once the
fix has shipped; no weaponised tooling.

## Remediation

Update to X.Y.Z or later. How users check their version; workarounds, if any.

## Timeline

| Date | Event |
|---|---|
| YYYY-MM-DD | Reported to the vendor |
| YYYY-MM-DD | Vendor confirmed |
| YYYY-MM-DD | CVE ID reserved |
| YYYY-MM-DD | Fix released in X.Y.Z |
| YYYY-MM-DD | Advisory published |

## Credit

Discovered by ack3 (ACK3 LTD) during a security review commissioned by the vendor.

## References

- Vendor release notes / changelog: <link>
- CVE record: https://www.cve.org/CVERecord?id=CVE-YYYY-NNNNN

## Revision history

| Date | Change |
|---|---|
| YYYY-MM-DD | Initial publication |
