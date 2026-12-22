# <div align="center">[Ninja Skills](https://tryhackme.com/room/ninjaskills?ref=anti-bounce) </div>
<div align="center">Practise your Linux skills and complete the challenges.</div>

# Introduction
This room has provided me different files:
```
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
```
The aim is to answer the questions as efficiently as possible, but as a beginner, this room is mostly to know what commands to use in Linux. I'll be noting each part of the functions I've used in each questions.</p>**Ninja Skills** is a Linux-based room that helps me utilize Linux-commands. I used THM's Lab Machine.

## Question 1
1. Which of the above files are owned by the best-group group(enter the answer separated by spaces in alphabetical order)

`find / -group best-group 2>/dev/null` is the command I used to search for the file owned by **best-group**

| Parts of the Function | Description |
| :---: | :--- |
| `find` | It is a command for Linux to find files. |
| `/` | It is a starting location. The root directory. |
| `-group` | It is a search criterion that filters results based on group ownership. |
| `best-group` | It is a specific group I'm looking for. |
| `2>` | It redirects standard error (stderr) |
| `/dev/null` | It hide error messages. |

Noting here that `2>` refers to stderr.
- `0` refers to standard input (stdin)
- `1` refers to standard output (stdout)
- `2` refers to standard error (stderr)

By using the command `2>/dev/null`, means the command redirects stderr to `/dev/null`, effectively throwing them away.

<div align ='center'>
	<img width="687" height="58" src="https://github.com/user-attachments/assets/5793348d-6b18-4f78-8b43-224a9cdc4102" />
</div>

```
Answer: D8B3 v2Vb
```

## Question 2
2. Which of these files contain an IP address?

`find / -type f \( -name "8V2L" -o -name "bny0" -o -name "c4ZX" -o -name "D8B3" -o -name "FHl1" -o -name "oiMO" -o -name "PFbD" -o -name "rmfX" -o -name "SRSq" -o -name "uqyw" -o -name "v2Vb" -o -name "X1Uy" \) -exec grep -lE '([0-9]{1,3}\.){3}[0-9]{1,3}' {} \; 2>/dev/null` is the command I used to find the file that contains IP address.

| Parts of the Function | Description |
| :---: | :--- |
| `find` | It is a command for Linux to find files. |
| `/` | It is a starting location. The root directory. |
| `\(... \)` | It groups multiple conditions in the command |
| `-name <file_name>` | It searches for files based on the `<file_name>` |
| `-o` | It is an OR operation. |
| `-exec` | It executes `-grep` on each file. |
| `grep` | It searches for patterns inside files. |
| `-l` | It displays the filenames |
| `-E` | It enables the extended regular expression (regex) |
| `([0-9]{1,3}\.){3}[0-9]{1,3}` | It is the regex pattern used for the IP address |
| `2>/dev/null` | It hide error messages. |

<div align ='center'>
	<img width="790" height="92" src="https://github.com/user-attachments/assets/48a39179-6829-4047-a758-f88dad1144f1" />
</div>

```
Answer: oiMO
```

## Question 3
3. Which file has the SHA1 hash of 9d54da7584015647ba052173b84d45e8007eba94?

`find / \( -name 8V2L -o -name bny0 -o -name c4ZX -o -name D8B3 -o -name FHl1 -o -name oiM0 -o -name PFbD -o -name rmfX -o -name SRSq -o -name uqyw -o -name v2Vb -o -name X1Uy \)_ -exec sha1sum {} \; 2>/dev/null` is the command I used to list down the files with their SHA1 hash.

| Parts of the Function | Description |
| :---: | :--- |
| `find` | It is a command for Linux to find files. |
| `/` | It is a starting location. The root directory. |
| `\(... \)` | It groups multiple conditions in the command |
| `-name <file_name>` | It searches for files based on the `<file_name>` |
| `-o` | It is an OR operation. |
| `-exec` | It executes `sha1sum` on each file. |
| `sha1sum` | It calculates its SHA1 hash of each files. |
| `{}` | It substitutes for the output of `sha1sum` |
| `\;` | It signifies the end of the `-exec` command |
| `2>/dev/null` | It hide error messages. |

The output will list down each files with their SHA1 hash, I just need to find the file that matches the `9d54da7584015647ba052173b84d45e8007eba94` as per the question.

<div align='center'>
	<img width="783" height="284" src="https://github.com/user-attachments/assets/53f7d7a4-0b04-4838-abf3-803ac350b87d" />
</div>

```
Answer:c4ZX
```

## Question 4
4. Which file contains 230 lines?

`find / \( -name 8V2L -o -name bny0 -o -name c4ZX -o -name D8B3 -o -name FHl1 -o -name oiM0 -o -name PFbD -o -name rmfX -o -name SRSq -o -name uqyw -o -name v2Vb -o -name X1Uy \) -type f -exec wc -l {} 2>/dev/null` is the command I used to answer this question. It's almost similar to the command in the last question, so I just used that command with some alterations.

| Parts of the Function | Description |
| :---: | :--- |
| `find` | It is a command for Linux to find files. |
| `/` | It is a starting location. The root directory. |
| `\(... \)` | It groups multiple conditions in the command |
| `-name <file_name>` | It searches for files based on the `<file_name>` |
| `-o` | It is an OR operation. |
| `-exec` | It executes `wc` on each file. |
| `wc -l` | counts line on each file. |
| `{}` | It substitutes for the output of `wc -l` |
| `\;` | It signifies the end of the `-exec` command |
| `2>/dev/null` | It hide error messages. |

With the command `wc`, Linux can count the words, lines & bytes. But we just need the lines for this question, therefore we used the `-l` as a parameter of the command.</p>The output will print out the files with 209, I just need to identify the one that **isn't listed.**
<div align='center'>
	<img width="791" height="283" src="https://github.com/user-attachments/assets/4323db4b-a4c2-457b-bb7e-efc8c6938177" />
</div>

```
Answer: bny0
```

## Question 5
5. Which file's owner has an ID of 502?

`find / \( -name 8V2L -o -name bny0 -o -name c4ZX -o -name D8B3 -o -name FHl1 -o -name oiM0 -o -name PFbD -o -name rmfX -o -name SRSq -o -name uqyw -o -name v2Vb -o -name X1Uy \) -exec ls -ln {} \; 2>/dev/null` is the command I used for Question 5 & 6. It is used to list down the files with their user & group IDs, with each of the files' permissions.

| Parts of the Function | Description |
| :---: | :--- |
| `find` | It is a command for Linux to find files. |
| `/` | It is a starting location. The root directory. |
| `\(... \)` | It groups multiple conditions in the command |
| `-name <file_name>` | It searches for files based on the `<file_name>` |
| `-o` | It is an OR operation. |
| `-exec` | It executes `ls` on each file. |
| `ls` | It lists information about files & directories |
| `-ln` | It displays numeric user ID & group ID instead of names in a long listing format. |
| `{}` | It substitutes for the output of `ls -ln` |
| `\;` | It signifies the end of the `-exec` command |
| `2>/dev/null` | It hide error messages. |

<div align='center'>
	<img width="788" height="290" alt="image" src="https://github.com/user-attachments/assets/ee8e333b-6a63-4e43-a0d8-e8e9b54d574a" />
</div>

```
Answer: X1Uy
```

## Question 6
6. Which file is executable by everyone?

I don't need to use a command as the output in the Question 5 suffices to answer the question. As a reminder, the answer lies in the 1st row.

</br> In this column, we will use `-rwxrwxr-x` as an example. 
- `-` as a 1st character means that the file is a _regular file_. Otherwise, it will be `d` to signify that this file is a _directory_.
- `rwx` as the 1st 3 characters that refers that the _**"User"**_ group has `read` (r), `write` (w) & `execute` (x) permissions to the file.
- `rwx` as the 2nd 3 characters that refers that the _**"Group"**_ group has `read` (r), `write` (w) & `execute` (x) permissions to the file.
- `r-x` as the 3rd 3 characters that that the _**Others**_ group has `read` (r) & `execute` (x) permissions to the file. Notice how it doesn't have `write` permission, thus it is replaced by a hypen `-`.
```
Answer: 8V2L
```
---

This concludes the Ninja Skills room.

<img width="1188" height="273" src="https://github.com/user-attachments/assets/a0fb55c1-706d-47cf-a121-ca8bc1d6ac23" />




			
