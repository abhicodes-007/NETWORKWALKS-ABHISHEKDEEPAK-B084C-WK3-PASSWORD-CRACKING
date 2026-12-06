# 🔐 Password Security Assessment — Week 03

![Internship](https://img.shields.io/badge/NetworkWalks-Internship-blue?style=for-the-badge)
![Week](https://img.shields.io/badge/Week-03-purple?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Password%20Cracking-0A8F8F?style=for-the-badge)
![JTR](https://img.shields.io/badge/Tool-John%20the%20Ripper-red?style=for-the-badge)
![Lab](https://img.shields.io/badge/Environment-Authorized%20Lab-success?style=for-the-badge)

**Password Hash Extraction · Dictionary-Based Recovery · Password Strength Awareness**

A practical documentation of Week 03 activities completed as part of my NetworkWalks Cybersecurity Internship, exploring password recovery techniques using John the Ripper, Johnny GUI and NetworkWalks security tools.

---

## 👨‍💻 Internship Details

| Field | Details |
|---|---|
| **Intern** | ABHISHEK DEEPAK |
| **Organization** | NetworkWalks |
| **Program** | Cybersecurity Internship |
| **Week** | 03 |
| **Project Focus** | Password Security & Password Recovery |
| **Environment** | Windows / Kali Linux / Web Browser |
| **Scope** | Authorized educational lab files |

## 🎯 Project Overview

This project explores how password-protected PDF files can be assessed using password hash extraction and dictionary-based recovery techniques.

The practical work covers two approaches:

1. Desktop-based password recovery using John the Ripper and Johnny GUI.
2. Browser-based password recovery using NetworkWalks Hash Calculator and Password Cracker.

**Three authorized training PDF samples were successfully recovered using both approaches.**

The repository contains the practical documentation, screenshots and supporting evidence for the exercises.

## 🧪 Completed Practical Modules

### 01 — W3-PM1: Password Cracking with John the Ripper

**Objective:** Understand password recovery using John the Ripper and its graphical interface, Johnny.

**Tools used:**
- John the Ripper (JTR)
- Johnny GUI

**Practical activities:**
- Configured the John the Ripper environment.
- Used Johnny to work with password-protected PDF files.
- Extracted and prepared PDF password hash information.
- Performed password recovery attempts.
- Verified successful recovery by opening the protected PDF files.

**Evidence:**  
[📁 View W3-PM1 — JTR Evidence](W3-PM1-JTR/Evidence/)

### 02 — W3-PM2: Password Cracking with NetworkWalks Tools

**Objective:** Explore browser-based password hash extraction and recovery using NetworkWalks tools.

**Tools used:**
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker

**Practical activities:**
- Used the Hash Calculator to extract PDF password hashes.
- Examined the extracted PDF hash format.
- Submitted the hashes to the Password Cracker.
- Performed dictionary-based password recovery.
- Verified the recovered passwords by opening the protected PDF files.

**Evidence:**  
[📁 View W3-PM2 — NetworkWalks Tools Evidence](W3-PM2-NetworkWalks-Tools/Evidence/)

## 📊 Practical Results

The following table summarizes the three training samples tested through both approaches.

| Lab Sample | JTR / Johnny | NetworkWalks Tools |
|---|---|---|
| Sample PDF 01 | ✅ Recovered | ✅ Recovered |
| Sample PDF 02 | ✅ Recovered | ✅ Recovered |
| Sample PDF 03 | ✅ Recovered | ✅ Recovered |

*The sample labels are used for documentation. Refer to the evidence folders for supporting screenshots.*

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| Password Recovery | John the Ripper |
| Graphical Interface | Johnny |
| Hash Extraction | NetworkWalks Hash Calculator |
| Password Recovery | NetworkWalks Password Cracker |
| Operating Environment | Windows / Kali Linux |
| Documentation | Markdown, Git and GitHub |

## 📂 Repository Structure

```text
NETWORKWALKS-WEEK3/
│
├── README.md
│
├── W3-PM1-JTR/
│   ├── README.md
│   └── Evidence/
│       ├── Sample-01/
│       ├── Sample-02/
│       └── Sample-03/
│
└── W3-PM2-NetworkWalks-Tools/
    ├── README.md
    └── Evidence/
        ├── Sample-01/
        ├── Sample-02/
        └── Sample-03/
```

Each sample folder should contain its relevant screenshots and supporting documentation, clearly named according to the activity.

## 📚 Key Learning Outcomes

Through these exercises, I gained practical exposure to:

- Understanding password hashes and password-protected files.
- Learning how password hash extraction works.
- Working with John the Ripper and Johnny GUI.
- Exploring browser-based password recovery tools.
- Understanding dictionary-based password recovery.
- Comparing desktop and web-based password recovery workflows.
- Understanding why weak and commonly used passwords are vulnerable.
- Documenting practical security assessments with supporting evidence.

## 🔒 Authorization & Responsible Use

All activities documented in this repository were performed as part of authorized educational cybersecurity lab exercises using the supplied training files.

The tools and techniques are documented for password security awareness, learning and authorized security assessments.

No unauthorized accounts, systems or files were intentionally targeted.

Sensitive information, including plaintext passwords and reusable password hashes, is intentionally excluded from the public documentation.

---

**NETWORKWALKS · CYBERSECURITY INTERNSHIP · WEEK 03**

Prepared by **ABHISHEK DEEPAK**

*Learn · Test · Analyze · Secure*
