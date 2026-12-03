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







 Azure Windows Server Deployment


Effective threat detection requires a controlled target system capable of generating real-world telemetry.
I created a Windows Server virtual machine in Microsoft Azure named Windowslabserver to act as the main target endpoint for this lab.
I used this server to onboard Microsoft Defender for Endpoint, run attack simulations, monitor for security events, and practice incident investigation.

<img width="611" height="339" alt="WINDLAB" src="https://github.com/user-attachments/assets/8963f3f1-7804-4eb7-850f-de6ede2ab1e9" />



1. Azure Infrastructure Deployment & Identity Governance(IAM)
   
OBJECTIVE

Develop a secure identity baseline in Microsoft Azure by setting up user accounts and configuring Role-Based Access Control(RBAC)


Primary Focus

Prevent unauthorized access and minimize potential security breaches by enforcing the Principle of Least Privilege (PoLP) and isolating permissions across cloud resources.

1. Azure Entra ID: User Accounts

<img width="722" height="181" alt="users" src="https://github.com/user-attachments/assets/77c70913-6f8a-44dd-86bd-d03d5ca6432e" />


Break-Glass Emergency Access: Provisioned a dedicated, cloud-only emergency administrator account to guarantee tenant recovery during identity provider outages or accidental admin lockouts.


2. Role-Base Access Control(RBAC) Implementation
   <img width="1770" height="568" alt="RBAC" src="https://github.com/user-attachments/assets/7f68fb69-ab3c-44ec-ae88-675bddb4d90e" />

Nasen:(IT / Development) — Global Administrator | Tenant / Directory
       Granted full administrative control across Microsoft Entra ID and connected services to manage directory configurations, security policies, and identity governance.

Lice (Security) — Security Reader | Subscription
      Scoped permissions to audit configurations, triage security alerts, and monitor compliance in Microsoft Defender for Cloud without altering production workloads.

Umar (HR) — Reader | Subscription
   Enforced read-only visibility into resource inventories and service availability with zero write, create, or delete permissions.


Security & Access Management

Security & Resilience Controls

Blast Radius Containment: Enforced least-privilege access to minimize the impact of compromised credentials.


Separation of Duties: Separated administrative, security, and auditing responsibilities to protect production resources.


Credential Redundancy: Maintained verified credential backups to support secure and reliable incident response.


Principle of Least Privilege (PoLP)
Implemented Azure Role-Based Access Control (RBAC) and Microsoft Entra ID role assignments to ensure users receive only the permissions required for their responsibilities.

<img width="1138" height="334" alt="Screenshot 2026-12-02 212305" src="https://github.com/user-attachments/assets/3c3e8d7a-789c-45f1-9501-ce12ad710169" />






Security Outcome: Reduced the attack surface, strengthened access control, minimized unauthorized changes, and protected critical infrastructure through role-based permissions and separation of duties.

Note: Global Administrator privileges are reserved for authorized administrators and should be used only when necessary due to their tenant-wide impact


   










1 


