Here’s the machine our disgruntled IT user last worked on. Check if there’s anything our client needs to be worried about.

My advice: Look at the privileged commands that were run. That should get you started.

The user installed a package on the machine using elevated privileges. According to the logs, what is the full COMMAND?
![[Pasted image 20261223093153.png]]

What was the present working directory (PWD) when the previous command was run?


Which user was created after the package from the previous task was installed?

Unfortunately, searching using grep adduser doesn't yield any results so I had to do a different thing.

![[Pasted image 20261223193835.png]]

![[Pasted image 20261223193901.png]]

Searching thru auth.log.1 does yield a result though. 

![[Pasted image 20261223194140.png]]

A user was then later given sudo priveleges. When was the sudoers file updated? (Format: Month Day HH:MM:SS)

![[Pasted image 20261223194355.png]]

A script file was opened using the "vi" text editor. What is the name of this file?
![[Pasted image 20261223194556.png]]

What is the command used that created the file bomb.sh?

![[Pasted image 20261223194802.png]]

The file was renamed and moved to a different directory. What is the full path of this file now?
![[Pasted image 20261223195141.png]]

When was the file from the previous question last modified? (Format: Month Day HH:MM)
![[Pasted image 20261223195324.png]]


What is the name of the file that will get created when the file from the first question executes?
![[Pasted image 20261223200148.png]]

At what time will the malicious file trigger? (Format: HH:MM AM/PM)
![[Pasted image 20261223200452.png]]

![[Pasted image 20261223200504.png]]