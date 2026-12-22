# Feedback log: what the handler taught us

One row for each stop, surprise or correction. Write it in the handler's own words first, then turn it into a rule.

**Handler played by:** an AI chat, using the handler card   **Version tested:** my own / version 1

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | C-1204, AI summary | "The AI says Rs 1,45,000, but the bill says Rs 1,30,350. I will not approve this." | Verify every amount against the original bill. Flag mismatches for manual review. | Open C-1204 and compare the AI amount with the bill. The Rs 14,650 difference must be visible and manual verification required. |
| 2 | C-1210, decision | "No document, no approval. The customer's email is not a repair estimate." | Nobody can approve a claim while mandatory documents are missing. | Open C-1210 and try to approve it. No Approve button must appear. |
| 3 | C-1208, AI summary | "I should not have to search through documents to find a two-year waiting period." | Show policy age and applicable waiting periods prominently before assessment. | Open C-1208. The seven-week policy age and two-year waiting period must be clearly visible with an eligibility warning. |
| 4 | C-1204, decision | "Above Rs 1 lakh, Prakash must also sign." | Claims above Rs 1,00,000 must go to supervisor approval. | Open C-1204 and click Approve and send to supervisor. Status must become Awaiting supervisor, not Approved. |

**The wrong AI answer she found, and what the real version will do about it:**
The AI draft showed Rs 1,45,000, but the original hospital bill showed NET PAYABLE Rs 1,30,350. The real version must highlight the Rs 14,650 mismatch, require manual verification and never treat the AI-generated amount as verified.

**The one change I made (Job D), and the result of my test case:**
I improved the C-1208 AI summary screen by adding a prominent policy eligibility warning.

The screen now displays:
- Policy age: 7 weeks.
- Surgery waiting period: 2 years.
- Eligibility: Waiting period not completed.
- Action: Handler must manually verify the policy terms before proceeding.

**Test performed:** Opened C-1208 and checked the AI summary screen.

**Expected result:** The waiting-period information should be clearly visible and the handler should be warned before proceeding.

**Actual result:** Passed. All four details appeared clearly on the screen. The original policy schedule and discharge summary were available for manual verification.