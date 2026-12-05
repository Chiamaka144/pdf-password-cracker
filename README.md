# PDF Password Recovery Lab 🔐

## 📌 Project Overview
This project demonstrates an authorized PDF password recovery exercise using John the Ripper (JTR) on Kali Linux.

## 🎯 Objectives
- Understand PDF password protection.
- Extract password hashes from PDF files.
- Use John the Ripper for password auditing.
- Understand wordlist-based password testing.
- Develop practical Linux cybersecurity skills.

## 🛠️ Tools Used
- Kali Linux
- John the Ripper (JTR)
- pdf2john
- RockYou Wordlist
- Linux Terminal

## ⚙️ Project Methodology

1. Set up Kali Linux.
2. Locate the authorized PDF test file.
3. Locate the pdf2john extraction utility.
4. Extract the PDF password hash.
5. Save the hash in a text file.
6. Prepare the RockYou wordlist.
7. Test hash compatibility with John the Ripper.
8. Document the results.

## 📚 Commands Explored

```bash
john --version
```

```bash
find /usr -iname '*pdf2john*' 2>/dev/null
```

```bash
pdf2john patient_report_3.pdf > report3_hash.txt
```

```bash
cat report3_hash.txt
```

## 💡 Skills Gained
- Linux command-line navigation
- PDF hash extraction
- Password security auditing
- Wordlist management
- John the Ripper fundamentals
- Cybersecurity documentation

## ⚖️ Ethical Disclaimer
This project is strictly for authorized cybersecurity education and password security testing.

All testing must be performed only on files for which permission has been granted.

## 🏁 Project Status
Practical cybersecurity learning exercise.

**Category:** Cybersecurity | Ethical Hacking | Kali Linux


Author: Igboanugo Chiamaka 

https://lnkd.in/p/eYzwMnHG
