# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

Hi Farhan,

Thank you for sharing the IT systems guide. I tested the ClaimDesk integration and checked the related systems.

1. **Finance:** The guide says CSV amounts are in rupees, but `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` shows 1845000, representing Rs 18,450 after conversion from paise. Could you confirm the correct unit?
2. **Policy dates:** The guide says CustomerHub and PolicyMaster dates always match, but `python3 pull_claim.py C-1208` shows 2021-10-01 and 01/10/2026 respectively. Could you confirm that PolicyMaster should be used for policy start dates?
3. **PolicyMaster limit:** The guide says 60 calls per minute, but `python3 check_limit.py` returned HTTP 429 after 10 successful calls. Could you confirm the current shared limit?

Could you also let us know when an updated guide is available? We only need approved, read-only access for this prototype.

Thanks,
Claims Integration Team
