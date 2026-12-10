Install Velociraptor server on Ubuntu
Update Ubuntu
sudo apt update && sudo apt upgrade –y
 Install required packages
sudo apt install curl wget -y
Download Velociraptor binary (Linux AMD64)
Download the latest Velociraptor release
wget https://github.com/Velocidex/velociraptor/releases/download/v0.77.3/velociraptor-v0.77.3-linuxamd64.
gz
Extract the downloaded file
Install the new Velociraptor binary
From the directory where the file is saved:
chmod +x velociraptor-v0.77.3-linux-amd64
sudo mv velociraptor-v0.77.3-linux-amd64 /usr/local/bin/velociraptor
 Verifying path and working:
velociraptor version
I successfully installed the net-tools package on ubuntu for network troubleshooting.
To identify the ubuntu VM ip address, I used this command to communicate between velociraptor server
and windows 11 client.
I generated velociraptor configuration using the velociraptor config gereate command to prepare the
server and client configuration.
This setting support forensic data storage, logging and secure communication between the server and
enrolled client.
I configured the velociraptor server network settings using the ubuntu IP address 192.168.126.134. Port
8000 for client-server communication and port 8889 for accessing the velociraptor GUI.
Verify server configuration
Start the Velociraptor server
Velociraptor version 0.77.3 was successfully installed and configured on an Ubuntu virtual machine using
VMware Workstation. The server was started successfully, and the graphical user interface was accessed
through Firefox using https://127.0.0.1:8889. I successfully logged in using the administrator account. The
welcome page confirms that the Velociraptor server and web interface are operational.
Verify the client configuration file & Verify the server IP address
The Velociraptor client configuration file was successfully generated from the server configuration file
using administrator privileges. The configuration was verified using the
that the client is configured to communicate with the Velocirapt
 Client Enrollment
I use Windows 11 VMware virtual machine as the client and Ubuntu as the server.
grep command, which confirmed
Velociraptor server at https://192.168.126.134:8000/
8000/.
I selected the Server.Utils.CreateMSI artefact in the velociraptor
create a Windows MSI installation package, This package includes the client configuration required to
connect and enrol the windows 11 endpoint with the velociraptor server.
GUI and configured the parameters to


I located the downloaded velociraptor MSI installation package in ubuntu and copied it to the VMware
shared - /mnt/hgfs/VMshare/
I verified the file transfer using ls –lh command, this makes the package available for installation on the
windows 11 virtual machine.
Velociraptor MSI package successfully installed in Windows 11 Vmware.
 Client Enrollment Findings
Parameter Observed result
Client ID C.fe80fdbc93c1d21d
Agent version 0.77.3
Hostname Sonal
FQDN Sonal.localdomain
Operating system windows
OS release Microsoft Windows 11 Pro 26H2
Architecture Amd64
Client IP address 192.168.126.130
Server IP address 192.168.126.134
Enrollment Successful
After successfully installing the Velociraptor client on the Windows 11 virtual machine, I accessed the
Velociraptor server GUI on Ubuntu and searched for registered clients. The Windows client appeared
successfully with its unique client ID, hostname, operating system, agent version, IP address and
architecture.
The server identified the Windows endpoint as Sonal.localdomain with the IP address 192.168.126.130.
This confirmed successful client enrollment and communication between the Windows 11 client and the
Ubuntu Velociraptor server. The environment is now ready for remote forensic artifact collection.
First collected Artifacts –Windows.System.Pslist


I successfully executed the Windows.System.Pslist artefact using celociraptor to collect running process
information from the Windows 11 endpoint. The Collection was completed in 11.70 seconds and return
142 process records. The result includes process names, Process ID, Parent Process ID, Creation time,
Command-line arguments and privilege information. This information helps security analyst identify
suspicious processs, investigate unauthorized activities and detect potential security threats on the
endpoint.
Performing Second Forensic Collection –Windows.System.Powershell.PSReadline

Windows.System.Powershell.PSReadline artifact was successfully executed using velociraptor to collect
Powershell command History from windows 11 endpoints. The collected result include previous entered
powerShell commands, usernames, line numbers and history filepaths. This forensic information helps
security analysts investigate suspicious command execution and identity potentially malicious activities.
Conclusion:
In this assignment, I successfully installed and configured Velociraptor version 0.77.3 on an
Ubuntu virtual machine and enrolled a Windows 11 endpoint. I verified successful
communication between the server and client using network connectivity testing and the
Velociraptor GUI. I also performed two remote forensic artifact collections:
 Windows.System.Pslist – Returned 142 process
 Windows.System.Powershell.PSReadline – Returned 124 processes, successfully retrieved
PowerShell command history from the Windows endpoint.
This practical assignment helped me understand endpoint monitoring, remote evidence
collection, threat hunting and the importance of digital forensic tools in incident response. All
activities were performed within a controlled virtual environment
