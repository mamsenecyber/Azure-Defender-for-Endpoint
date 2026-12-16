# Azure-Defender-for-Endpoint

***Project Overview

This Azure lab gave me the opportunity to work with user accounts, access management, endpoint protection, and security incident investigations.
I created employee test accounts in Microsoft Entra ID and assigned permissions based on their roles. I deployed a Windows Server virtual machine and connected it to Microsoft Defender for Endpoint to monitor its activity. I then generated suspicious PowerShell activity to test threat detection, examined the alert triggered by Defender, and used Live Response to investigate the endpoint remotely. I also worked with KQL to review authentication logs and identify repeated failed sign-in attempts.





***WHAT I LEARNED

This lab gave me the chance to put my cybersecurity knowledge into practice and learn more about how security investigations are carried out. I worked on creating user accounts, assigning permissions, setting up a Windows endpoint, and connecting it to Microsoft Defender for Endpoint. I also tested suspicious activities to see how alerts are generated and how they can be investigated. I found it especially interesting to examine process activity and use Live Response to get a closer look at what was happening on the device. In addition, I practiced using KQL to search for failed login attempts.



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





1. Microsoft Azure Windows Server Deployment


Effective threat detection requires a controlled target system capable of generating real-world telemetry.
I created a Windows Server virtual machine in Microsoft Azure named Windowslabserver to act as the main target endpoint for this lab.
I used this server to onboard Microsoft Defender for Endpoint, run attack simulations, monitor for security events, and practice incident investigation.


<img width="611" height="339" alt="WINDLAB" src="https://github.com/user-attachments/assets/8963f3f1-7804-4eb7-850f-de6ede2ab1e9" />



2. Azure Infrastructure Deployment & Identity Governance(IAM)
   
** OBJECTIVE

Develop a secure identity baseline in Microsoft Azure by setting up user accounts and configuring Role-Based Access Control(RBAC)


** Primary Focus

Prevent unauthorized access and minimize potential security breaches by enforcing the Principle of Least Privilege (PoLP) and isolating permissions across cloud resources.

1. Azure Entra ID: User Accounts

<img width="722" height="181" alt="users" src="https://github.com/user-attachments/assets/77c70913-6f8a-44dd-86bd-d03d5ca6432e" />





*** Break-Glass Emergency Access: Provisioned a dedicated, cloud-only emergency administrator account to guarantee tenant recovery during identity provider outages or accidental admin lockouts.


3. Role-Base Access Control(RBAC) Implementation

Creating the user accounts was only the first step, as giving everyone unrestricted access puts the entire environment at risk. To prevent this, I applied the Principle of Least Privilege (PoLP) and configured Microsoft Entra ID roles across the tenant and subscription levels so each team only has the exact access they need, as shown below:

  

Nasen:(IT / Development) — Global Administrator | Tenant / Directory
      Granted full administrative control across Microsoft Entra ID and connected services to manage directory configurations, security policies, and identity governance.

Lice:(Security) — Security Reader | Subscription
      Scoped permissions to audit configurations, triage security alerts, and monitor compliance in Microsoft Defender for Cloud without altering production workloads.

Umar:(HR) — Reader | Subscription
      Enforced read-only visibility into resource inventories and service availability with zero write, create, or delete permissions.


 <img width="1770" height="568" alt="RBAC" src="https://github.com/user-attachments/assets/7f68fb69-ab3c-44ec-ae88-675bddb4d90e" />


 
<img width="1138" height="334" alt="Screenshot 2026-12-02 212305" src="https://github.com/user-attachments/assets/3c3e8d7a-789c-45f1-9501-ce12ad710169" />


 
 *** Security & Access Management

 *** Security & Resilience Controls

***  Blast Radius Containment: Enforced least-privilege access to minimize the impact of compromised credentials.


***  Separation of Duties: Separated administrative, security, and auditing responsibilities to protect production resources.


*** Security Outcome: Reduced the attack surface, strengthened access control, minimized unauthorized changes, and protected critical infrastructure through role-based permissions and separation of duties.

Note: Global Administrator privileges are reserved for authorized administrators and should be used only when necessary due to their tenant-wide impact.



4.  Network Security Groups (NSGs) – Network security configuration.

   In Microsoft Azure, a Network Security Group (NSG) acts as a virtual firewall that controls inbound and outbound traffic for cloud resources. Because leaving application and management ports exposed to unauthorized traffic is one of the fastest ways to compromise a cloud environment, I built a dedicated resource group called workshoplab1 and configured Windowslabserver-nsg to enforce strict inbound access controls.

 
*** Key Takeaways & Implementation

Blocking Unauthorized Application Traffic: Created a custom inbound deny rule at priority 100 to block traffic on port 8080 from a specific source IP address (40.87.160.0).


Scoped Management & Defender Access: Verified that automated management rules for Microsoft Defender (port 6516) at priorities 4095 and 4096 are strictly scoped to approved source and internal destination IPs.

Controlling Rule Priority & Default-Deny: Since Azure processes rules from lowest number to highest, placing the custom block rule at priority 100 ensures it triggers before broader rules, while the default DenyAllInbound rule (65500) drops all remaining unapproved public traffic.

<img width="1882" height="787" alt="NSG 2" src="https://github.com/user-attachments/assets/256e1f6d-b20f-4161-939f-bcfedd26b53c" />

   

5. Cloud Security Monitoring: Windows Home Lab to Microsoft Sentinel


In this hands-on lab, I built an end-to-end cloud security monitoring pipeline in Microsoft Azure that streams Windows security event logs from a local home lab virtual machine into the cloud for centralized analysis and threat detection.



*** Architecture Overview




The pipeline captures local telemetry from a Home Lab Windows VM and routes it through three core Azure services:


1. Azure Storage Account:

Provides cost-effective, long-term log retention and backup for raw event data.

<img width="975" height="394" alt="STORAGE" src="https://github.com/user-attachments/assets/b0ccd314-5352-47b6-ba80-29216f58296b" />


2. Log Analytics Workspace:

Serves as the central ingestion engine where incoming security logs are aggregated, indexed, and prepared for KQL analysis.



<img width="1293" height="372" alt="image (5)" src="https://github.com/user-attachments/assets/36cecb28-d7e2-4119-b5ae-19b8b489249f" />


<img width="1355" height="547" alt="monitor Log" src="https://github.com/user-attachments/assets/f185e101-9bda-4319-bcab-e6dabe9d5735" />


3. Microsoft Sentinel 


Layered directly on top of an Azure Log Analytics Workspace, Microsoft Sentinel serves as the SIEM and SOAR core, running scheduled KQL analytics rules to detect threats and automate incident response.


<img width="1562" height="680" alt="Screenshot 2026-11-30 033737" src="https://github.com/user-attachments/assets/b1de4e14-cecc-4ada-9941-698dd9be9442" />




***Deploying the Windows Security Events Solution

To establish host visibility, I deployed the Windows Security Events solution from the Content Hub, configuring the Azure Monitor Agent (AMA) connector to stream security logs into the workspace and staging 75 pre-built detection assets (including 22 analytics rule 

templates) for active monitoring.



<img width="1513" height="830" alt="SEC EV" src="https://github.com/user-attachments/assets/55a87420-7cc3-4874-9487-cf890557a4d6" />

 





Endpoint Sensor Verification


Before creating any alerts, I checked windowlabserver using PowerShell to make sure Microsoft Defender was running and connected to my tenant:

** Sense Service: Running

** OnboardingState: 1 (Enrolled)


<img width="1352" height="755" alt="05-mde-onboarding" src="https://github.com/user-attachments/assets/2448484d-8fe4-428e-9ba3-6a7fb810ab66" />









Architecture & Detection Highlights


Once the Windows logs were flowing into Log Analytics, I set up two KQL detections mapped to the MITRE ATT&CK framework to catch network scans and failed login spikes.


1. Suspicious Inbound Traffic on High-Risk Ports
   
   
This query checks Azure Network Watcher flow logs for inbound traffic hitting common remote management ports (like RDP 3389 and SSH 22) from external IPs.

* Data Table: NTANetAnalytics

* MITRE ATT&CK: Initial Access / Lateral Movement (T1133, T1021)





kql

NTANetAnalytics

| where TimeGenerated > ago(1h)

| where SubType == "FlowLog"

| where FlowDirection == "I" // Inbound traffic

| where DestPort in (22, 3389, 5985, 5986)

| summarize FlowCount = sum(AllowedInFlows + DeniedInFlows), Allowed = sum(AllowedInFlows), Denied = sum(DeniedInFlows) by SrcIp, DestIp, DestPort, FlowStatus

| where FlowCount > 10

| order by FlowCount desc




<img width="1309" height="685" alt="query" src="https://github.com/user-attachments/assets/14ba0b5c-9e6f-4238-8b21-c50af963c9f8" />







2. RDP Brute-Force / Failed Logon Spike
   
This scheduled rule watches Windows Security logs on windowlabserver for repeated failed logins (Event ID 4625) over a one-hour window and automatically opens a Sentinel incident when detected.

Data Table: SecurityEvent

MITRE ATT&CK: Credential Access (T1110 - Brute Force)


kql
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(5hrs)
| summarize failure_count = count() by IpAddress, Activity, Computer
Use code with caution.


Rule Configuration:

Rule Name: Groupforce Attempts

Severity: Medium

Schedule & Lookback: Runs every 5 hours over a 5-hour lookback window

Incident Creation: Enabled (triggers automatically when results exceed 0)


<img width="1358" height="789" alt="rule" src="https://github.com/user-attachments/assets/29733eb0-cfa9-45a6-8d1d-ff18c15d8be3" />




*** Fileless PowerShell Attack Investigation

This lab simulated a fileless PowerShell attack that used Base64 and XOR encoding to hide in memory and bypass basic antivirus scans.

Defender for Endpoint caught it through behavioral monitoring—flagging the suspicious PowerShell launch, decoding the hidden script, and triggering an immediate alert.


**Investigation Steps


* Action:  I opened the alert in the MDE dashboard and reviewed the process tree to see what other programs or files the script tried to launch.
  
Tools I used: Defender Security Center for alert triage and Advanced Hunting (KQL) to check logs for suspicious network activity.

* What stood out: Long strings of scrambled text in the PowerShell logs.

PowerShell attempting to connect to the outside internet.

Unscrambled code pointing to suspicious external IP addresses.






<img width="569" height="254" alt="advance hunting2 png1" src="https://github.com/user-attachments/assets/b52c2d3f-da4b-4743-ad7f-1b907f848de1" />











<img width="752" height="341" alt="na" src="https://github.com/user-attachments/assets/1073b3e9-5134-493e-9acd-6bb6a81d8216" />









Microsoft Defender for Endpoint flagged unusual process activity on the Windows Server with a Medium-severity alert.

I inspected the alert and walked through the process tree to verify how the script ran and why it triggered detection:

Scope: Alert severity, targeted host, and active user session

Execution Chain: Which program started what during the attack

Behavior: Anomalous activity tied to the simulated script



<img width="622" height="315" alt="med" src="https://github.com/user-attachments/assets/34c63eed-1c41-4156-a503-7b7a8767a169" />




















