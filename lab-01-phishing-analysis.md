# Lab 01 — Phishing Email Analysis

*By Paul Dooley — MS, IT Auditing & Cyber Security, Temple University; former IT Security Analyst, Temple University (vulnerability management, endpoint protection, security awareness).*

> **About this lab:** the message below is a synthetic sample I constructed for training, modeled on real credential-harvesting lures. No real sender, company, or link is involved. The point is the method: given any suspicious email, work the headers before you work the story.

## Objective

Decide, from evidence rather than appearance, whether a "password expires today" email is legitimate — and document the checks so a non-technical employee could repeat them.

## The sample message

```
From: IT Help Desk <helpdesk@company-it-support.example>
Reply-To: support@secure-login-verify.example
Subject: URGENT: Your password expires in 2 hours
Authentication-Results: spf=fail; dkim=none; dmarc=fail

Dear Employee,

Our records show your network password expires today. To avoid
being locked out, verify your credentials immediately:

[ Verify Now ]  -> https://company-login.secure-verify.example/reset

Failure to act within 2 hours will suspend your account.
— IT Help Desk
```

## Steps

1. **Ignore the display name; read the addresses.** The display name says "IT Help Desk," but the sending domain is `company-it-support.example` — not the company's real domain. The `Reply-To` points somewhere else again. Legitimate IT mail comes from the domain you already know.
2. **Check authentication results.** In Gmail: open the message → three-dot menu → *Show original*. In Outlook: *File → Properties* (internet headers). Here SPF **fails** (the sending server is not authorized for that domain), DKIM is **absent** (no cryptographic signature), and DMARC **fails** (the domain's own policy says this mail should not be trusted). Any one of these is a warning; all three together is a verdict.
3. **Inspect the link without clicking.** Hover (or long-press) to reveal the real destination. The button text implies the company login page; the actual URL is a look-alike subdomain on an unrelated domain. Real password resets start from a page you navigate to yourself, never from an email button.
4. **Read for pressure.** A two-hour deadline and a lockout threat are designed to stop you doing steps 1–3. Urgency is itself an indicator.
5. **Verify out of band.** If there is any doubt, contact IT through a channel you already trust — a known phone number or the intranet — never by replying to the message.

## Findings

| Check | Result | Meaning |
|---|---|---|
| Sender domain | Look-alike, not company domain | Impersonation |
| Reply-To | Different domain again | Replies harvested elsewhere |
| SPF / DKIM / DMARC | fail / none / fail | Not authorized, unsigned, policy violated |
| Link destination | Credential-harvest look-alike page | The actual payload |
| Tone | Urgency + lockout threat | Social-engineering pressure |

**Verdict: phishing.** Report it with the mail client's "Report phishing" button (which preserves headers for the security team), then delete it. Do not reply, do not click, do not enter credentials "to see what happens."

## Client takeaway

Three controls would have blunted this before it reached an inbox: **DMARC enforcement** (reject, not just monitor) on the real company domain, **external-sender tagging** so look-alike internal mail is visibly marked, and **phishing-resistant MFA** so a harvested password alone is not enough. Training matters, but it should be the last line, not the only one — this lab is the training piece: five checks, two minutes, no special tools.

## Try it yourself

Find a marketing email in your own inbox, open *Show original*, and locate the SPF, DKIM, and DMARC lines. Legitimate bulk senders pass all three. That contrast — what "good" looks like — is what makes the failures above obvious.
