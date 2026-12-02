# Azure-Defender-for-Endpoint

Project Overview

This Azure lab gave me the opportunity to work with user accounts, access management, endpoint protection, and security incident investigations.
I created employee test accounts in Microsoft Entra ID and assigned permissions based on their roles. I deployed a Windows Server virtual machine and connected it to Microsoft Defender for Endpoint to monitor its activity. I then generated suspicious PowerShell activity to test threat detection, examined the alert triggered by Defender, and used Live Response to investigate the endpoint remotely. I also worked with KQL to review authentication logs and identify repeated failed sign-in attempts.






🔐 Skills Practiced

•	Cloud security and administration

•	Identity and Access Management (IAM)

•	SIEM and EDR operations

•	Security log analysis using KQL

•	Threat detection and investigation

•	Network security configuration

•	Endpoint monitoring and isolation

•	Incident response and Live Response





WHAT I LEARNED

This lab gave me the chance to put my cybersecurity knowledge into practice and learn more about how security investigations are carried out. I worked on creating user accounts, assigning permissions, setting up a Windows endpoint, and connecting it to Microsoft Defender for Endpoint. I also tested suspicious activities to see how alerts are generated and how they can be investigated. I found it especially interesting to examine process activity and use Live Response to get a closer look at what was happening on the device. In addition, I practiced using KQL to search for failed login attempts.
Overall, I gained a better understanding of how SOC analysts detect and investigate potential threats. I learned that investigating an alert involves more than just reviewing the notification; it also means checking the affected device, understanding the activity behind the alert, and using security tools and logs to figure out what happened.





🛠️ Technologies & Tools Used

As part of this hands-on Microsoft Azure and Defender for Cloud lab, I worked with the following technologies and security tools

•	Microsoft Azure – Cloud environment and resource management.

•	Microsoft Entra ID – Identity and Access Management (IAM).

•	Windows Server & Windows Admin Center – Server administration.

•	Network Security Groups (NSGs) – Network security configuration.

•	Microsoft Sentinel – SIEM and threat detection.

•	Log Analytics Workspace – Security log collection and analysis.

•	Azure Monitor & Storage Account – Monitoring and log storage.

•	Kusto Query Language (KQL) – Log analysis and threat investigation.

•	Microsoft Defender for Cloud – Cloud security monitoring.

•	Microsoft Defender for Endpoint – EDR, device isolation, and Live Response.

•	PowerShell – Incident log analysis.







🔐 Skills & Concepts

•	Cloud Security & IAM

•	Role-Based Access Control (RBAC)

•	Principle of Least Privilege (PoLP)

•	Security Alert Investigation

•	Threat Detection & Analysis

•	Endpoint Monitoring & EDR

•	Process Tree Analysis

•	KQL & Log Analysis

•	Incident Response






1. Identity and Access Management Lab: Applying Least Privilege Principles to Achieve Zero Trust

   
OBJECTIVE

Develop a secure identity baseline in Microsoft Azure by setting up user accounts and configuring Role-Based Access Control(RBAC)


Primary Focus

Prevent unauthorized access and minimize potential security breaches by enforcing the Principle of Least Privilege (PoLP) and isolating permissions across cloud resources.

1. Azure Entra ID: User Accounts

<img width="722" height="181" alt="users" src="https://github.com/user-attachments/assets/77c70913-6f8a-44dd-86bd-d03d5ca6432e" />




2. Roles Assignment and justification
   
   Security Team Member (Lice)
   Assigned Assigned Built-in Azure Role: Security Reader
Justification: Lice audits compliance posture, investigates security alerts, and reviews system configurations to keep the app protected. The Security Reader role restricts her to inspecting security telemetry across the subscription without allowing changes to code or settings.
HR Team Member (Umar)
Assigned Built-in Azure Role: Reader
Justification: Umar tracks resource inventory, organizational tags, and administrative logs for internal reporting. The Reader role gives him basic visibility into deployed resources while blocking any creation, edits, or deletions in the environment.




3. Principle of Least Privilege (PoLP) Explanation

This configuration strictly adheres to the principle of least privilege by ensuring each user is granted only the absolute minimum level of access necessary to successfully perform their specific job functions:

The security professional can monitor vulnerabilities and logs without having destructive modify/delete permissions over the running infrastructure.
The HR representative can observe data for auditing purposes but cannot modify code or configurations.
By restricting access scopes this way, the company significantly minimizes the attack surface, limits the blast radius of any potential credential compromise, and mitigates the risk of accidental insider errors.












Azure Windows Server Deployment


Effective threat detection requires a controlled target system capable of generating real-world telemetry.
I created a Windows Server virtual machine in Microsoft Azure named Windowslabserver to act as the main target endpoint for this lab.
I used this server to onboard Microsoft Defender for Endpoint, run attack simulations, monitor for security events, and practice incident investigation.

