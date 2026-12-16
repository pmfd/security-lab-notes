# Lab 02 — MFA Rollout Planning

*By Paul Dooley — MS, IT Auditing & Cyber Security, Temple University; former IT Security Analyst, Temple University.*

> **About this lab:** a planning exercise based on a synthetic 250-employee company. No real organization is involved. The point is the method: MFA fails on people and process far more often than on technology.

## Objective

Design a multi-factor authentication rollout that actually reaches 100% adoption — without locking out the warehouse, the executives, or the one employee who still uses a flip phone.

## The scenario

- 250 employees: 180 office/remote (Microsoft 365), 50 warehouse (shared workstations, no company phones), 20 field sales (mobile-first)
- Current state: passwords only; VPN and email exposed to the internet
- Constraint: no new headcount; help desk is two people

## Steps

1. **Inventory every sign-in path first.** Email, VPN, CRM, payroll, the legacy app nobody owns. MFA on email alone leaves the VPN as the soft door — attackers use the path you forgot.
2. **Pick factors people will actually use.** Authenticator app (push with number matching) as default; hardware security keys for executives, IT admins, and finance; SMS only as a temporary fallback with an expiration date, because SIM-swap attacks make it the weakest factor.
3. **Solve the shared-workstation problem.** Warehouse staff get hardware keys or badge-tap sign-in — anything tied to a personal phone will be shared, written down, or bypassed.
4. **Pilot with the hard cases, not the easy ones.** Ten users: one executive, two warehouse, two field sales, five office. If the pilot only includes IT staff, you learn nothing.
5. **Use conditional access to cut friction.** Require MFA for new devices, unusual locations, and sensitive apps — not every sign-in from a managed laptop on the office network. Friction is what makes users demand exceptions.
6. **Plan the lockout path before launch.** Temporary access passes issued by the help desk with manager approval and a 4-hour expiry; every issuance logged. The recovery process is where social engineering attacks land.
7. **Communicate in waves.** Two weeks of notice, one-page setup guide with screenshots, office hours during rollout week, then enforcement. Surprise enforcement day is how you get 80 help-desk tickets by 9 a.m.

## Findings

| Risk | Where it hides | Mitigation |
|---|---|---|
| MFA fatigue attacks | Push approvals with no context | Number matching; show app/location in prompt |
| SIM swap | SMS fallback | Time-box SMS; move users to app/keys |
| Help-desk social engineering | Account recovery | Manager-approved temporary passes, logged |
| Exception creep | "Just this once" exclusions | Exceptions expire in 30 days, reviewed monthly |
| Forgotten sign-in paths | Legacy VPN, old webmail | Inventory first; block legacy auth protocols |

## Client takeaway

MFA is the single highest-value control most companies can deploy — it stops the majority of credential-based attacks, including the phishing in Lab 01. But the technology is 20% of the project. The other 80% is inventory, factor choice per workforce type, a recovery process that can't be sweet-talked, and enforcement that doesn't punish people for working. Budget for hardware keys for the people who need them; they're cheaper than one incident.

## Try it yourself

Check your own accounts: email first, then banking, then anything with a saved payment method. Turn on authenticator-app MFA wherever it's offered, and save the recovery codes somewhere that isn't a screenshot in your photo roll.
