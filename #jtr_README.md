# Password Cracking with Networkwalks Tools

This repo documents Week 3 – Project Module 2 of my Networkwalks Cybersecurity Internship: cracking the passwords on a set of locked PDF files using Networkwalks' own browser-based **Hash Calculator** and **Password Cracker** tools, instead of installing John the Ripper locally.

| | |
|---|---|
| **Intern** | Ozaraebuka Ifechukwu (Buka) |
| **Program / Batch** | Networkwalks Cybersecurity Internship, Batch B084 |
| **Instructor** | Waqas Karim (CCIE) |
| **Module** | Week 3, Project Module 2 – Password Cracking with NW Tools |
| **Tools used** | Networkwalks Hash Calculator, Networkwalks Password Cracker (browser-based) |
| **Machine** | Windows 11 PC, Google Chrome |

## A note on tool substitution

The lab's official instructions describe two ways to do this module: Project Module 1 uses John the Ripper on Kali Linux, and Project Module 2 (this one) uses Networkwalks' own web-based Hash Calculator and Password Cracker, which the lab sheet itself says "run in any web browser." I used the NW Tools route for all of the password cracking below, because installing and running John the Ripper locally would have taken up storage I don't have much of on my PC right now. I told my supervisor about this ahead of time and it was fine with him — this isn't something I decided quietly, it's the intended alternative path the lab itself offers.

## Background

A password-protected PDF doesn't store your password directly — it stores a hash of it. Cracking it means generating the hash of every word in a wordlist and checking it against the PDF's stored hash until one matches. That's a dictionary attack, and it's the same basic idea John the Ripper uses — the Networkwalks tool just does it in the browser instead of the terminal.

The two tools work together:

1. **Hash Calculator** — upload the locked PDF, it extracts the PDF's password hash in the `$pdf$...` format (the same format tools like pdf2john/hashcat use).
2. **Password Cracker** — paste that hash in, pick a wordlist, and it tries each word until it finds a match.

## Wordlists used

- **Built-in list** — a 100-password list bundled into the Password Cracker tool itself.
- **JTR_default_password.txt** — a 3,556-word list I downloaded from a shared Google Drive folder ("All Dictionaries (Wordlists / Password Lists) v1") that my instructor shared with the cohort, alongside other standard security wordlists like `rockyou.txt.gz`, `fasttrack.txt`, and `nmap.lst`.

## Walkthrough

### 1. Got the lab files

I downloaded the locked PDFs for this module from the shared "INT - All Files - WK3" Drive folder, along with the lab instruction PDFs for both Project Module 1 (JTR) and Project Module 2 (NW Tools).

![Week 3 course files in Google Drive](screenshots/01-wk3-course-files-drive.jpg)

I also pulled the custom wordlist (`JTR_default_password.txt`) from the shared wordlists folder, and can see both it and the locked PDFs in my Downloads.

![Locked PDFs and wordlist in Downloads](screenshots/02-locked-pdfs-and-wordlist-downloads.jpg)

### 2. Extracted the hash and ran the built-in list against My Locked PDF1

I opened the Hash Calculator, uploaded `My Locked PDF1.pdf`, and copied the `$pdf$...` hash it produced into the Password Cracker. Running it against the tool's built-in 100-password list found a match.

![Password Cracker running the built-in list against PDF1](screenshots/03-password-cracker-pdf1-builtin-list.jpg)

Opening the PDF with the cracked password confirmed it and gave me the first flag.

![PDF1 unlocked, flag captured](screenshots/04-pdf1-flag-captured.jpg)

### 3. Switched to the custom wordlist for the NW Tools Lab variant

For `My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf` — the file specific to this module — I uploaded the custom `JTR_default_password.txt` wordlist (3,556 words) to the Password Cracker instead of using the built-in list.

![Shared wordlist folder in Google Drive](screenshots/05-shared-wordlist-drive-folder.jpg)

![Password Cracker running JTR_default_password.txt against the NW Tools PDF](screenshots/06-password-cracker-pdf1-nwtools-jtr-wordlist.jpg)

That also cracked, and unlocking the PDF gave me the flag for this module.

![NW Tools PDF unlocked, flag captured](screenshots/07-pdf1-nwtools-flag-captured.jpg)

### 4. Went on to the two optional locked files

Out of curiosity, I ran the same process against `My Locked PDF2.pdf` and `My Locked PDF3.pdf` from the optional practice folder, using the custom wordlist and the built-in list respectively.

![Password Cracker against PDF2 with the custom wordlist](screenshots/08-password-cracker-pdf2-jtr-wordlist.jpg)

![PDF2 unlocked, flag captured](screenshots/09-pdf2-flag-captured.jpg)

![Password Cracker against PDF3 with the built-in list](screenshots/10-password-cracker-pdf3-builtin-list.jpg)

![PDF3 unlocked, flag captured](screenshots/11-pdf3-flag-captured.jpg)

## Results

| File | Wordlist used | Outcome |
|---|---|---|
| My Locked PDF1.pdf | Built-in list (100 passwords) | Cracked |
| My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf | JTR_default_password.txt (3,556 words) | Cracked |
| My Locked PDF2.pdf (optional) | JTR_default_password.txt (3,556 words) | Cracked |
| My Locked PDF3.pdf (optional) | Built-in list (100 passwords) | Cracked |

I'm not reproducing the actual cracked passwords here, even though these are course-internal lab files with no real-world value — same call I made in my Wireshark repo for lab-captured credentials. The screenshots above show the tool confirming each crack, which is what matters for proof of completion. The completion flags Networkwalks generates for each file (meant to be shared as proof you finished the task) are visible in the screenshots and I'm fine including those, since the tool itself prompts you to share them.

## What went wrong

Nothing broke in the tools themselves, but it's worth being honest about the limits of this approach: a dictionary attack only finds a password if it's actually in the wordlist you use. The built-in 100-password list is fine for very weak/common passwords, but it won't find anything outside that list — that's exactly why I switched to the larger `JTR_default_password.txt` wordlist partway through. In a real engagement you'd want a much larger list (or a proper tool like John the Ripper/Hashcat with rules and mangling) before concluding a password is strong just because a small wordlist didn't crack it.

## Security & Ethical Use

All PDFs cracked here were provided by Networkwalks specifically for this exercise — I did not crack any file I wasn't authorized or instructed to. The wordlists used (built-in list and `JTR_default_password.txt`) are standard, publicly known password-auditing lists, not anything scraped from a real breach by me. This technique should only ever be used against your own files or systems you have explicit written permission to test.

## Repo contents

- `README.md` — this file
- `screenshots/` — the 11 screenshots referenced above, in the order used

## Tools & Resources

- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)
- [Networkwalks Academy](https://networkwalks.com/)

## About me

I'm Buka, a Computer Science student at the Federal University of Technology Owerri (FUTO), Nigeria, working toward a SOC Analyst career path. This repo is part of a series documenting labs from my Networkwalks Cybersecurity Internship.
