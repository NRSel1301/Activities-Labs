# <div align='center'> [Confidential](https://tryhackme.com/room/confidential)</div>
<div align='center'>
We got our hands on a confidential case file from some self-declared "black hat hackers"... it looks like they have a secret invite code available within a QR code, but it's covered by some image in this PDF! If we want to thwart whatever it is they are planning, we need your help to uncover what that QR code says!
</br>Access this challenge by deploying the machine attached to this task by pressing the green "Start Lab Machine" button. This machine shows in Split View in your browser, if it doesn't automatically display you may need to click "Show Split View" in the top right.
</p>The file you need is located in _/home/ubuntu/confidential_ on the VM.
</div>

# Introduction

Short but simple room, although as a beginner, it took me some time to know what to use. I used the Lab Machine provided in THM.


## Question 1
1. Uncover and scan the QR code to retrieve the flag!

Upon start up, we are greeted by the _/home/ubuntu/confidential_ immediately. 

<div align='center'>
  <img width="1870" height="885" alt="image" src="https://github.com/user-attachments/assets/a5005c28-36fb-4d2f-bc45-f68bb3a4aef3" />
</div>

Repdf.pdf is the confidential file, but there's another image blocking the QR code and this QR code is the main objective.
<img width="882" height="682" alt="image" src="https://github.com/user-attachments/assets/c82451f7-129a-42d1-b406-efebdd942160" />

Upon researching, I found out there's exact tool I can use to possibly separate the image from the qr code: the `pdfimages` tool. (Which, unfortunately, isn't part of the tasks in the Intro of Digital Forensics room)
- The tool has already been installed in the Lab Machine.

<div align='center'>
  <img width="957" height="605" alt="image" src="https://github.com/user-attachments/assets/ef5caf71-bb23-4868-ab6d-30c2ace6d8cf" />
</div>

`pdfimages -j` is the command I can use to extract images and outputs them as files.</br>The command usage is simple: `pdfimages [options] <PDF-file> <image-root>`

<div align='center'>
  <img width="654" height="122" alt="image" src="https://github.com/user-attachments/assets/c0db562e-91a6-4892-9699-e78ac4d77f50" />
  <img width="644" height="167" alt="image" src="https://github.com/user-attachments/assets/9ceaad98-b32b-47c9-bc7e-198fdbc0e7b2" />
</div>

Now, it's separated. I can now see the QR code in `images-000.ppm`

<div align='center'>
  <img width="649" height="693" alt="image" src="https://github.com/user-attachments/assets/376f674d-02de-4f20-8b67-c5574cb530d6" />
</div>

Scanning the QR code will give us the answer. I used my phone in this case. (It's safe, don't worry)

```
Answer: flag{e08e6ce2f077a1b420cfd4a5d1a57a8d}
```
---
This concludes the Confidential room.
<div align='center'>
  <img width="1124" height="278" alt="image" src="https://github.com/user-attachments/assets/e4f42b44-3cc1-45bc-b7f1-95bbd77f8e75" />
</div>
