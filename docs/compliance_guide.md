# PollinPact Pro — Compliance Guide
**Regulatory Compliance for Commercial Pollination Contracts**
*last touched: sometime in april, definitely before the Kern County situation*

---

> **NOTE:** This doc is a living mess. Half of it applies to California, a third of it applies to everywhere else, and the overlap is confusing even to me. If you're in Florida — god help you, see the appendix. — T.W.

---

## Table of Contents

1. [USDA Pollinator Program Basics](#usda)
2. [State Apiary Movement Permits](#permits)
3. [Contract Documentation Requirements](#contracts)
4. [Audit Survival Guide (Especially When Hives Died)](#audit)
5. [State-by-State Cheat Sheet](#states)
6. [Appendix: Florida](#florida)

---

## 1. USDA Pollinator Program Basics {#usda}

The relevant federal programs you will encounter in a commercial pollination context:

### 1.1 Emergency Assistance for Livestock, Honeybees, and Farm-Raised Fish Program (ELAP)

ELAP covers *losses* — colony collapse, transit mortality, disease. It does **not** cover your contractual obligations to the grower when your hives underperform. That's a PollinPact contract problem, not a federal one.

Key numbers:
- Loss threshold: **>15% colony mortality** in a calendar year to qualify for ELAP relief
- Application window: 60 days after the loss event (not the end of the season — the *event*)
- Payment rate for 2025: $165 per colony (this changes, check FSA.usda.gov, do not trust this number blindly)

<!-- TODO: Reza said the 2026 rates dropped, need to verify before we push the in-app tooltip -->

**What you need to file:**
- FSA-574 (Colony Loss Worksheet)
- Hive inspection records from a *certified* state apologist (sorry — apiarist, autocorrect)
- Purchase or rental records proving you owned the colonies at time of loss
- Veterinary/diagnostic report if cause of death is disease-related

ELAP does not care about your contract. FSA does not care about your contract. They will not write you a letter saying "yes, your hives were fine before transit." You have to document that yourself, which is why Section 3 of this guide exists.

### 1.2 Honey Bee Industry Technical and Trade Advisory Committee (HBITTAC)

Mostly advisory. You'll never interact with them directly unless you're lobbying for something. Ignore for compliance purposes.

### 1.3 AMS Specialty Crop Block Grant / Pollinator Habitat Programs

Some growers access these. Doesn't affect your permits but may affect contract language if the grower is trying to claim organic or habitat-friendly status. Watch for riders in contracts that tie your hive management practices to their grant eligibility.

*(Karin flagged this in CR-2291, we still haven't added the checkbox for it in the contract builder — добавить потом)*

---

## 2. State Apiary Movement Permits {#permits}

Every state that cares about apiary movement has its own system. There is no federal interstate movement permit. This is annoying. This is the law.

### 2.1 General Pattern (Most States)

1. **Health certificate** from a state-licensed inspector, issued within 30 days of movement
2. **Certificate of Origin** — where the hives were wintered or last permanently located
3. **Destination notification** — some states require you to notify the destination state's apiarist before entry, not just carry paperwork

The PollinPact platform handles certificate tracking in the `Documents` tab on each contract. Make sure you upload the *actual PDF*, not just a note that you have it. The audit logs capture upload timestamps. This has saved at least two of our users from permit violations already.

### 2.2 States That Will Actually Stop You at the Border

- **California**: Hardest. CDFA apiarist inspection required. No exceptions for "I've done it before." Entry via designated ports only for out-of-state hives. Your driver needs the certificate, not just you back home.
- **Florida**: See appendix. Seriously.
- **Arizona**: Africanized bee zone rules mean extra inspection in certain counties. Call ahead.
- **Oregon**: Varroa testing required within 30 days. If your labs are slow, plan accordingly.
- **Hawaii**: Don't even think about it without 6 months of advance planning.

### 2.3 States That Are Relatively Chill

Washington, Montana, the Dakotas — they want paperwork but enforcement is inconsistent. Still carry everything. Still upload to PollinPact. If something goes wrong you want a paper trail that isn't just your word.

<!-- h/t Dmitri who got waved through Washington without showing anything and then complained when we "made too much of permits" in the UI — Dmitri you got lucky -->

### 2.4 The Move Itself

Log actual departure date and arrival date in the system. Not the dates on the permit. The *actual* dates. If a hive dies in transit that 12-hour gap matters for insurance, for ELAP, for the grower's dispute.

GPS tags on your truck are not something we support yet (JIRA-8827, someday) but if your transport company provides logs, attach them to the movement record.

---

## 3. Contract Documentation Requirements {#contracts}

A PollinPact contract is legally a service agreement, not a commodity sale. This distinction matters for:
- Tax treatment (service income vs. agricultural product income — talk to your accountant, not us)
- Liability when hives die
- How state regulators classify your business

### 3.1 Minimum Required Fields in Every Contract

These are not negotiable. If a contract in PollinPact is missing these, the system will flag it and refuse to mark it Active:

| Field | Why It Matters |
|---|---|
| Colony count at delivery | Baseline for grower dispute + ELAP |
| Colony count at removal | Required for ELAP loss calculation |
| Hive inspection date | Tied to permit validity window |
| State(s) of operation | Determines which regs apply |
| Spray notification clause | Many states require this in writing |
| Force majeure language | Transit loss, disease, fire |

### 3.2 Spray Notification Clauses

Bees die when growers spray. This happens. The question is whether it was the grower's fault or not.

A spray notification clause requires the grower to notify you at least **48 hours** before any pesticide application. California mandates this by law (Cal. Food & Ag. Code § 29041). Other states don't mandate it but it's industry standard and you should have it in every contract regardless.

PollinPact includes a default spray clause in the contract template. Do not remove it. If a grower refuses it, make a note in the contract comments and consider whether you want the job.

*(真的有人因为这个赔了很多钱 — saw it happen at the Fresno almond meeting last year)*

---

## 4. Audit Survival Guide {#audit}

### When Half Your Hives Died in Transit

This is the situation nobody wants to be in. Here is what to actually do.

**First 24 hours:**

1. Document everything before you move a single dead hive. Photos, video, timestamps. If you can get a third party (another beekeeper, a DSA member, anyone) present for the count, do it.
2. Call your state apiarist, not a lawyer, first. Some states have mandatory reporting requirements for mass mortality events. Failing to report is its own problem separate from whatever caused the deaths.
3. Notify the grower in writing via PollinPact's messaging system — not text, not a phone call as the primary record. The platform timestamps everything.

**The documentation package you will need:**

- Initial colony count documentation (from your delivery record in PollinPact)
- Mortality count with method of assessment (frame-by-frame, weight, inspector observation)
- Environmental conditions during transit (temperature logs if available)
- Timeline of events
- Diagnosis if known (Varroa, disease, pesticide exposure, heat stress — they require different responses)

**What auditors actually look for:**

They're checking whether your records are *consistent*. A mortality event is explainable. Records that don't add up are not. If you delivered 400 colonies, your permit says 400, your contract says 400, and you're now claiming you lost 200 — they will want to trace every number back to source documents.

The PollinPact audit export (under Account → Export → Compliance Package) generates a timestamped PDF of all contract records, movement logs, and document uploads. Generate this *before* an audit request, keep a copy, and hand the auditor the same file. Do not go fishing through the system in front of an auditor.

<!-- this whole section came from the Bakersfield thing in Feb. never again. lesson learned the hard way -->

### 4.1 USDA FSA Audit

Usually triggered by an ELAP claim. They will review:
- Your FSA-574 against your actual records
- Ownership documentation for the colonies
- Whether the loss event date is consistent across documents

Be boring. Answer what they ask. Don't volunteer extra information.

### 4.2 State Apiary Inspector Visit

More common than federal audits. Often unannounced if you're near a border crossing or if there's a disease concern in the area.

Have physical permits in the vehicle. Have a copy of any health certificates. Know your colony count. Be polite to inspectors — they have wide discretion.

### 4.3 Grower-Initiated Audit / Dispute

This is a contract dispute, not a regulatory one, but it feels like an audit. Use the same principle: be boring, produce documents, let the records speak.

If the dispute goes to arbitration (most commercial ag contracts have mandatory arbitration clauses), the PollinPact export is your exhibit A.

---

## 5. State-by-State Cheat Sheet {#states}

*As of early 2026. These change. Verify before moving.*

| State | Permit Required | Pre-Entry Notification | Varroa Testing | Notes |
|---|---|---|---|---|
| CA | Yes | Yes (CDFA) | Required | Hardest. Allow extra time. |
| OR | Yes | No | Within 30 days of entry | Labs can be slow |
| WA | Yes | No | Recommended | Enforcement variable |
| AZ | Yes | Some counties | No | Africanized zone rules |
| TX | Yes | No | No | County rules vary wildly |
| ND/SD | Yes | No | No | Generally smooth |
| FL | Yes | Yes (DPI) | Required | See appendix |
| GA | Yes | No | No | Peach season backlog in March |
| MI | Yes | No | Recommended | Cherry season |
| PA | Yes | No | No | Check county apiarist separately |

---

## 6. Appendix: Florida {#florida}

I don't fully understand Florida's system and I've read the Florida Statutes Chapter 586 four times.

What I know:
- Florida Department of Agriculture and Consumer Services (FDACS) Division of Plant Industry (DPI) runs apiary regulation
- Out-of-state hives need a Certificate of Inspection from your *origin* state AND a Florida entry permit
- The entry permit application process takes longer than you think
- There is a different form for hives coming from Africanized bee states (most of the southwest)
- Florida has had Varroa since the 80s but they still test — it's about documentation not discovery at this point

If you're moving hives to Florida for the citrus season, start the paperwork in November. Not January. November.

<!-- Paloma handles Florida accounts and even she says "just call them" which tells you everything -->

Contact: Florida DPI Apiary Inspection Section
Bureau of Plant and Apiary Inspection
(352) 395-4600
apiary@fdacs.gov

---

*Questions: open a support ticket in the app or yell at @tweller in the internal Slack*

*Legal disclaimer: this is not legal advice, this is a beekeeper writing documentation at 2am, verify everything with your state apiarist and possibly an actual lawyer if the stakes are high*