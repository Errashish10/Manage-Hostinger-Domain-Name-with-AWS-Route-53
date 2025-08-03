# Manage-Hostinger-Domain-Name-with-AWS-Route-53
Here’s a clear step-by-step guide to Manage a Hostinger Domain Name with AWS Route 53 – including how to point your Hostinger-registered domain to AWS services using Route 53 as the DNS manager.
 Prerequisites
A domain name registered with Hostinger

An AWS account with access to Route 53

 

✅ Step-by-Step: Manage Hostinger Domain with Route 53
🟢 Step 1: Create a Hosted Zone in Route 53
Go to AWS Management Console → open Route 53

Click on "Hosted Zones" → "Create hosted zone"

Fill in:

Domain name: yourdomain.com

Type: Public hosted zone

Click Create hosted zone

📌 This generates 4 NS (Name Server) records and a SOA record.

🟢 Step 2: Copy AWS Name Servers
Inside the hosted zone, note the NS record values (they look like ns-xxxx.awsdns-xx.org)

These are your new DNS servers.

🟢 Step 3: Update Nameservers in Hostinger
Log in to your Hostinger account

Go to Domains → Select your domain

Choose DNS / Nameserver Settings

Replace the existing nameservers with the 4 AWS Route 53 NS values

Save changes

<img width="1361" height="555" alt="image" src="https://github.com/user-attachments/assets/f697b222-ee54-4a6a-91b1-a3952db81e62" />
<img width="1399" height="581" alt="image" src="https://github.com/user-attachments/assets/737b7ce4-2aaa-4447-94cd-320555ec1f26" />
<img width="1365" height="578" alt="image" src="https://github.com/user-attachments/assets/b3156378-fc53-4baa-9043-853eb8ee3243" />
<img width="1369" height="617" alt="image" src="https://github.com/user-attachments/assets/632c6c28-dded-4218-b8e7-aeb41296a987" />




