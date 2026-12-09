# Build a Working SIEM with Wazuh
# Collect, detect, alert and hunt
 
 
 
 
# Install curl
 

# Verify Hostname :
 

# Download Wazuh 4.14
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
 
 
 




# Step 7: Verify Wazuh services
1.	Wazuh-manager
 





2.	.wazuh-indexer
 





3.	Wazuh-dashboard
 
 




# Evidence folder created 
 
	Dashboard screenshot taken :



# Exercise 1: Installation of Wazuh SIEM Server
The purpose of this exercise was to deploy a working Security Information and Event Management (SIEM) platform using Wazuh 4.14. An Ubuntu virtual machine was configured in VMware Workstation with the required CPU, memory, storage, and network resources.
The Wazuh all-in-one installation script was used to install the Wazuh Manager, Indexer, and Dashboard. After installation, the status of each service was verified, and the web dashboard was accessed using the administrator credentials.
This exercise established a centralized security monitoring platform that will be used to collect endpoint logs, detect suspicious activities, generate security alerts, and perform threat hunting.
Evidence: Insert screenshot ex1-dashboard.png here.
Exercise 2: Enrol the Linux endpoint
Agent selected:
 
 
# Setup of wuzuh agent on Ubuntu linux_ep
 
# Start up wazuh-agent
 
 
# Saves screenshot 2 as ex2-agent.png

 
# Exercise 3: SSH brute force and active response
Checking SSH is running
 
Created labuser
 

Verify Authentication logs
 
Connecting ubuntu linux-ep with kali virtual machine
 
Checked Firewall in ubuntu endpoint
Sudo ufw status
 
 
Connection from kali linux to ubuntu using ssh and verify the logged-in user
 
Verify Authentication logs 
 
 The wazuh agent was successfully configured and connected to the wazuh server. The dashboard confirms that the linux endpoint (linux-ep) is active and communicating with the server for centralized security monitoring and event collection.
 
#Exercise 4: Netcat detection with auditd
# Create Audit rule :
 
Load the Audit Rule :
 
Verify the rule
 Configure the wazuh Agent
 
 
 
 
# Part B: custom rule
1. On wazuh-server create the list. Each line is key colon:
printf 'nc:\nncat:\nnetcat:\n' | sudo tee /var/ossec/etc/lists/suspicious-programs
sudo chown wazuh:wazuh /var/ossec/etc/lists/suspicious-programs
 
Add Ruleset:
 
# Create Custom Rule 100210 :
1.	Append this rule to /var/ossec/etc/rules/local_rules.xml:
 
 
Restart wazuh-manager
 
 
Save Custom Rule:
The custom rule 100210 was successfully saved as ex4-rule.txt.This rule detects Netcat execution and generate a level 12 security alert using the suspicious-programs list. It is mapped to MITRE ATT&CK technique T1059.
 
A Network administrator may legitimately use netCat to check whether a network port is open. I would modify the rule to exclude approved connectivity tests performed by authorized administrators on trusted systems to reduce false-positive alerts.




# Exercise 5: SYN flood detection with Suricata
- Install suricata
 
- Indentify network interface

1. Edit /etc/suricata/suricata.yaml. Under af-packet set interface to your lab NIC. Under rule-files add
- local.rules. Check that default-rule-path matches the folder where you create the file (usually
/var/lib/suricata/rules).

2.	Create the local rule file /var/lib/suricata/rules/local.rules with one line:

alert tcp any any -> $HOME_NET any (msg:"LAB TCP SYN flood"; flags:S; threshold: type both,
track by_dst, count 100, seconds 5; classtype:attempted-dos; sid:9000001; rev:1;)
 

1.	Test and restart: sudo suricata -T -c /etc/suricata/suricata.yaml && sudo systemctl restart suricata
 
2. Tell the Wazuh agent to read Suricata output. Add to /var/ossec/etc/ossec.conf on linux-ep and
restart the agent:
 
<localfile>
<log_format>json</log_format>
<location>/var/log/suricata/eve.json</location>
</localfile>
 
Verify Suricata log monitoring
 
Start Kali Linux :
 
Verifying network traffic on ubuntu
 
Verify Suricata alert Monitoring
 
The Suricata IDS was successfully intergrated with wazuh to monitor network traffic and generate security alerts.The Wazuh dashboard received and displayed a suricata alert from the linux endpoint (linux_ep) confirming successful log forwarding and centralized security monitoring.
 



