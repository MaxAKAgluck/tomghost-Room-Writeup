# tomghost-Room-Writeup


I was just scrolling through the blue team challenge rooms but couldn’t find something new there, so I figured that an easy room is still possible for me to do, even considering I forgot a lot of pentesting stuff 😐.

After a usual `nmap` scan I saw an open port `8009` and searched Google for it to find that an AJP service is running there, which looked promising as it’s linked to a 9.8 CVE:

<img width="940" height="221" alt="image" src="https://github.com/user-attachments/assets/6ce22680-6fb1-428b-8931-960e50835386" />


Then I started `msfconsole` and used the exploit.

<img width="940" height="286" alt="image" src="https://github.com/user-attachments/assets/a5aa16d3-18e7-43d9-86a9-fffe19d5b681" />


It worked like a charm and we have credentials for SSH.

<img width="940" height="369" alt="image" src="https://github.com/user-attachments/assets/23380930-25d2-46b7-a6f3-7ef6d939b3be" />


After logging in I saw a private key and a PGP-encrypted file.

<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/71091c3a-a124-4fdb-a8a3-0b2b551767d9" />


Unfortunately, we need a passphrase:

<img width="940" height="571" alt="image" src="https://github.com/user-attachments/assets/7b4a4980-c223-4b4f-aeb1-3e51c56a3a31" />


I decided to check other users first, just in case (maybe we would find something):

<img width="940" height="392" alt="image" src="https://github.com/user-attachments/assets/e7468a35-cb8d-4b8d-b84d-e01ac2f9bcca" />


But there’s only `merlin`, and although I grabbed the first flag this doesn’t get us further.

<img width="940" height="409" alt="image" src="https://github.com/user-attachments/assets/cd558a47-d9c0-4388-aa14-75f7bd32d5fb" />


I downloaded the files to my home VM and, since there are no other options, bruteforced for a passphrase:

<img width="940" height="409" alt="image" src="https://github.com/user-attachments/assets/146dd43e-7dbc-456b-95ef-d14e67df1d96" />


After a couple of seconds we hit the right one and now we can decrypt the PGP file:

<img width="940" height="563" alt="image" src="https://github.com/user-attachments/assets/87e4f4b0-7d9a-46dd-a996-d0a1ec4c42af" />


Great, this is really straightforward: we have the `merlin` creds, and after switching to this user I decided to just run `sudo -l`, because if we find something with that we hit the jackpot – this is probably the quickest and easiest way to escalate privs.

In this case we actually found `/usr/bin/zip`, so I immediately visited GTFOBins:

<img width="940" height="183" alt="image" src="https://github.com/user-attachments/assets/40bd0ff9-7910-4abe-a267-113c8ec0524c" />

<img width="940" height="249" alt="image" src="https://github.com/user-attachments/assets/cee62b9d-5fb2-4137-a6eb-9e76587fbc69" />

After executing the commands mentioned there, we are `root` and can read the root flag, which unfortunately won’t show here as I forgot to make a screenshot of it on my Kali VM :)

<img width="940" height="184" alt="image" src="https://github.com/user-attachments/assets/498a9f31-93e5-42e1-8517-908b53314ce1" />


All in all, this is a perfect room to showcase a single CVE and how easy it is to exploit it and gain full access to the system (of course, in this case the privesc process was oversimplified, but it’s fair because the focus of the room was on the Tomcat CVE).
