# Human verification as a browser-held credential

A demo that issues a privacy-preserving verifiable credential into a wallet in the user's own browser. The credential lets someone prove they are a **real, unique human over 18** — without revealing who they are, their exact age, or anything else underneath.

## What it demonstrates

A normal age or identity check hands over far more than the question requires. To prove you're over 18, you show an ID that also exposes your name, address, exact date of birth, and document number — and whoever checked it now holds all of that.

This flips the model. Verification happens once; the result is minted as a credential the **user holds**; and every later use discloses only the specific claim a relying party actually needs — "real, unique, 18+" — and nothing beneath it.

It's selective disclosure and data minimization made concrete: the user keeps the credential, the relying party gets a yes/no on exactly one question, and no one accumulates a profile in between.

## How it works

1. **Verify once.** A passive human-verification check establishes that the holder is a real, live, unique person.
2. **Issue to the wallet.** The result is issued as a verifiable credential and stored in the user's browser wallet — held by the user, not a central server.
3. **Present selectively.** When a site or app asks "is this a real human over 18?", the wallet presents a proof of just that claim. Identity and exact age stay with the user.

## Why it's privacy-preserving

- **Data minimization** — proves the claim, not the identity behind it. "Over 18," never the birthdate.
- **User-held** — the credential lives in the user's wallet; there is no central store to breach, subpoena, or repurpose.
- **Consent at the point of use** — the user decides, per interaction, what to reveal.
- _[Optional — keep only if true of your build: **Unlinkable presentations** — repeated uses can't be correlated back into a single trackable identifier.]_

## Running it

_[Fill in the real stack and commands — framework, install step, run step.]_

---

_Part of a set of demos on privacy-preserving identity and human custody. See also: human custody of AI agents, W3C privacy-preserving biometrics, and the Trust over IP zero-knowledge-proof task force._
