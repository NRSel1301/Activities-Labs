# [The Case: Seven Minutes on the Seine](https://tryhackme.com/room/thecasesevenminutesontheseine)
You are the analyst on call after a hi-vis crew struck the Galerie d'Apollon and fled toward the river. Investigate using only open sources.

# Introduction
Short room but kind of cool. As per the description, investigate using only open sources (but I may or may not have cheated a bit in the 1st question that I'm not sure if it's intended). I used THM's lab machine.

## Question 1
Something audacious unfolded beneath the glass pyramid.
<br>In the early hours, a crew in hi-vis vests breached the Galerie d'Apollon inside the Louvre. Security feeds went dark, and seven minutes later, the team disappeared toward the river.
<br>You are the first analyst on call. Your mission is to reconstruct the details of the heist using open-source intelligence and online reports. The museum is under pressure, international alerts are spreading, and the press is already digging for answers.
<p>Gather and verify information from public sources: museum pages, heritage archives, news coverage, social media, and open databases.

1. What is the value of the flag?
Upon opening, I'm greeted with 5 questions:
- The Way In
- The Queen’s Reliquary Brooch
- International Alert
- Ceiling Clue
- Bridge to Nowhere
<img width="1869" height="908" alt="image" src="https://github.com/user-attachments/assets/5dd4bea1-df2c-49c6-a559-cf81c17133f7" />

To be honest, I can just search the answers since it says in the description that we are to investigate using only open sources but I didn't read it at first and decided to do some digging in the view-source for a bit.

</p>I found several `/api/...` in the code, so I figured to try and access it. The only one that worked though is: `/api/sucess-message`

<img width="1868" height="1021" alt="image" src="https://github.com/user-attachments/assets/6a1adaa2-2f36-4188-b448-f3ad0056e4ef" />

And, it really displays the message AND the flag we need.
<img width="1301" height="163" alt="image" src="https://github.com/user-attachments/assets/233fe54c-a9b4-4e54-82e2-f8d00f2a257e" />

...

Well, let's do it in legal way.
- The Way In: `PORTE_DES_LIONS-22_OCT_2024`
- The Queen’s Reliquary Brooch: `MV1024-BAPST-AFFECTE-1887-NON_EXPOSE`
- International Alert: `2025/359.1,2025/359.5`
- Ceiling Clue: `APOLLON_VAINQUEUR-INV_3818-8mx7.5m`
- Bridge to Nowhere: `PONT_ROYAL`

<img width="1856" height="956" alt="image" src="https://github.com/user-attachments/assets/926e6846-7d7c-49ba-b2cd-14f10700669a" />

```
Answer: THM{n1c3_h31st_r3s34rch}
```

## Question 2
A recent news report referencing an earlier audit of the museum’s surveillance network revealed serious weaknesses: outdated servers, inconsistent camera coverage, and a weak password policy. As the on-call CCTV analyst, your job is to verify whether the credential clues in those reports are valid against the system and then use them to review the footage from the day of the incident, documenting every step and source.

You may refer to online sources to identify the correct credential pair for this lab environment and review the footage from the day of the incident.

Clicking the link will lead us to the log in page of the Security Monitoring Page.
<img width="1862" height="952" alt="image" src="https://github.com/user-attachments/assets/b74d40fa-0b72-492e-b18d-8e5e39d56941" />

Well, since the room encourages us to do some research. I searched "Louvre Museum Security Monitoring System credentials" and found some interesting results.
<img width="791" height="501" alt="image" src="https://github.com/user-attachments/assets/9ec13252-23f6-4a79-948b-2e536a285e68" />

I tried all capital at first just like in Reddit, but let's try it again but in lowercase letters this time. It might be case-sensitive after all.

</p> Username: louvre
</br> Password: louvre

And I'm in. But there's no flag as I thought it would.
<img width="1869" height="948" alt="image" src="https://github.com/user-attachments/assets/7701f5e0-f188-4a9a-8f9d-b3214dbe9554" />

Looking closely, there's a date that I can load. Let's try the date "October 19, 2025"; the start of the heist.
<img width="1846" height="937" alt="image" src="https://github.com/user-attachments/assets/841a2436-2a0b-49fb-90a3-917d74a95874" />

And there's our flag.

```
Answer: THM{cctv_4ud1ts_4r3_fun}
```
---
This concludes the room.
<img width="1127" height="279" alt="image" src="https://github.com/user-attachments/assets/67b1ad46-b38c-4d6b-a359-328bd8f8d6c8" />

