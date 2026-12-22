# 🛡️ Mini Project: Linux System & File Investigation (Day 01 – Day 06)

## 📌 Project Overview
Indha project-la neenga **Day 01-la irundhu Day 06** varaikum class-la kathukitta basic Linux commands, hardware check, magic bytes, simple XOR, and system calls ellathayum ore beginner practical lab-ah panni paaka poreenga.

### 🎯 Scenario
Unga Kali Linux system-la oru suspicious folder kidaichu iruku. Adhula oru fake file iruku, plus oru secret XOR message iruku. Neenga basic commands use panni system details-ah check panni, fake file-oda real format enna nu kandupudichu, secret message-ah decrypt panni report submit pananum.

---

## 📚 Syllabus Coverage (Day 01 – Day 06)

* **Day 01:** CIA Triad & Real-world Breach Analysis
* **Day 02:** System Hardware Check (`lscpu`, `free -h`, `df -h`)
* **Day 03:** BIOS/UEFI & GRUB Bootloader Check
* **Day 04:** Binary, Hex & File Magic Bytes (`xxd`)
* **Day 05:** Simple XOR Operation (`echo $(( ))` & basic `perl`)
* **Day 06:** Process Tree (`pstree`) & System Calls (`strace`)

---

## 🔍 Step-by-Step Practical Guide (Beginner Level)

### Step 1: CIA Triad & Hardware Check (Day 01 & Day 02)
1. Unga Kali terminal open panni indha 3 basic commands run panni screenshot eduthukonga:
```bash
lscpu
free -h
df -h
```
2. **CIA Triad Question:** Oru hacker unga system-la irukura file-ah delete pannita, adhu **Confidentiality, Integrity, Availability**-la edha affect pannum? (2 lines-la answer eludhunga).
3. Neenga Day 01-la patha **1 real-world breach** name eludhi, adhula enna nadandhuchu nu 3 lines-la eludhunga.

---

### Step 2: BIOS / UEFI & GRUB Check (Day 03)
1. Unga VM **UEFI**-ah illa **BIOS**-ah nu indha command pottu check pannunga:
```bash
ls /sys/firmware/efi
```
*(Folder irundha UEFI, illana Legacy BIOS)*.
2. GRUB boot file-ah check panni screenshot edunga:
```bash
cat /boot/grub/grub.cfg | head -n 25
```

---

### Step 3: Magic Bytes & Hex Check (Day 04)
1. Oru file-oda extension `.txt` nu irundhaalum adhu real-ah enna file nu kandupudika `xxd` use pannunga. Example-ku `/bin/ls` or neenga create panna file-ah check pannunga:
```bash
xxd /bin/ls | head -n 5
```
2. First line-la varra **Magic Bytes** (`7f45 4c46`) enna file type nu note pannunga (`ELF` = Linux Executable).
3. Oru normal text file create panni adhoda hex value paarunga:
```bash
echo "HELLO" > test.txt
xxd test.txt
```

---

### Step 4: Simple XOR Exercise (Day 05)
Class-la patha maari romba simple-ah **numbers** and **text** vechu XOR panni kaatunga:

1. **Using `echo $(( ))` (Number XOR):**
```bash
# Number 15 kooda Key 7-ah XOR panrom
echo $(( 15 ^ 7 ))

# Thirumba adhe key 7 potta original number 15 varum
echo $(( 8 ^ 7 ))
```

2. **Using basic `perl` (`"DATA" ^ "KEY"`):**
```bash
# Simple string XOR using Perl
perl -e 'print "HELLO" ^ "12345"; print "\n";'
```
*(Idhu renduthayum terminal-la run panni, XOR gate truth table-oda screenshot eduthukonga).*

---

### Step 5: Process Tree & System Calls (Day 06)
1. Unga Linux system-la run aagura process hierarchy-ah `pstree` pottu paarunga:
```bash
pstree
```
2. Oru simple `ls` command run aagumbodhu kernel kitta enna system calls kekudhu nu `strace` vechu trace pannunga:
```bash
strace ls
```
3. Output-la theriyura **edhavadhu 3 system calls** (`openat`, `read`, `write`, `close`) name-ah note panni, adhu enna pannudhu nu 1 line-la eludhunga.

---

## 📂 Google Drive & GitHub Submission Format

### 1. Google Drive Folder Structure
Google Drive-la **`BatchName_YourName_Project`** nu folder create panni indha files ellam upload pannunga:

```text
BatchName_YourName_Project/
├── 01_Hardware_Boot_Screenshots/
│   ├── hardware_check.png
│   └── bios_grub_check.png
├── 02_Hex_and_XOR_Screenshots/
│   ├── xxd_magic_bytes.png
│   └── xor_echo_perl.png
├── 03_Syscall_Screenshots/
│   ├── pstree.png
│   └── strace_ls.png
└── Project_Report.pdf
```

### 2. GitHub Upload Steps
1. GitHub-la `Linux-Security-Fundamentals-Lab` nu oru new repository create pannunga.
2. Indha `README.md` file, unga terminal screenshots, and `Project_Report.pdf`-ah upload pannunga.

---

## 📝 Final Report Format (`Project_Report.pdf`)
Unga PDF report-la indha 5 headings-ku keela simple-ah answers & screenshots irundha podhum:
1. **CIA Triad & Breach Summary** (Day 01)
2. **Hardware & Boot Audit** (Day 02 & 03)
3. **Hex & Magic Bytes Output** (Day 04)
4. **Simple XOR Output (`echo` & `perl`)** (Day 05)
5. **Process Tree & `strace` Output** (Day 06)