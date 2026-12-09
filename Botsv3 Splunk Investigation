# #Part A: Set up lab
Step 1: Install Splunk Enterprise

I have choose Linux installation Package

Here I am able to login splunk enterprise.

Step 2: Download the dataset

Step 3: Uncompress into the correct folder

Step 4: Restart Splunk and verify

Restart Splunk again:

# #Part B: The five tasks
 Demo 1, the tstats search
| tstats count WHERE index=botsv3 BY sourcetype
| sort - count
This command counts events for each sourcetype in the botsv3 index and sorts the results from
largest to smallest

Following are the three hosts produced the most events.

Task 2: The exposed bucket
For this task, you will investigate an Amazon S3 bucket that was accidentally made public, determine
how long it remained public, and identify which files were uploaded during that period.
index=botsv3 eventName=PutBucketAcl
| table _time eventName sourceIPAddress userAgent requestParameters.bucketName
requestParameters.acl _raw
| sort 0 _time
Shows the ACL change calls and their source. Source IP 107.77.212.175 and user agent
signin.amazonaws.com. Inspect the ACL policy in the raw events to confirm opening versus closing.

From the two event times, calculate how many minutes the bucket was public.
Use this formula:
Duration (minutes)={Closing time-Opening time}/60
I calculate the time difference in Splunk after identifying the two events:
Index=”botsv3” eventName=”PutBucketAcl”| sort -_time|table _time eventName sourceIPAddress
userAgent requestParameters.bucketName requestParameters.acl
Explanation : This SPL query searches the BOTS v3 dataset for AWS S3 PutBucketAcl events, which
indicate changes to bucket access permissions. The sort -_time command displays the newest events
first, while the table command shows the event time, event name, source IP address, user agent, bucket
name, and ACL settings. This helps a SOC analyst investigate who changed the bucket permissions and
when the changes occurred.

The S3 bucket was made public through a PutBucketAcl operation.
 Source IP address: 107.77.212.175
 User agent: signin.amazonaws.com
Two PutBucketAcl events occurred at the following times:
 Opening time: August 20, 2018, at 09:01:46
 Closing time: August 20, 2018, at 09:57:54

Calculation:
Closing time − Opening time
09:57:54 − 09:01:46 = 00:56:08
Convert to minutes:56+8/60=56.13 minutes
The S3 bucket was publicly exposed for 56 minutes and 8 seconds (approximately 56.13 minutes) on
August 20, 2018.
|tstats count where index=botsv3 by sourcetype| search sourcetype=”*s3*”
Explanation : This SPL query counts events in the BOTS v3 dataset grouped by sourcetype using the
tstats command. The search command filters the results to show only sourcetypes containing s3.
Using the S3 access log search, list each upload with its time and source address. State which uploads
happened while the bucket was public and which happened after it was closed.

Index=”botsv3” “REST.PUT.OBJECT”|table _time sourcetype bucket key remoteip operation |sort _time
This SPL query searches the BOTS v3 dataset for AWS S3 file upload activities (REST.PUT.OBJECT). It
displays the upload time, bucket name, file name, source IP address, and operation type. The results are
sorted chronologically to help identify which files were uploaded while the S3 bucket was publicly
accessible and which were uploaded after it was closed.

# #Task 3: When did the mining start?
Starting point: Demo 5, the Coinhive DNS search and the Symantec search.
1. Change the DNS search so that it returns, for the host involved, the number of distinct Coinhive names,
the time of the first lookup and the time of the last lookup. Hint: dc(), min(_time), max(_time) and convert
ctime().
For this task, I investigate Coinhive cryptocurrency-mining activity in the BOTS v3 dataset and compare
the first suspicious DNS lookup with the first Symantec antivirus alert.
index=botsv3 eventName=PutBucketAcl
| stats earliest(_time) AS opened latest(_time) AS closed
| eval duration_seconds=closed-opened, duration_minutes=round(duration_seconds/60,2)
| convert ctime(opened) ctime(closed)
Calculates the difference between the two ACL events. Submitted times 09:01:46 and 09:57:54 yield 56
minutes 8 seconds, or 56.13 minutes, assuming these correspond to public opening and closing.

Index=”botsv3” sourcetype=”stream:dns” “coinhive” |stats dc(query) As distinct_coinhive_names
min(_time) As first_lookup max(_time) as last_lookup by host| convert ctime(first_lookup)
ctime(last_lookup)
Explanation: This SPL query searches the BOTS v3 dataset for DNS activity related to Coinhive
cryptocurrency mining. The dc(query) function counts unique Coinhive domain names, while min(_time)
and max(_time) identify the first and last DNS lookups for each host. The convert ctime() command
changes timestamps into a readable format. This helps SOC analysts identify affected hosts and
determine when suspicious mining-related DNS activity started and ended.

2. Run the Symantec search from class and note the first_seen time. 3. In two or three sentences: which
came first, the first DNS lookup or the first antivirus alert, and what does the gap tell a SOC about relying
on antivirus alone?

1. Coinhive DNS Activity
Host: BSTOLL-L
 Number of distinct Coinhive names: 6
 First DNS lookup: 08/20/2018 09:37:33.910
 Last DNS lookup: 08/20/2018 09:39:20.185
Host: MKRAEUS-L
 Number of distinct Coinhive names: 0
 First DNS lookup: 08/20/2018 09:27:17.402
 Last DNS lookup: 08/20/2018 09:28:23.193
The DNS search returned 28 events across two hosts. BSTOLL-L had six distinct Coinhive names, while
MKRAEUS-L returned zero distinct names using the query field.
2. Symantec Antivirus Detection
First seen: Not yet determined.
The earliest Coinhive-related DNS activity appeared on MKRAEUS-L at 08/20/2018 09:27:17.402,
followed by activity on BSTOLL-L at 08/20/2018 09:37:33.910. The first Symantec antivirus alert must be
identified before determining which occurred first and calculating the detection gap. Comparing DNS
activity with antivirus alerts helps a SOC understand whether network monitoring can identify suspicious
activity earlier than endpoint antivirus.
Task 4: Two machines, two footholds

1. The class search for svcvnc with event codes 4732 and 4728 returns three events. For each one,
report the time, the event code and the group that svcvnc was added to.
Demo 6:
Index=”botsv3” “svcvnc” (EventCode=4732 OR EventCode=4728) |table _time host EventCode
Group_Name TargetUserName MemberName | sort 0 _time
Explanation : This SPL query searches the BOTS v3 dataset for Windows security events showing the
svcvnc account being added to security groups. EventCode 4732 identifies additions to local security
groups, while 4728 identifies additions to global security groups. The results display the time, host, event
code, group name, target username, and member name in chronological order.

Windows Event ID 4720, which records user account creation:
Index=”botsv3” EventCode=4720 “svcvnc” | table _time host EventCode Group_Name TargetUserName
MemberName |sort _time
Explanation : This SPL query searches the BOTS v3 dataset for Windows Security EventCode 4720,
which indicates that a new user account was created. It specifically looks for the account svcvnc and
displays the event time, host, event code, and available account details in chronological order.

On the server hoth, report the time of the second useradd command and the time the netcat listener
started. How many minutes apart are they?
Demo 7: useradd command on hoth
Index=”botsv3” host=”hoth” “useradd”| table _time host _raw | sort _time
Explanation : This SPL query searches the BOTS v3 dataset for user account creation activities on the
Linux host hoth. The keyword useradd identifies events related to creating new user accounts. The table
command displays the timestamp, hostname, and complete log message, while sort _time arranges
events chronologically. This helps SOC analysts detect suspicious account creation and investigate
potential unauthorized access or privilege escalation.

Demo 8: netcat listener started
Index=”botsv3” “hoth” “netcat” | table _time host _raw | sort _time
Explanation : This SPL query searches the BOTS v3 dataset for user account creation activities on the
Linux host hoth. The keyword useradd identifies events related to creating new user accounts.

The account svcvnc was created by an account that must be identified from Windows Security Event
4720.
Index=”botsv3” EventCode=4720 “svcvnc” |table _time SubjectUserName TargetUsername _raw
Explanation : This SPL query searches the BOTS v3 dataset for Windows Security EventCode 4720,
which indicates the creation of a new user account. It identifies the account svcvnc, displays who created
the account (SubjectUserName), the account that was created (TargetUserName), and the complete
event details (_raw).

The Windows account svcvnc was created by FyodorMalteskesko from the AzureAD domain
(AzureAD\FyodorMalteskesko).
This information is found in the Subject section of the raw Windows Security Event 4720 (A user account
was created). The Account Name field identifies the user who created the account, while the New
Account section confirms that the newly created account was svcvnc.
Linux server hoth
 server: hoth
 Linux account created: tomcat7
 Account creation log time: August 20, 2018, at 07:24:44
Useradd command
Index=”botsv3” “useradd” | table _time host raw |sort 0_time
Explanation : This SPL query searches the BOTS v3 dataset for Linux user account creation activities
using the useradd command.

Netcat Listener
Index=”botsv3” “nc” “listen”| table _time host sourcetype _raw |sort 0_time
Explanation : This SPL query searches the BOTS v3 dataset for events containing nc (Netcat) and listen,
which indicate a Netcat listener. The table command displays the event time, hostname, log source, and
complete log message.

Useradd – 09:33:19 (second event)
Netcat – 10:49:05
Disfference of Minutes – 75 minutes and 46 seconds approximate
Both the Windows account svcvnc and the Linux account tomcat7 were named to resemble legitimate
system services. Attackers use such names to make malicious accounts appear normal, avoid detection
by administrators, and maintain unauthorized access to compromised systems.

Task 5: Trace the Scanner and Tell the Story
In this task, I investigate hdoor.exe, identify which program launched it, build a cybersecurity incident
timeline using the BOTS v3 dataset, and create a Splunk alert to detect similar activity.
1. Add a rex line to the hdoor.exe search that extracts the Sysmon field ParentImage, and add it to the
table. Which program launched hdoor.exe?
Index=”botsv3” hdoor.exe | table _time host sourcetype _raw |sort 0 _time
Explanation : This SPL query searches the BOTS v3 dataset for events related to hdoor.exe, a potentially
suspicious executable.

Sysmon events:

The hdoor.exe activity was identified on the Windows host FYODOR-L using Sysmon logs
(XmlWinEventLog:Microsoft-Windows-Sysmon/Operational). The program responsible for launching
hdoor.exe is recorded in the ParentImage field of the process creation event and still needs to be
confirmed from the extracted result.

Incident Timeline
Date : August 20,2018
Time (Splunk) Host / Service What happened Sourcetype
06:08:17 FYODOR-L Windows account svcvnc
was created by
AzureAD\FyodorMalteskesko
(Event 4720

WinEventLog:Security

06:42:49 FYODOR-L First observed Sysmon event
matching hdoor.exe; the
exact process activity needs
verification.

XmlWinEventLog:Microsoft-
Windows-
Sysmon/Operational

06:43:10 FYODOR-L Windows process creation
event (4688) mentioning
hdoor.exe was recorded

WinEventLog:Security

07:24:44 hoth Linux account tomcat7 was
created through useradd.

Linux system log — exact
sourcetype to verify

09:27:17.402 MKRAEUS-L First observed Coinhive-
related DNS event on this
host.

stream:dns

09:37:33.910 BSTOLL-L First observed Coinhive-
related DNS event on this
host.

stream:dns

The incident timeline shows suspicious activity across Windows and Linux systems, including the creation
of the Windows account svcvnc, events involving hdoor.exe, and the creation of the Linux account
tomcat7. The Linux syslog confirms that tomcat7 was created with UID 0 and GID 0, indicating root-level
privileges. Later, Coinhive-related DNS activity was observed on two Windows hosts, highlighting the
importance of correlating endpoint, system, and network logs during a SOC investigation.

Scheduled Alert to Detect Suspicious Account Creation
Selected event: Creation of the Linux account tomcat7 with root privileges (UID=0) on server hoth,
observed on August 20, 2018, at 07:24:44.
Index=”botsv3” sourcetype “useradd” “new user : “”UID=0” | table _time host sourcetype _raw
I selected the creation of the Linux account tomcat7 with UID=0 because unauthorized accounts with root
privileges pose a serious security risk.
