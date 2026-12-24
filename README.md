# Wazuh 5.0 Home SIEM lab
SIEM home lab I used to get hands on experience at navigating through a SIEM and incorporating Ai in threat hunting 

# Goal
Detect failed logins on windows and Linux endpoints and alert on repeated failures.

# Setup 
Using VMware Workstation Pro as my hypervisor, I created 3 separate virtual machines. My first VM was configured as a Linux ubuntu server with 8GB of memory 4 processor cores and a maximum of 50GB of hard disk space, and it served as my Wazuh manager for this lab. My second VM was also configured as a Linux ubuntu server with 4GB of memory, 2 processor cores, and a maximum of 25GB of hard disk space, this VM served as my Linux endpoint and one of my 2 Wazuh agents. My third and last VM was configured as a windows 10 pro computer with 4GB of memory, 2 processor cores, and a maximum of 60GB of hard disk space, this VM served as my windows endpoint and my second  Wazuh agent. 

# What I did/ built 
- Collected Windows security events classified as event ID 4625 and Linux SSH failures classified as Failed password, after simulating a brute force attempts through incorrect passwords on my windows endpoint, and incorrect password inputs to my Linux endpoint via SSH from my host machine.
- Created a custom alert in Wazuh that fires on 3+ failed logins in 5 minutes from any agent.
- Connected the Wazuh AI assistant with privacy mode enabled to read through findings 

# Troubleshooting 

**Problem:** Both agents showed as active, but the dashboard stayed empty.

**Investigation:** I checked the manager log and found indexing failures. The Wazuh indexer had switched itself to read-only after the server's disk passed its flood-stage limit, so incoming data was rejected. Running `df -h` showed the root volume at 93% full (21 GB of 24 GB), even though my virtual disk was 50 GB. `lsblk` and `vgs` showed that only about half of the disk was assigned to the root volume.

**Fix:** I extended the logical volume with `lvextend -r -l +100%FREE`, which gave the system the unused space. Data then started flowing into the dashboard.


# What I learned 
- A VM's virtual disk size and the space the filesystem can actually use are separate layers (disk, partition, volume group, logical volume). Making the disk bigger doesn't automatically make the root volume bigger.
- "Agent active" only means the agent can reach the manager. It doesn't mean data is being stored, so I now check the manager log first.
- Wazuh 5.0 uses new field names (for example `event.code` and `source.ip`). Opening an event in Discover and reading its fields showed me what to filter on when searching logs and building alerts.
- I connected the Wazuh AI Assistant to a free-tier model with privacy mode enabled. It can answer questions about agents and findings, but I ran into malformed tool-call errors and rate limits, and it missed my Ubuntu findings. It works from findings and agent status, not raw logs, and its reliability depends on the model.


# Screenshots 
![Wazuh server VM](<VM specs- server .png>)
*Wazuh server: 8 GB RAM, 4 cores, 50 GB disk.*

![Ubuntu agent VM](<VM specs- Linuxendpoint.png>)
*Ubuntu agent: 4 GB RAM, 2 cores, 25 GB disk.*

![Windows agent VM](<VM specs- Windosendpoint.png>)
*Windows 10 Pro agent: 4 GB RAM, 2 cores, 60 GB disk.*

![Both agents active](<active agents.png>)
*Both agents enrolled and reporting as active on Wazuh 5.0.*

![Failed Windows logons](<Windows failed logins .png>)
*Failed Windows logons (event ID 4625) collected from the Windows agent.*

![Event fields](<Event fields .png>)
*An expanded event showing the Wazuh 5.0 field names I used for filters and alerts.*

![Failed SSH logins](<Linux failed passwords .png>)
*Failed SSH logins ("Failed password") collected from the Ubuntu agent.*

![Findings](<findings .png>)
*Findings generated for both Windows and Ubuntu failed logins.*

![Monitor configuration](<alert config.png>)
*Custom monitor that runs every minute against the Wazuh events index.*

![Active alert](<alerts in action .png>)
*Alert firing after 3 or more failed logins within 5 minutes.*

![AI privacy settings](<AI agent settings .png>)
*AI Assistant privacy mode enabled by default, with the per-chat override turned off.*

![AI answer](<AI in action .png>)
*The assistant answering a specific question about failed SSH logins on the Ubuntu agent, with 27 findings tagged MITRE T1110 (Brute Force).*

![Rate limit errors](<Failed AI prompts .png>)
*Free-tier rate-limit errors after repeating a broad question.*




# Next steps 
- Alert per source IP instead of across all agents, to reduce false alarms
- Add a notification channel so the alert sends a message
- Tune a detection rule for SSH brute force
- Test the AI Assistant with a different model or provider
