1. Whats the version and year of the windows machine?
	- Go to **Settings** > **System** > **About**
![[Pasted image 20261221223935.png]]
2. Which user logged in last?
	- Go to **Event Viewer** > Filter logs to `4624` > look for the previous dates. 
![[Pasted image 20261221225758.png]]
3. When did John log onto the system last?
	Answer format: MM/DD/YYYY H:MM:SS AM/PM
	- I tried using the filter to include "John" with `4624` but the logs turned to 0. So, I went to PowerShell and run this command `Get-Local User "John" | Select-Object Name, LastLogon`
![[Pasted image 20261221230643.png]]
4. What IP does the system connect to when it first starts?
	- Upon start-up, you'll see the cmd pop up.
![[Pasted image 20261222184106.png]]
	- Otherwise, go to Run > `regedit.exe` to run **Registry Key**. Go to `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run`
![[Pasted image 20261222185153.png]]
	- By utilizing Powershell, I can also use  `Get-WmiObject Win32_StartupCommand | Select *` to get the IP address.
![[Pasted image 20261222185640.png]]
5. What two accounts had administrative privileges (other than the Administrator user)?
	Answer format: List them in alphabetical order.
	- In this question, I used `Get-LocalGroupMember -Group "Administrators"`
![[Pasted image 20261222190810.png]]
	- Otherwise, you can run `lusrmgr.msc` in Run dialog. Go to **Groups** under Local Users & Groups (Local)
![[Pasted image 20261222191053.png]]
6. Whats the name of the scheduled task that is malicous.
	- To check the scheduled tasks, go to **Task Scheduler**. There 2 tasks that are suspicious. The **Clean file system** & **falshupdate22**. But **Clean File System**'s scheduled action is to run a `nc.sp1`; a netcat Powershell script.
![[Pasted image 20261222191503.png]]
7. What file was the task trying to run daily?
	- On the same window and identified malicious task, go to **Actions**.
![[Pasted image 20261222191940.png]]
8. What port did this file listen locally for?
	As per the screenshot above, it is listening to`-l 1348
9. When did Jenny last logon?
	- I tried to use `Get-LocalUser` command but there is no logs of "Jenny" logging in.
![[Pasted image 20261222193228.png]]
	- We can double check using `net user Jenny`
![[Pasted image 20261222193324.png]]
10. At what date did the compromise take place?
	Answer format: MM/DD/YYYY
	- We have identified where it is running, so I'll need to go to `C://` to look for the `TMP` folder. 
![[Pasted image 20261222194154.png]]
11. During the compromise, at what time did Windows first assign special privileges to a new logon?
	Answer format: MM/DD/YYYY HH:MM:SS AM/PM
	- I decided to use the Event Viewer to check the event logs at Security. I used the filter using the Event ID `4672`
![[Pasted image 20261222201239.png]]
![[Pasted image 20261222201130.png]]
	- Based on TryHackMe's hint, the seconds should be `:49` thus, the above screenshot is the answer.
12. What tool was used to get Windows passwords?
	- Upon opening the mim-out.txt, we can see the answer
![[Pasted image 20261222201552.png]]
	- I also used the `get-filehash .\mim.exe | Format List` in Windows powershell.
![[Pasted image 20261222201958.png]]
	- And with the Hash, I can use VirusTotal and I can see the exe name.
![[Pasted image 20261222202050.png]]
13. What was the attackers external control and command servers IP?
	- I started digging through logs, but to no avail. Eventually, I remember the hosts file under System32. I used `type C:/Windows/System32/drivers/etc/hosts`
![[Pasted image 20261222202605.png]]
14. What was the extension name of the shell uploaded via the servers website?
	The root folder where web content for the default website is typically located at `C:\inetpub\wwwroot`. 
![[Pasted image 20261222204341.png]]
15. What was the last port the attacker opened?
	With TryHackMe's hint (Firewall), I checked the Firewall tab. At Inbound Rules, there's a allowed rule of "Allow outside connections for development".
![[Pasted image 20261222203715.png]]
16. Check for DNS poisoning, what site was targeted?
	In the question 14, 
![[Pasted image 20261222204058.png]]