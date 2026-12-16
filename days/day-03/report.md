# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh

The ClaimDesk infrastructure can be rebuilt using Terraform code. I verified this by destroying the original three resources and creating three resources again from a fresh handover copy. The application startup logs confirmed that ClaimDesk was ready. The new server allows access only from the configured laptop public IP, rather than everyone on the internet. However, FortiGuard blocked my browser test, so I could not independently confirm the `/claims` response. The application infrastructure was rebuilt, but the old claims data was not restored.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy.`
- **Why it matters to Meridian:** I created a separate private S3 bucket for claim documents. This keeps document storage separate from the EC2 server. However, the bucket must also be protected with appropriate backups and retention arrangements.

### Job B: somebody left the door open

- **What `terraform plan` showed me:** `Plan: 0 to add, 1 to change, 0 to destroy.` Terraform detected that port 80 had been manually opened to `0.0.0.0/0`, which allows access from anywhere. This was a difference between the actual AWS configuration and the Terraform code.
- **What I would ask before closing the door at a real client:** I would quickly ask the client whether someone intentionally opened the port and whether any service depends on it. If real customer data is exposed, I would close it immediately and inform the client.

### Job C: the handover test

- **How long the rebuild took:** I did not record the exact total rebuild time. Terraform successfully created all three resources. The application startup script completed successfully and reported `ClaimDesk is ready`.
- **What came back, and what did not:** The EC2 server, security group, S3 bucket and application came back. The server address and bucket name were new. The old claims data did not come back because the database was running on the old EC2 server. The old server's data was not backed up and restored.

### Job D: testing a configuration change

I added `app_env = "demo"` and ran Terraform plan. It showed that the EC2 instance must be replaced: `Plan: 1 to add, 0 to change, 1 to destroy.` I did not apply this change because replacing the server could destroy the claims database. I removed the test setting and verified that Terraform reported no changes.

## 3. One risk I see

The database is running on the same EC2 server as the application. If the server is destroyed or replaced, the claims stored on it could be lost. This could seriously affect customer records and business operations. Before making infrastructure changes, I would check where the database is stored, whether backups exist, when the last backup was tested, and how the data can be restored. A separate managed database and a tested backup strategy would reduce this risk.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I asked how Terraform detects manual changes in AWS. I learned that Terraform plan compares the actual infrastructure with the configuration and identifies differences.
- **One thing the AI told me that I checked in my own terminal, and what I found:** I checked whether Terraform would replace the EC2 server after changing `app_env`. My terminal confirmed that the instance must be replaced. I did not apply the change because of the risk of losing database data.

## 5. One problem I hit

After rebuilding the infrastructure, my browser displayed a FortiGuard access-blocked page when I tried to open the ClaimDesk URL. A request from my original EC2 terminal also timed out because that server was not allowed by the new security group's laptop-only rule. I checked the AWS instance health and found that both status checks were successful. I also checked the EC2 startup logs, which confirmed that PostgreSQL and the ClaimDesk application containers had started and that the startup script reported `ClaimDesk is ready`. The browser test remained blocked by FortiGuard, so I could not confirm the `/claims` endpoint response.
