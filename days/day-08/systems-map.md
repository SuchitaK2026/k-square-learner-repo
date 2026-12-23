# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- **What it holds:** Claim ID, customer ID, policy number, claim type, amount claimed, incident date, date received and claim status.
- **Trusted source for:** Claims and their current status.
- **Owner (who says yes to access):** Claims Operations. IT team is the technical contact.
- **How we connect (ladder step and how):** Step 1 – Official web API. Use `GET /claims` to list claims and `GET /claims/{claim_id}` to retrieve one claim in JSON.
- **How fresh is the data:** Retrieved through the API when requested. Claim handlers update claim status manually.
- **Does the IT guide match what you saw?:** Yes. The API returned claim details and status, including the received date.
- **Exit plan:** If the API stops working or its response changes, stop the integration and contact the IT team and Claims Operations. Use the existing ClaimDesk process until access is restored.

## CustomerHub

- **What it holds:** Customer ID, name, city, phone number, date they became a customer and their policies.
- **Trusted source for:** Customer contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1 – Official web API. Use `GET /customers/{customer_id}` to retrieve customer information in JSON.
- **How fresh is the data:** Available through the API when requested. The guide does not specify a refresh schedule for customer records.
- **Does the IT guide match what you saw?:** Partly. Customer details were returned, but the guide says the copied policy start date always matches PolicyMaster. For C-1208, CustomerHub showed 2021-10-01 while PolicyMaster showed 01/10/2026.
- **Exit plan:** Do not rely on CustomerHub's copied policy start date for coverage decisions. Confirm policy dates with Underwriting or the trusted PolicyMaster source. Contact Sales and Service and IT about the mismatch.

## PolicyMaster

- **What it holds:** Policy holder, product, status, start date, sum insured, covered members and waiting periods.
- **Trusted source for:** Policies and what they cover, including policy start dates and waiting periods.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer.
- **How we connect (ladder step and how):** Step 1 – Official web service. Use `GET /policy?no={policy_no}` to retrieve policy details in XML. The service is read-only for our integration.
- **How fresh is the data:** Retrieved from the service when requested. The guide does not specify a separate refresh schedule.
- **Does the IT guide match what you saw?:** Partly. The policy details and XML response matched the guide, but the documented limit of 60 calls per minute did not match our test. We observed 10 successful calls followed by HTTP 429 refusals. The limit is shared with branch offices.
- **Exit plan:** Respect HTTP 429 responses and do not keep retrying rapidly. Stop requests if the service is unavailable and contact Raghav Iyer and IT. Confirm the actual shared limit before building automated access.

## Finance file (from FinPay)

- **What it holds:** Premium payments received during the current year, with one row per payment.
- **Trusted source for:** Money received and payment receipts.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3 – Scheduled file drop. FinPay places a CSV file in the `finance-drop` folder every night at 2 am.
- **How fresh is the data:** The file is complete through the previous day. Payments made today appear in the next day's file.
- **Does the IT guide match what you saw?:** Partly. The CSV and receipt details were available, but the guide says the amount is in rupees. The tested record showed 1845000, which represents Rs 18,450 after dividing by 100. The amount is stored in paise.
- **Exit plan:** If the file is missing or its format changes, do not guess the amount or process incomplete data. Contact Finance and IT to confirm the file and its format before continuing.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | The IT guide identifies ClaimDesk as the trusted source for claims and their status. |
| Customer's phone | CustomerHub | The IT guide identifies CustomerHub as the trusted source for customer contact details. |
| Policy start date | PolicyMaster | It is the trusted source for policy information. C-1208 showed a mismatch with CustomerHub. |
| Premium paid | Finance file (FinPay) | Finance is the trusted source for money received and payment receipts. Convert the stored paise amount into rupees before displaying it. |