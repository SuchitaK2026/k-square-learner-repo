# Day 8 field report: Meridian's systems


## 1. Summary for the COO (4 to 6 lines)

I tested how the claims team can retrieve information from Meridian's four systems. ClaimDesk, CustomerHub and PolicyMaster provide information through web services, while Finance provides a daily CSV file. I found three differences between the IT guide and the actual results: Finance amounts are stored in paise, policy start dates do not always match, and PolicyMaster refused requests earlier than the guide's stated limit suggests. Before building the prototype, we should confirm these differences with IT. The most important point is that the correct source must be used for each piece of information, especially policy coverage and waiting periods.

## 2. The four systems, in one line each

- **ClaimDesk:** Holds claim details and status; its JSON web API provides claim information when requested.
- **CustomerHub:** Holds customer details and contact information; its JSON web API provides customer records.
- **PolicyMaster:** Holds policy status, start dates, sum insured, covered members and waiting periods; its older XML web service provides policy information.
- **Finance (FinPay):** Holds premium payment records and provides a CSV file every night at 2 am, complete through the previous day.

## 3. The three mismatches, and why they matter for claims

1. **Finance amount:** The guide says the CSV amount is in rupees. The record for policy MM-POL-23310 showed 1845000, which represents Rs 18,450 after dividing by 100. If the program treats this as rupees, it will display an incorrect premium amount and may cause financial checks to be wrong. Evidence: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`.

2. **Policy start date:** The guide says CustomerHub and PolicyMaster always show the same date. For claim C-1208, CustomerHub showed 2021-10-01, while PolicyMaster showed 01/10/2026. Using the older CustomerHub date could make a handler believe the waiting period has passed when it has not. Evidence: `python3 pull_claim.py C-1208`.

3. **PolicyMaster call limit:** The guide says the shared limit is 60 calls per minute. In my test, 10 calls succeeded and the next 5 received HTTP 429 responses, meaning the service refused the requests. This could interrupt claim assessments if a new program makes too many requests. Evidence: `python3 check_limit.py`.

## 4. Trusted sources

PolicyMaster should be trusted for the policy start date because the IT guide identifies it as the trusted source for policies and coverage. For C-1208, the incident date was 20 November 2026, and PolicyMaster showed a start date of 1 October 2026. The policy has a 24-month joint replacement waiting period. This means the waiting period had not been completed. If a handler relied on CustomerHub's date of 1 October 2021, they could incorrectly believe the waiting period had passed and approve a Rs 3,40,000 claim. The prototype's current policy check only checks claim status, policy status and whether a premium record exists; it does not check waiting periods.

## 5. What we still need from IT

- Confirm whether Finance CSV amounts are stored in paise and document the correct conversion.
- Confirm the correct policy start date for C-1208 and investigate why CustomerHub differs from PolicyMaster.
- Confirm the actual shared PolicyMaster call limit and the correct way to handle HTTP 429 responses.
- Provide approved, read-only access for the prototype, with a clear end date.
- Provide an updated IT guide so the integration uses the correct information.