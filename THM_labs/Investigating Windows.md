# <div align="center">[Investigating Windows](https://tryhackme.com/room/investigatingwindows) </div>
<div align="center">A windows machine has been hacked, its your job to go investigate this windows machine and find clues to what the hacker might have done.</div>

# Introduction
- **Investigating Windows** is a Windows-based room that expects you to utilize your knowledge in navigating Event Viewer, Powershell, Task Scheduler as well as File Explorer.
I use the provided TryHackMe's Lab Machine in this room.

## Question 1
1. Whats the version and year of the windows machine?

To solve this, I simply have to go to **Settings** > **System** > **About**. I can see the answer under **Edition**.

<div align='center'>
	<img width="1196" height="837" src="https://github.com/user-attachments/assets/465856fd-854a-4762-93f2-4886586aacfd" />
</div>

```
Answer: Windows Server 2016
```

## Question 2
2. Which user logged in last?

To determine whose user logged in last, I have to go to the event logs. S I searched **Event Viewer** > Filter logs to `4624`.</br>As a reminder, `4624` is an Event ID records every successful logon on a Windows machine.

<div align='center'>
	<img width="1866" height="845" src="https://github.com/user-attachments/assets/512a7e18-44ca-46e3-a0c2-d556b75e4245" />
</div>

They'll be a lot of event logs. I have to scroll down further to see the answer. Eventually, I stumbled upon the 1/29/2021 log.

```
Answer: Administrator
```

## Question 3
3. When did John log onto the system last? (_Answer format: MM/DD/YYYY H:MM:SS AM/PM_)

I tried using the filter in Event View to include "John" with `4624` but the logs turned to 0.</p>So, I went to PowerShell and run this command `Get-Local User "John" | Select-Object Name, LastLogon`

<div align='center'>
	<img width="612" height="78" src="https://github.com/user-attachments/assets/bcfdbe41-da45-4efd-b369-988800b6ce91" />
</div>

```
Answer: 03/02/2019 5:48:32 PM
```

## Question 4
4. What IP does the system connect to when it first starts?

Upon start-up of the Lab machine, I can see the cmd pop up after a while.

<div align='center'>
	<img width="791" height="144" src="https://github.com/user-attachments/assets/98bf33e2-6b02-4e1e-9b7c-15cc2fd101b3" />
</div>

Otherwise, I can go to Run > `regedit.exe` to run **Registry Key** to double-check and go to `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run`
<div align='center'>
	<img width="1869" height="887" src="https://github.com/user-attachments/assets/3184e205-c34a-47da-8120-2f8050192184" />
</div>

By utilizing Powershell, I can also use  `Get-WmiObject Win32_StartupCommand | Select *` to get the IP address.
<div align='center'>
	<img width="951" height="840" src="https://github.com/user-attachments/assets/145166dd-fc97-48db-9786-e6fa343e0e8c" />
</div>

```
Answer: 10.34.2.3
```

## Question 5
5. What two accounts had administrative privileges (other than the Administrator user)? (_Answer format: List them in alphabetical order._)

In this question, I used `Get-LocalGroupMember -Group "Administrators"`</br>I got confused a moment that I included the `ssm-user` into account but THM is asking for other users.

<div align='center'>
	<img width="879" height="463" src="https://github.com/user-attachments/assets/5c52c3d0-78c7-4875-b716-042851b12078" />
</div>

Otherwise, you can run `lusrmgr.msc` in Run dialog. Go to **Groups** under Local Users & Groups (Local)

<div align ='center'>
	<img width="945" height="717" src="https://github.com/user-attachments/assets/89092306-2869-4275-8b2a-0eb6c8a83a32" />
</div>

```
Answer: Guest Jenny
```

## Question 6

6. Whats the name of the scheduled task that is malicous.

To check the scheduled tasks, go to **Task Scheduler**. There 2 tasks that are suspicious, to be specific, its the **Clean file system** & **falshupdate22**. </br>But **Clean File System**'s scheduled action is to run a `nc.sp1`; a netcat Powershell script.

<div align='center'>
	<img width="1873" height="886" src="https://github.com/user-attachments/assets/aa700423-500c-49b7-be30-58e3f1711f7c" />
</div>

```
Answer: Clean file system
```

## Question 7
7. What file was the task trying to run daily?

On the same window and identified malicious task, go to **Actions** to see more details about the task, including the task it's trying to run daily.

<div align='center'>
	<img width="971" height="468" src="https://github.com/user-attachments/assets/06972903-64fc-487d-9de0-d0215b5036bc" />
</div>

```
Answer: nc.ps1
```

## Question 8
8. What port did this file listen locally for?

The port has been indicated at the same **Action** tab at the screenshot above. It's next to the `-l`

```
Answer: 1348
```

## Question 9
9. When did Jenny last logon?
I tried to use `Get-LocalUser` command but there is no logs of "Jenny" logging in.

<div align='center'>
	<img width="670" height="170" src="https://github.com/user-attachments/assets/ccec09a3-9f1c-4dbd-8c67-246f958a24be" />
</div>

I can double check using `net user Jenny` in Windows Powershells.

<div align='center'>
	<img width="590" height="435" alt="image" src="https://github.com/user-attachments/assets/f52a8f15-4767-4773-ae73-3b8b185fafe2" />
</div>

```
Answer: Never
```

## Question 10
10. At what date did the compromise take place? (_Answer format: MM/DD/YYYY_)

We have identified where it is running as per in Question 7, so I'll need to go to `C:/` to look for the `TMP` folder.</p>In this question, I can see when does the TMP files created, thus this is when the compromise took place.
<div align='center'>
	<img width="1871" height="888" alt="image" src="https://github.com/user-attachments/assets/46d29eec-c9dc-4de6-bbfb-2ed2d661bb76" />
</div>

```
Answer: 03/02/2019
```

## Question 11
11. During the compromise, at what time did Windows first assign special privileges to a new logon? (_Answer format: MM/DD/YYYY HH:MM:SS AM/PM_)

I decided to use the Event Viewer to check the event logs at Security. I used the filter using the Event ID `4672`</br> Once again, as a reminder that `4672` Event ID typically refers to where Windows grants administrator-equivalent or sensitive user rights to a new logon session
<div align='center'>
<img width="1870" height="888" alt="image" src="https://github.com/user-attachments/assets/7553066d-b2d8-4df5-9ff9-b13c5205af2f" />
<img width="1872" height="884" alt="image" src="https://github.com/user-attachments/assets/ac313e34-817e-49ed-8a4d-f12f213c7895" />
</div>
Based on TryHackMe's hint, the seconds should be `:49` thus, the above screenshot is the answer.

```
Answer:03/02/2019 04:04:49 PM
```

## Question 12
12. What tool was used to get Windows passwords?

Upon opening the mim-out.txt, the answer has been indicated at 1st line.
<div align='center'>
	<img width="1867" height="888" alt="image" src="https://github.com/user-attachments/assets/45ae997e-d4c4-4477-ab35-162af73e6943" />
</div>

In scenarios where txt files might be malicious, I used the `get-filehash .\mim.exe | Format List` in Windows powershell to get the hash of the `min.exe`
<div align='center'>
	<img width="563" height="132" alt="image" src="https://github.com/user-attachments/assets/edfa7bf6-28ca-41da-b3ca-ba399e32f1c6" />
</div>

And with the Hash, I can search in VirusTotal and to determine its name.
<div align='center'>
	<img width="1857" height="920" alt="image" src="https://github.com/user-attachments/assets/8a4fc361-9bef-4f77-9794-adff4a673df1" />
</div>

```
Answer: Mimikatz
```

## Question 13
13. What was the attackers external control and command servers IP?

I started digging through logs, but it took me some time that I started to think the answer might not be there.</br>Eventually, I remember the hosts file under System32. I used `type C:/Windows/System32/drivers/etc/hosts` in Powershell to quickly print out the results of the `hosts`.
<div align='center'>
	<img width="532" height="484" alt="image" src="https://github.com/user-attachments/assets/62831fee-c912-47ae-b555-19863a07989e" />
</div>

```
Answer: 76.32.97.132
```

## Question 14
14. What was the extension name of the shell uploaded via the servers website?

The root folder where web content for the default website is typically located at `C:\inetpub\wwwroot`.

<div align='center'>
	<img width="1125" height="292" alt="image" src="https://github.com/user-attachments/assets/3ffd6e41-d6ca-44a3-8c6e-2c6062d91499" />\
</div>

```
Answer: .jps
```

## Question 15
15. What was the last port the attacker opened?

With TryHackMe's hint (Firewall), I checked the Firewall tab. At Inbound Rules, there's a allowed rule of "Allow outside connections for development".</br>Double-clicking that **Actions** tab will have its details pop up, I have to go to **Protocols & Ports** to see the port number.

<div align='center'>
	<img width="1875" height="846" alt="image" src="https://github.com/user-attachments/assets/8a4cbb5a-8582-44b2-b55b-1b91d6a35fc4" />
</div>

```
Answer: 1337
```

## Question 16
16. Check for DNS poisoning, what site was targeted?
In the question 13, we used `type C:/Windows/System32/drivers/etc/hosts`. The site is also printed out alongside the attacker's command servers IP address.

<div align='center'>
	<img width="532" height="484" alt="image" src="https://github.com/user-attachments/assets/12273f36-88c0-4b4f-b5ae-b41c8c71bfae" />
</div>

```
Answer: google.com
```
---
This concludes the Investigating Windows room.

<img width="1123" height="275" alt="image" src="https://github.com/user-attachments/assets/a8def78d-4ddb-40cb-bb88-b206246defd4" />

