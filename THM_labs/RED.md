<img width="527" height="45" alt="image" src="https://github.com/user-attachments/assets/f3bc1014-d763-45ca-a677-9d70452e8813" /># Red
A classic battle for the ages.

The match has started, and Red has taken the lead on you.
But you are Blue, and only you can take Red down.

However, Red has implemented some defense mechanisms that will make the battle a bit difficult:
1. Red has been known to kick adversaries out of the machine. Is there a way around it?
2. Red likes to change adversaries' passwords but tends to keep them relatively the same. 
3. Red likes to taunt adversaries in order to throw off their focus. Keep your mind sharp!

This is a unique battle, and if you feel up to the challenge. Then by all means go for it!

# Introduction
This was completed around December 16th so it's rough around the edges since I just started to go around the Challenges in THM. The goal is to get 3 flags. Quite challenging for a beginner but fun, regardless.
</br>If you wanted to try on your own, this room will utilize your skills in basic Linux commands, gobuster, hashcat, hydra, privilege escalations, John the Ripper & Burp Suite. You might also need to learn a bit of File Inclusion vulnerability.

Info needed to pin.
**Attacker Machine IP Address:** 10.48.93.49
**Lab Machine IP Address:** 10.48.129.21

## Question 1
1.What is the first flag?

First, I have to check in browser for the target.
<img width="1867" height="916" alt="image" src="https://github.com/user-attachments/assets/618b631e-364a-4e26-9317-058c0191d801" />

I started to take note for its URL: `http://10.48.129.21/index.php?page=home.html` The `...?page=home.thml` changes for each pages I visit. I'll use this later.
</p>
For now, I'll use nmap to scan all of its ports.
<img width="818" height="272" alt="image" src="https://github.com/user-attachments/assets/262458fa-3e0d-463e-8cb0-a0a67f429318" />

And I see 2 ports: SSH & HTTP. I'll note this one.

Then, let me check with Burp Suite to get the request.

<img width="1870" height="889" alt="image" src="https://github.com/user-attachments/assets/61913afb-99c8-4653-b080-d53810b2a10a" />

I sent it to Repeater to initiate the File Inclusion and it says 302 FOUND but something is blocking it. 
<img width="1874" height="914" alt="image" src="https://github.com/user-attachments/assets/8feaa7cf-f006-437c-87fc-95dc076b16e1" />

Let's check the view-source of the web page `index.php` to check for the potential blockers.
<img width="901" height="410" alt="image" src="https://github.com/user-attachments/assets/7fa0348e-ca86-4a91-a142-126633628a72" />

The particular code is blocking it. So I used a different approach. I used the payload `about/.....///.....///.....///.....///etc/passwd`
<img width="1876" height="920" alt="image" src="https://github.com/user-attachments/assets/759596ee-19bd-4b7a-8a44-3daa9c61a6e4" />

A lot of users, yes, but we just have to look into 2 things here, located at the bottom of the response.
`blue:x:1000:1000:blue:/home/blue:/bin/bash`
`red:x:1001:1001::/home/red:/bin/bash`

Let's check the bash history. Unfortunately, I didn't find anything on red, but blue has their history of the bash commands.
<img width="1870" height="919" alt="image" src="https://github.com/user-attachments/assets/a4ce5dfc-d397-4c5e-a53d-046bfb8302c2" />

We can use this `hashcat` command but let's see the `.reminder` file first.
<img width="1869" height="918" alt="image" src="https://github.com/user-attachments/assets/0eeb0fb4-167a-42de-9ad4-73107ec06a68" />

Let's take note of this. Now, I go to the terminal to create my own `.reminder` file with the same content and do hashcat.
<img width="448" height="145" alt="image" src="https://github.com/user-attachments/assets/581fa545-696b-40c3-8284-3f6240ce0bd6" />

And well, THM doesn't seem to recognize the path. 
<img width="1059" height="98" alt="image" src="https://github.com/user-attachments/assets/3e36af40-19f3-4b57-b00a-224098be5c36" />

But that's no problem. Let's locate the `hashcat` first with the command `locate hashcat | grep rules`
<img width="527" height="45" alt="image" src="https://github.com/user-attachments/assets/800633d6-dcd9-4ac4-8de1-0d58651c0205" />

Now, I try the hashcat command I found at blue's bash history.
<img width="1864" height="920" alt="image" src="https://github.com/user-attachments/assets/c3ba8365-9650-4062-b09e-54ae2054023e" />

I can check what password blue has with hydra so I used this command `hydra -l blue -P passlist.txt 10.49.145.129 ssh -t 16`. 
- This command is expected to be used all throughout the room as red will actively try to kick you out of the session.
- I initially used `-t 4` but it didn't print out as expected so I bumped up the `-t` level.
<img width="1871" height="582" alt="image" src="https://github.com/user-attachments/assets/c5170e9d-30f6-4764-986e-ec5187aeb610" />

Now, we can use ssh command to connect to blue.
<img width="1223" height="759" alt="image" src="https://github.com/user-attachments/assets/395ab97b-8364-45e8-8fb8-112b80b3550f" />

Quickly `ls -l` to see the flag1 and use `cat`
<img width="655" height="114" alt="image" src="https://github.com/user-attachments/assets/70fa9bed-a018-405c-8e2c-48a1fd31de73" />

!dr0w$s@p_r3pus
What is the second flag?

I need to know where is red, I know that red is actively mocking me so it must be watching from somewhere. I used `ps aux` to see all of the running services.
<img width="1868" height="923" alt="image" src="https://github.com/user-attachments/assets/c3d163a8-6516-4719-83ef-1dacc641b20d" />

I need to see another thing too. Let's look at /etc/hosts
<img width="689" height="250" alt="image" src="https://github.com/user-attachments/assets/6d03a31c-fd4b-4a7e-b849-d717f3fb43a0" />

I know 2 things:
1. red is watching at redrules.thm/9001
2. redrules thm is at 192.168.0.1

Let's run an `echo` command for this but before I could finish, red kicked me out.
<img width="748" height="105" alt="image" src="https://github.com/user-attachments/assets/9a19bdba-5d82-468a-91b9-d5a02bb7f260" />

As mentioned, I'll just run another hydra to know the new password and use ssh once again to establish the connection.
Now, I'll escalate my privileges.
<img width="777" height="315" alt="image" src="https://github.com/user-attachments/assets/80cd4f25-c401-4f9c-bd5d-6620ca4cf50e" />

Let's now use netcat with the port I found to set the bait. It might take a while.
<img width="523" height="149" alt="image" src="https://github.com/user-attachments/assets/08007bfd-22fe-470e-b4e0-23048db6f0a8" />
<img width="845" height="185" alt="image" src="https://github.com/user-attachments/assets/bb9719e5-72ac-4860-b81a-503a4cbcd330" />

Now, let's read the flag2
<img width="449" height="98" alt="image" src="https://github.com/user-attachments/assets/c3748139-610c-450f-bd3d-68f5cf63f25b" />

What is the third flag?

I used `/home/red/.git/pkexec --version` to know the pkexec version.
<img width="424" height="82" alt="image" src="https://github.com/user-attachments/assets/22d6a92a-9df7-45fa-adc7-6bbe592da8f0" />

I used this [CVE payload](https://github.com/joeammond/CVE-2021-4034/blob/main/CVE-2021-4034.py) to create an exploit.py python script. I'll need to create the script first in my another tab.
</br> I'm gonna need to change the path at the bottommost to `/home/red/.git/pkexec`
<img width="1863" height="913" alt="image" src="https://github.com/user-attachments/assets/b031af32-2b74-457c-a4d1-cb158b35e2e5" />

Once that's done, I'll use `python3 -m http.server` to use `wget` in my red terminal
<img width="629" height="92" alt="image" src="https://github.com/user-attachments/assets/9aedb4ae-bd27-49eb-a5b2-ae9791aa46f2" />



I added a permission execute to the file.
<img width="1232" height="446" alt="image" src="https://github.com/user-attachments/assets/71678deb-7e15-4b56-9f22-150b6cd69909" />

I executed the file, and redirect the exploit.py to ./git
<img width="548" height="350" alt="image" src="https://github.com/user-attachments/assets/1822e203-95a4-466a-a091-e6024f907997" />

With the screenshot above, I used whoami to confirm if I'm a root then proceed to `cd/root` to execute `ls` for the flag3

---
That concludes the room.
<img width="1137" height="277" alt="image" src="https://github.com/user-attachments/assets/2c8cc996-e324-4c24-96f1-5f548db9a111" />



