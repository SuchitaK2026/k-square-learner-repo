# Day 7 field report: would a handler use it?

## 1. Summary for the COO (4 to 6 lines)

**Recommendation: CHANGE.**

The prototype shows that a clearer claims inbox and decision process could help handlers.
The AI handler test showed that the oldest complete claim should be handled first.
The handler also identified important risks involving incorrect bill amounts, missing documents and policy waiting periods.
The most important improvement was making the policy waiting-period warning clearly visible.
I recommend improving and testing these checks with two real handlers before using the system for actual claims.

## 2. What we showed

- **Screen 1 – Claims inbox:** Shows ready-for-assessment claims first, sorted by waiting time, with incomplete documents in a separate group. Screenshot: `screen-1-inbox.png`.
- **Screen 2 – AI summary:** Shows the AI answer as a draft, compares the claimed amount with the bill and displays the C-1208 policy waiting-period warning. Screenshot: `screen-2-ai-summary.png`.
- **Screen 3 – Decision:** Shows only the actions allowed for the claim. Missing documents prevent approval, and claims above Rs 1,00,000 go to supervisor approval. Screenshot: `screen-3-decision.png`.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "The AI says Rs 1,45,000, but the bill says Rs 1,30,350. I will not approve this." | Verify every amount against the original bill and flag mismatches for manual review. | Open C-1204. The Rs 14,650 difference must be visible and manual verification required. |
| "No document, no approval. The customer's email is not a repair estimate." | Nobody can approve a claim while mandatory documents are missing. | Open C-1210. No Approve button must appear while the repair estimate is missing. |
| "I should not have to search through documents to find a two-year waiting period." | Display policy age and applicable waiting periods prominently before assessment. | Open C-1208. Show the seven-week policy age, two-year waiting period and an eligibility warning. |
| "Above Rs 1 lakh, Prakash must also sign." | Claims above Rs 1,00,000 must go to supervisor approval. | Open C-1204 and click Approve and send to supervisor. Status must become Awaiting supervisor, not Approved. |

## 4. One wrong AI answer

Claim C-1204 showed an AI draft amount of Rs 1,45,000. However, the original hospital bill showed NET PAYABLE of Rs 1,30,350. The difference is Rs 14,650.

The AI-generated amount must not be treated as verified. The real version must compare the AI answer with the original bill, highlight the difference and require manual verification before the handler proceeds.

## 5. The outcome statement

Reduce average handling time for claims without missing documents from 193 minutes to approximately 140 minutes for eligible claims of Rs 1 lakh or less, by reducing retyping and unnecessary supervisor handoffs, without compromising document checks, policy verification or required supervisor approval.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** The initial C-1208 summary did not make the policy waiting-period risk sufficiently prominent. The handler role-play exposed this when she had to search for the two-year waiting period. I checked the policy schedule and discharge summary.
- **The change request that worked best, word for word:** "Add a prominent policy eligibility warning to the C-1208 AI summary screen showing Policy age: 7 weeks, Surgery waiting period: 2 years, Eligibility: Waiting period not completed, and Action: Handler must manually verify policy terms before proceeding. Place this warning near the top of the screen."