# Decision: What We Will Solve for Meridian Mutual

**1. The business problem, in one sentence:**

Meridian Mutual's claims process loses too much time to waiting, repeated data entry, missing-document follow-ups, and unnecessary supervisor approvals.

**2. Today (the baseline, from the log):**

- A claim without missing documents takes **193 minutes** in total, of which **77 minutes** are work and **116 minutes** are waiting.
- The longest wait on such a claim is before **Sent back by supervisor** (about **46.2 minutes**). Ignore Document check here because its average is pulled up by the missing-documents loop.
- **44 of 200 claims** went round the missing-documents loop and took about **64.5 hours each**.
- The supervisor signed **166 claims** of Rs 1 lakh or less, which the procedure says do not need a supervisor.

**3. The new process (to-be):**

- Remove unnecessary data re-entry by carrying claim information forward between steps.
- Use plain code to check required documents, policy rules, claim amounts, and whether supervisor approval is required.
- Use AI to help read and summarize claim documents and identify relevant information for handlers.
- Keep people responsible for reviewing exceptions and making the final claim decision.
- Keep supervisor approval for claims above Rs 1 lakh, as required by the procedure.

**4. How we will know it worked:**

Measure the **average total processing time for claims without missing documents** again. The current baseline is **193 minutes**; the best-case estimate after the proposed changes is **111 minutes** (42% faster).