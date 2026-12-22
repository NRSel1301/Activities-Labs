**Attacker Machine:** 10.48.82.144
**VMachine:** --

Answer the questions about the following files:
- 8V2L
- bny0
- c4ZX
- D8B3
- FHl1
- oiMO
- PFbD
- rmfX
- SRSq
- uqyw
- v2Vb
- X1Uy
The aim is to answer the questions as efficiently as possible.

1. Which of the above files are owned by the best-group group(enter the answer separated by spaces in alphabetical order)
	- `find / -group best-group 2>/dev/null` to search for the file owned by **best-group**
		- `find` command for Linux to find files.
		- `/` starting location. The root directory.
		- `-group` search criterion that filters results based on group ownership.
		- `best-group` specific group you've looking for.
		- `2>` redirects standard error (stderr)
			- `0` - standard input (stdin)
			- `1` - standard output (stdout)
			- `2` - standard error (stderr)
		- `/dev/null` hide error messages.
			- `2>/dev/null` redirects stderr to `/dev/null`, effectively throwing them away.
![[Pasted image 20261221221058.png]]
2. Which of these files contain an IP address?
	- `find / -type f \( -name "8V2L" -o -name "bny0" -o -name "c4ZX" -o -name "D8B3" -o -name "FHl1" -o -name "oiMO" -o -name "PFbD" -o -name "rmfX" -o -name "SRSq" -o -name "uqyw" -o -name "v2Vb" -o -name "X1Uy" \) -exec grep -lE '([0-9]{1,3}\.){3}[0-9]{1,3}' {} \; 2>/dev/null`
		- `find` command for Linux to find files.
		- `/` starting location. The root directory.
		- `\(... \)` group multiple conditions
		- `-name <file_name>` searches for files based on the `<file_name>`
		- `-o` OR operation
		- `-exec` executes `-grep` on each file.
		- `-grep` searches for patterns inside files
			- `-l` displays the filenames
			- `-E` enables the extended regular expression
		- `([0-9]{1,3}\.){3}[0-9]{1,3}` Regex pattern used for the IP address
		- `/dev/null` hide error messages.
![[Pasted image 20261221221643.png]]
3. Which file has the SHA1 hash of 9d54da7584015647ba052173b84d45e8007eba94
	- `find / \( -name 8V2L -o -name bny0 -o -name c4ZX -o -name D8B3 -o -name FHl1 -o -name oiM0 -o -name PFbD -o -name rmfX -o -name SRSq -o -name uqyw -o -name v2Vb -o -name X1Uy \)_ -exec sha1sum {} \; 2>/dev/null`
		- `find` command for Linux to find files.
		- `/` starting location. The root directory.
		- `\(... \)` group multiple conditions
		- `-name <file_name>` searches for files based on the `<file_name>`
		- `-o` OR operation
		- `-exec` executes `sha1sum` on each file.
		- `sha1sum` calculates its SHA1 hash
		- `{}` Substitutes for the output of `sha1sum`
		- `\;` end the `-exec` command
		- `2>/dev/null` redirects stderr to `/dev/null`, effectively throwing them away.
![[Pasted image 20261221221717.png]]
4. Which file contains 230 lines?
	- `find / \( -name 8V2L -o -name bny0 -o -name c4ZX -o -name D8B3 -o -name FHl1 -o -name oiM0 -o -name PFbD -o -name rmfX -o -name SRSq -o -name uqyw -o -name v2Vb -o -name X1Uy \) -type f -exec wc -l {} 2>/dev/null`
		- `find` command for Linux to find files.
		- `/` starting location. The root directory.
		- `\(... \)` group multiple conditions
		- `-name <file_name>` searches for files based on the `<file_name>`
		- `-o` OR operation
		- `-exec` executes `wc` on each file.
		- `wc` count words, lines & bytes
		- `-l` specifically count lines
		- `wc -l` counts line on each file.
		- `{}` Substitutes for the output of `wc -l`
![[Pasted image 20261221221911.png]]
5. Which file's owner has an ID of 502?
	- `find / \( -name 8V2L -o -name bny0 -o -name c4ZX -o -name D8B3 -o -name FHl1 -o -name oiM0 -o -name PFbD -o -name rmfX -o -name SRSq -o -name uqyw -o -name v2Vb -o -name X1Uy \) -exec ls -ln {} \; 2>/dev/null`
		- `find` command for Linux to find files.
		- `/` starting location. The root directory.
		- `\(... \)` group multiple conditions
		- `-name <file_name>` searches for files based on the `<file_name>`
		- `-o` OR operation
		- `-exec` executes `-ls -ln` on each file.
		- `-ls` lists information about files & directories
		- `-l` long listing format
		- `-n` displays numeric user ID & group ID instead of names.
![[Pasted image 20261221221935.png]]
6. Which file is executable by everyone?
	- Same command as no.6 just look to the permissions. `-rw-rw-r-x` indicates that the file is a regular file, with user & group can `read & write & execute` and the other group can `read & execute` 
		- As a reminder:
			- `r` - read
			- `w` - write
			- `x` - execute