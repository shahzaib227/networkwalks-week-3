# NetworkWalks-Week-3
completed NetworkWalks Internship week 3 project work (password cracking with John the Ripper)

Week 2 repo (footprinting & scanning): [NetworkWalks-Week-2](https://github.com/shahzaib227/networkwalks-week2-)

# Background

The task this week was to crack the password of an encrypted PDF file using **John the Ripper (JTR)**, so I could understand how password cracking actually works and why a weak password is so easy to break.

I did it two ways: first with JTR and its GUI, **Johnny**, on my Kali Linux machine, and then again with a second locked PDF using the online tools on networkwalks.com. Both gave me a flag at the end as proof of completion.

# Task 1: Cracking "My Locked PDF1.pdf" with Johnny

Kali already has John the Ripper built in, so I only needed to install Johnny, the GUI for it.

Command: `sudo apt install johnny -y`

![Install Johnny](task1-johnny/screenshots/02-install-johnny.png)

I opened Johnny and set the path to John the Ripper's executable under Settings.

![Johnny settings](task1-johnny/screenshots/01-johnny-settings.png)

To get a crackable hash from the PDF, I uploaded it to the online PDF hash extractor:

https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php

![Extracting the hash from PDF1](task1-johnny/screenshots/03-extract-hash-pdf1.png)

I saved the hash into a text file and opened it in Johnny, then started the attack. It cracked the password in no time.

![Password cracked in Johnny](task1-johnny/screenshots/04-password-cracked.png)

The password was:

```
good-luck
```

I used it to unlock the PDF, and this is what was inside:

![Flag 1 captured](task1-johnny/screenshots/05-flag1-captured.png)

**Flag 1:** `nw{cybersecurity_flag_captured_2608}`

Full hash: [outputs/hashpdf1.txt](outputs/hashpdf1.txt)

# Task 2: Cracking "My Locked PDF2.pdf" with networkwalks.com's own tools

For the second file, I tried the hash calculator and password cracker tools on networkwalks.com instead of Johnny, just to see how they work.

I uploaded the PDF to the hash calculator, which confirmed it was encrypted and gave me the hash:

https://networkwalks.com/hash-calculator/

![Hash calculator for PDF2](task2-online-tools/screenshots/01-hash-calculator-pdf2.png)

I then ran that hash through the password cracker, which tried a dictionary of common passwords one by one until it found a match.

https://networkwalks.com/password-cracker/

![Password cracker running on PDF2](task2-online-tools/screenshots/02-password-cracker-pdf2.png)

The password was:

```
password1
```

Opening the PDF with it gave me the second flag:

![Flag 2 captured](task2-online-tools/screenshots/03-flag2-captured.png)

**Flag 2:** `nw{networkwalks_persistence_jtr_270521}`

Full hash: [outputs/hashpdf2.txt](outputs/hashpdf2.txt)

# What I learned

- A password hash is not the password itself, but a tool can recover the password by testing guesses against the hash until one matches.
- Weak, common passwords like `good-luck` and `password1` can be cracked in seconds. This is exactly why strong, random passwords matter.
- John the Ripper can be used through the command line, through a GUI like Johnny, or even through online tools that do the same job without installing anything. The idea behind all of them is the same.

# Disclaimer

I only tested files that were given to me for this lab. This is for learning purposes only, as part of my Cybersecurity & Ethical Hacking internship at Networkwalks.

End
