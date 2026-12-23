# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** The Finance CSV `amount` column stores the premium received in rupees.
- **What I saw (and the command):** I ran `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`. The record showed `1845000` for policy MM-POL-23310. The actual premium is Rs 18,450, so the file stores the amount in paise (1845000 / 100 = 18450).
- **What would go wrong if we trusted the guide:** A program treating the CSV amount as rupees would report Rs 18,45,000 instead of Rs 18,450. This could make handlers believe the premium is much higher than it really is and lead to incorrect financial checks.

## Mismatch 2

- **System:** CustomerHub and PolicyMaster (policy start date).
- **The guide says:** CustomerHub's policy_start is copied from PolicyMaster and is kept up to date by IT, so both systems always show the same policy start date.
- **What I saw (and the command):** I ran `python3 pull_claim.py C-1208`. CustomerHub showed policy start date `2021-10-01`, while PolicyMaster showed `01/10/2026` (1 October 2026). The dates do not match.
- **What would go wrong if we trusted the guide:** A handler relying on CustomerHub could believe the policy has completed its 24-month joint-replacement waiting period. PolicyMaster shows the policy started on 1 October 2026, only about seven weeks before the 20 November 2026 incident. The handler could incorrectly approve a Rs 3,40,000 claim. PolicyMaster is the trusted source for policy details and coverage according to the guide.

## Mismatch 3

- **System:** PolicyMaster (shared API call limit).
- **The guide says:** PolicyMaster allows 60 calls per minute for all users together.
- **What I saw (and the command):** I ran `python3 check_limit.py`. In the first test, 10 calls were answered and calls 11–15 were refused with HTTP 429 TOO MANY CALLS. A second run immediately afterward had all 15 calls refused because calls made in the previous minute still counted. After allowing time for the limit to clear, a third run again answered 10 calls and refused calls 11–15.
- **What would go wrong if we trusted the guide:** A new program might make too many requests, assuming 60 calls per minute are available. During a busy Monday, other users and branch offices may already be using the shared limit. Claim handlers could receive HTTP 429 errors and be unable to retrieve policy information, delaying claim assessments. We should ask IT to confirm the actual shared limit and agree on safe request handling.
