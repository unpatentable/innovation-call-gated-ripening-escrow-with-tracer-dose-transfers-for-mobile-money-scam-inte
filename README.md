# Call-Gated Ripening Escrow with Tracer-Dose Transfers for Mobile Money Scam Interception

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Financial Inclusion](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=financial-inclusion)

---

### Why We Invented This Technology
Mobile money is the main financial account for the poor: Sub-Saharan Africa alone has roughly 1.1 billion registered accounts moving over US$1 trillion a year, according to GSMA figures relayed second-hand. Social-engineering and SIM-swap fraud drains it: providers surveyed report social engineering (88%) and SIM swap (79%) among their top fraud types and rate the customer harm as severe, and one unverified press estimate puts African losses above US$4 billion a year. For a household living on a few dollars a day, one drained wallet can wipe out school fees, seed money or a medical buffer. If nothing changes, fear of scams pushes people back to cash, which undermines digital wages, remittances, credit, insurance and government transfers that all ride on the same rails. This is newly addressable because fraud-detection and speech models can now run on cheap handsets, SIM toolkits or at the network edge, while AI voice cloning and scripted scam call centres are making the attack side worse.

### The Innovation
## Abstract
A ledger-and-signalling method for mobile money that replaces the allow/block decision on a risky transfer with a two-part delivery. A small "tracer dose" settles instantly to cover urgent need. The remainder ripens in a transit sub-ledger on a clock that advances only while the network measures the sender as free of calls with unfamiliar numbers, borrowing gated acquisition and washout from biomedical measurement. The recipient wallet's reaction to the tracer is scored by a sequential probability ratio test that sets how much quiet time is required. A spoken "second look" and missed-call recall need no literacy, airtime or handset software. The same state machine covers SIM re-issue, so a takeover cannot drain a wallet.

## Background & Prior Work
Existing defences act at one instant or on a wall clock. GSMA Open Gateway's Scam Signal API lets a bank ask an operator, at payment initiation, whether the payer is on a call, with its direction and duration; the bank then decides whether to warn, challenge or block. Vendor guidance describes capping a first transfer to a new payee and fixed review holds, and at least one bank is reported to hold new-payee payments for a day. Operators expose SIM-swap recency so wallets can restrict access after re-issue, with holds of up to 48 hours cited as practice. M-Pesa's Hakikisha shows the recipient's name before confirmation.

The gaps are specific. Point-in-time call checks miss hang-up-then-send scripts common on feature phones. Fixed timers can expire while the victim is still being coached. Freezes block genuine urgent payments, and text warnings fail non-readers. None of the items found uses call state to meter the release clock, or the recipient's reaction to a partial release as a measurement.

## Competitive Landscape & Strategic Edge
Fraud-platform vendors (FICO, Featurespace, Oscilar, Sardine) and operator API programmes compete on better risk scores that feed the same three actions: allow, hold, block. Mobile money operators such as Safaricom, MTN and Airtel rely on name display, reversal hotlines and post-swap restrictions. The blind spot is treating the hold as dead time. In measurement science, the interval after a stimulus is where the signal is collected. Here the hold becomes an instrument: it meters the sender's exposure to unfamiliar callers and observes the recipient under a controlled stimulus. Because everything runs in the ledger and core network, it reaches USSD and SIM-toolkit users on any handset, a segment that smartphone-centred products under-serve.

## Core Concept
**Trigger and split.** A transfer of amount A from sender S to recipient R is "dosed" when any of these holds:
- R is not an established payee of S (fewer than two completed S-to-R transfers older than 7 days, and no R-to-S history) and A exceeds an emergency floor F.
- S's wallet is in the post-re-issue state described below.

Registered billers and merchant tills bypass. On PIN confirmation the ledger debits A from S and credits R a tracer dose D0 = min(A, max(F, φA)), with φ = 0.10–0.20 and F set locally (estimate: the equivalent of USD 3–10). The remainder M = A − D0 is booked to a fully funded transit sub-ledger inside the existing trust account. R is told by SMS and voice that D0 has arrived and M is on its way. Fees accrue only when M is released.

**Gated ripening clock.** M ripens on a quiet-time integral Q(t) = ∫ g(τ) dτ, not on wall-clock time. The gate g = 1 only when all of the following hold; otherwise g = 0:
- **(a) Idle or habitual call.** S's SIM is attached and idle, or S is in a call with a member of the habitual set H (counterparties with at least three calls in each direction spanning at least 30 days before the transfer).
- **(b) Washout lag.** At least L = 3–5 minutes have passed since S's last non-habitual call ended.
- **(c) No recent forwarding.** No unconditional call forwarding was activated on S's line in the previous 7 days.
- **(d) No open re-issue.** No SIM re-issue is unresolved.

Each new non-habitual call during ripening halves Q. An operator-run wallet reads call state from its intelligent-network or signalling-probe call-event feed. Alternatively it polls MAP Any-Time-Interrogation or Provide-Subscriber-Info (subscriber state assumedIdle versus camelBusy) every 30–60 s, treating unknown or unreachable as g = 0. M is released when Q ≥ Q* and a second look has been delivered. If that has not happened within T_cap = 72 h, M returns to S.

**Second look and recall.** A scammer who stays on the line to keep control stops the clock; one who hangs up hands the victim uncoached minutes. Once the gate has been open continuously for L, the platform places a network-originated voice call. It plays a prerecorded message of at most 20 s in the language of S's registration region: the amount, R's registered name, and "if someone phoned and told you to send this, press 2 to bring it back". Recall is also accepted by:
- a missed call ("flash") to a toll-free short code, which uses signalling only and needs no balance;
- USSD;
- any agent.

A flash recalls every unripe remainder S has outstanding. The second look counts as delivered when answered, or after two unanswered attempts at least 10 minutes apart with the gate open.

**Tracer readout.** The tracer dose doubles as a stimulus, as in indicator-dilution and provocation tests. During ripening the platform records R's evoked response:
- **x1:** latency from credit to first balance enquiry.
- **x2:** overdraw probes, meaning attempts to move more than the ripe balance.
- **x3:** tracer residence time and exit route (cash-out at an agent outside R's habitual cells, or onward transfer to a wallet younger than 30 days).
- **x4:** concurrent tracers, meaning distinct senders with unripe remainders at R, none in each other's H.
- **x5:** coincidence, where the counterparty of S's last non-habitual call shares a serving cell or handset IMEI history with R.
- **x6:** age of R's SIM and wallet.

Each observation adds a log-likelihood ratio to Λ = Σ ln[p(x_i | scam) / p(x_i | legitimate)]. The Wald thresholds are A_w = ln((1−β)/α) and B_w = ln(β/(1−α)). With α = 0.01 and β = 0.05, A_w ≈ 4.55 and B_w ≈ −2.99.

Required quiet time is Q* = Q_min · exp(κ · max(0, Λ)), with κ = ln(Q_max/Q_min)/A_w. With Q_min = 5 min and Q_max = 12 h, κ ≈ 1.09. At Λ ≥ A_w, M is suspended and returns at T_cap unless S confirms in person at an agent. A recall by any sender adds a fixed increment (for example +3) to Λ for every other remainder pending at R, so one victim's second thought protects the rest. Likelihood ratios start as expert-set priors and are re-estimated from recall and fraud-report labels; no values are asserted here.

**Extensions on the same state machine.**
- **Back-transfer netting.** Any R-to-S payment made during ripening first cancels an equal amount of pending M instead of moving new money. This defeats "sent by mistake, please return it" scams in which the sender later recalls.
- **SIM re-issue.** When the HLR records a new IMSI for S's number, the wallet enters a graft state for 72 h (estimate). Nothing is frozen. Every new-payee transfer and PIN reset is dosed, and Q* is multiplied by 6 unless continuity markers are present: the same handset IMEI as before re-issue, attachment in habitual cells, and at least two answered calls of 30 s or more with members of H.
- **Optional veto-only IMSI.** The superseded IMSI is kept for 48 h in a veto-only profile (calls barred by operator-determined barring, USSD to one short code allowed). The second look is offered there, since the new SIM may be the attacker's. The risk is that a thief holding the old SIM can delay the owner's transfers, though not take them.

**Degraded modes.** Nothing runs on the handset, so the method works on any GSM phone. It tolerates coverage loss: an unreachable sender accrues no quiet time and funds stay recallable by default. A wallet provider that is not the operator substitutes consented operator APIs (call status, device reachability, call-forwarding and SIM-swap signals). Without counterparty identity, any call closes the gate.

## Physics & Logical Feasibility
Funds are conserved: A = D0 + M at all times. M sits in a funded sub-ledger with exactly two exits, to R or back to S, so no credit or float is created. Every input is an existing network or ledger observable with a server-side timestamp: subscriber state and IMSI change from the HLR/VLR, call events from charging or signalling feeds, IMEI and cell from attach records, wallet events from the ledger. Polling at 30–60 s quantises the gate by at most one interval per call edge, and unknown states count as closed, so errors are conservative.

The SPRT is standard sequential analysis. Its error bounds hold only if likelihood ratios are calibrated and observations are approximately independent, which must be tested. Two assumptions are critical: the provider can lawfully read call metadata, and coaching happens over operator-visible voice calls. Calls on internet messaging apps are invisible.

## Implementation Readiness & Key Constraints
- **Months 0–6, shadow mode.** Compute D0, Q and Λ on live traffic without holding money. Build H from 90 days of call records. Measure how long legitimate new-payee transfers would have waited, and calibrate likelihood ratios against reported fraud.
- **Months 6–12, pilot.** Run in one region under regulator sandbox approval, with recorded prompts in local languages and agent scripts.
- **Months 12–24, rollout.** Deploy nationally and build an interoperable variant on operator APIs.

Work items are a transit sub-ledger and state machine, a real-time call-event adapter, an outbound voice engine and a missed-call short code, all existing technology. Estimated cost for one operator is USD 2–3.5 million (estimate, mainly integration and field testing). Dependencies are regulator consent to conditional finality, a lawful basis for using call metadata, and settlement rules for cross-network transfers.

## Utility & Purpose
The method limits the loss from a single PIN-confirmed scam transfer to the tracer dose until the sender has had measured, uncoached time and a spoken prompt. A genuine urgent payment still delivers part instantly and the rest after about five quiet minutes. Beneficiaries are low-income wallet users on basic phones, particularly non-readers, older people and first-time users targeted by fake agents, fake provider staff and "new number" relative impersonation. Agents and providers gain from fewer disputes. Immediate uses are person-to-person transfers to new payees, wallet-to-bank pushes, PIN resets and all outgoing activity after a SIM re-issue.

## Potential Applications & Impact
Beyond USSD wallets, the gated clock applies to instant bank payments, remittance payout, agent float transfers and digital credit disbursed to recently changed numbers. Regulators could express consumer-protection holds in quiet-time units instead of hours, which penalises honest users less.

For research, shadow-mode data would directly measure how scam coaching is distributed in time around a transaction. Recipient evoked-response profiles would give a labelled benchmark for mule detection. As an enabling layer, a standard "ripening state" field in interoperability switch messages would let any participant honour recalls across providers. Longer term, treating a hold as a measurement interval, with a controlled stimulus and a sequential stopping rule, may transfer to account recovery and credential re-issue generally.

## Market/Adoption Feasibility (If Applicable)
Costs are software and integration; no handset, SIM or agent hardware changes. Running costs are one outbound voice call of about 20 s per dosed transfer plus signalling queries, expected to be small against fraud refunds and call-centre load (estimate, to be confirmed in shadow mode). Operator-run wallets can adopt fastest because call state is in-house. Barriers are finality rules in payment regulation, customer confusion over "pending" money, and informal sellers who treat a transfer as cash. Enablers are existing post-swap hold practice, operator fraud-signal APIs already launched in several markets, and wide familiarity with missed-call signalling. Open publication lets small providers and switches implement without licence fees.

## Risk & Counterarguments
- **Bypass routes.** Pre-coached victims may ignore the second look. In-person coercion and internet-app calls bypass the gate. Long-groomed scammers enter H, and spoofed caller identity on interconnect calls could imitate a habitual contact.
- **Adaptive mules.** Patient mules can behave calmly, leaving protection to the quiet-time requirement and recall alone.
- **Recall abuse.** Buyers could recall after taking goods from informal sellers, so sellers must wait for ripening or use till numbers.
- **Stalling.** Attackers can flood a victim with calls to stall payments, a nuisance but not theft. Detached phones stall ripening for users with poor charging access.
- **Privacy and fairness.** Using call metadata raises consent duties. Miscalibrated likelihood ratios could delay particular groups unfairly, so audits by region, gender and wallet age are needed.

## Open Questions & Future Research Directions
- What tracer fraction and floor minimise harm to urgent payments while keeping scams unprofitable?
- How discriminating is each evoked-response feature, and how fast do mules adapt?
- Does halving Q on a non-habitual call outperform a full reset?
- How should H be defined for new subscribers with thin history?
- Can a SIM-toolkit applet using call-event downloads compute the gate locally for providers without operator data?
- Should cross-network transfers carry ripening state in the switch message?
- How do users respond to spoken prompts, do recipients understand pending funds, and does a fixed, recognisable provider voice resist imitation?

A randomised staged rollout would give causal estimates of loss reduction.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The closest art found is:
- [Scam Signal](https://opengateway.telefonica.com/en/apis/scam-signal), a point-in-time call-status query;
- first-payee caps and review holds in [vendor guidance](https://oscilar.com/blog/authorized-push-payment-fraud-prevention);
- a [call-triggered payment pause](https://deepidsdk.com/use-cases/digital-arrest/);
- post-swap holds and [US 12238525](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12238525).

New here:
1. A release clock that integrates measured time free of non-habitual calls, with a washout lag, instead of wall-clock time.
2. The instantly released tranche used as a stimulus, with the recipient-side response setting the required quiet time through an SPRT.
3. Back-transfer netting.
4. A veto-only superseded IMSI.

Three general web searches found none of these, but they were not exhaustive patent searches.

## References & Prior Art Checks
From recall:
- 3GPP TS 29.002, Mobile Application Part (subscriber state via Any-Time-Interrogation and Provide-Subscriber-Info).
- A. Wald, Sequential Analysis, Wiley, 1947.
- Stewart–Hamilton indicator-dilution principle (standard physiology texts).
- Safaricom M-Pesa Hakikisha name confirmation.

Found by search:
- [Telefónica Open Gateway Scam Signal API](https://opengateway.telefonica.com/en/apis/scam-signal)
- [Oscilar APP fraud prevention guide](https://oscilar.com/blog/authorized-push-payment-fraud-prevention)
- [DeepID digital-arrest use case](https://deepidsdk.com/use-cases/digital-arrest/)
- [US 12238525, SIM swap scam protection via passive monitoring](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12238525)
- [Agent banking and mobile money security guide](https://nhimg.org/agent-banking-and-mobile-money-security-guide)

**Prior art searched:**
1. Query: `GSMA "Scam Signal" API call in progress during bank transfer authorised push payment fraud how it works hold payment`. Used: the [Telefónica Scam Signal page](https://opengateway.telefonica.com/en/apis/scam-signal), the [Telefónica deck](https://bxbucket.blob.core.windows.net/bxbucket/opengateway-web/uploads/2026/1/OGW-Deck-Scam-Signal-API.pdf) and [telecoms.com launch coverage](https://www.telecoms.com/security/gsma-and-uk-finance-team-up-for-api-based-anti-fraud-initiative).
2. Query: `patent delayed payment release timer paused while payer is on phone call, partial release of first-time payee transfer, recipient account behaviour during hold, scam`. Used: the [Oscilar guide](https://oscilar.com/blog/authorized-push-payment-fraud-prevention), the [DeepID page](https://deepidsdk.com/use-cases/digital-arrest/) and a [CommBank pending-hold article](https://bankchart.com.au/news/how_do_i_cancel_my_pending_transactions_in_commonwealth_bank_). No matching patent surfaced.
3. Query: `mobile money USSD social engineering fraud detection call detail records ongoing call transaction delay reversal SIM swap feature phone paper`. Used: [US 12238525](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12238525), the [hSenid Mobile blog](https://hsenidmobile.com/ussd-security-how-to-protect-mobile-money-sessions-from-sim-swap-fraud/) and the [nhimg.org guide](https://nhimg.org/agent-banking-and-mobile-money-security-guide).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/call-gated-ripening-escrow-with-tracer-dose-transfers-for-mobile-money-scam-interception)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-call-gated-ripening-escrow-with-tracer-dose-transfers-for-mobile-money-scam-interception)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-call-gated-ripening-escrow-with-tracer-dose-transfers-for-mobile-money-scam-interception)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Call-Gated-Ripening-Escrow-with-Tracer-Dose-Transfers-for-Mobile-Money-Scam-Interception.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Call-Gated-Ripening-Escrow-with-Tracer-Dose-Transfers-for-Mobile-Money.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Call-Gated-Ripening-Escrow-with-Tracer-Dose-Transfers-for-Mobile-Mon.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/SRjGTz1Hhzl6iesTUFcWOt9GdTXRQLNqYwy4C_pTTyg)
- [View Implementation Guide on Arweave](https://arweave.net/VdnE0hLNqTi4lj8Rmk6_XSHKRMP5XkbJ2Hsc68ZgoL4)

**Suggested Citation:**
> Unpatentable.org (2026). *Call-Gated Ripening Escrow with Tracer-Dose Transfers for Mobile Money Scam Interception.* Defensive Publication Series.
> https://unpatentable.org/innovation/call-gated-ripening-escrow-with-tracer-dose-transfers-for-mobile-money-scam-interception

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Financial Inclusion",
  "published": "2026-12-07",
  "arweave_main_tx": "SRjGTz1Hhzl6iesTUFcWOt9GdTXRQLNqYwy4C_pTTyg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "VdnE0hLNqTi4lj8Rmk6_XSHKRMP5XkbJ2Hsc68ZgoL4",
  "value_unlocked": "$26B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
