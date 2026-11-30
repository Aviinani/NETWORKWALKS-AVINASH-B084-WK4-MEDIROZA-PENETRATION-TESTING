# Network Walks – Week 4: Mediroza Penetration Testing Project

**Intern Name:** Avinash Chilamathuru  
**Internship:** Network Walks Cybersecurity Internship  
**Project:** Mediroza General Hospital – Penetration Testing  
**Batch ID:** B084  
**Date:** 30 November 2026  

**Tools Used:** Network Walks Hash Calculator, Network Walks Password Cracker, QPDF, ExifTool, Wget, Grep, Kali Linux

---

## 1. Project Overview

As part of Week 4 of the Network Walks Cybersecurity Internship, I continued the Mediroza General Hospital penetration testing project.

The work documented here focuses on two stages:

- **Milestone 2 – Crack the Encryption:** Extracting PDF password hashes and testing them with dictionary wordlists.
- **Milestone 3 – Deep Reconnaissance:** Examining PDF metadata, identifying a database backup reference, downloading the SQL backup file, and tracing the metadata clue to a staff record.

The practical exercises helped me understand how weak PDF passwords, exposed file metadata, and publicly accessible backup files can create security risks.
<img width="1917" height="972" alt="Screenshot 2026-11-30 151910" src="https://github.com/user-attachments/assets/9f9f4e96-a45d-4dee-818f-5bae63891be2" />

## 2. Milestone 2 – Crack the Encryption

### 2.1 Extracting PDF Hashes

I used the Network Walks Hash Calculator to process the three downloaded PDF files individually.

The tool identified the password protection and generated a crackable hash in a format compatible with PDF password-cracking tools.

The hashes were extracted for:

<img width="1917" height="973" alt="Screenshot 2026-11-30 154117" src="https://github.com/user-attachments/assets/21fe6705-df93-458f-a6bf-97a4c0acb507" />

<img width="1917" height="971" alt="Screenshot 2026-11-30 154138" src="https://github.com/user-attachments/assets/367b5789-9dd8-4f1a-828e-3fe61e3496aa" />

<img width="1917" height="972" alt="Screenshot 2026-11-30 154803" src="https://github.com/user-attachments/assets/e0ae4a4a-2af7-478e-bc6e-72228d32bf01" />


**Screenshot placement:**
<img width="1917" height="972" alt="Screenshot 2026-11-30 152057" src="https://github.com/user-attachments/assets/5318906a-81ba-48c0-a750-cabce53616b4" />

<img width="1917" height="971" alt="Screenshot 2026-11-30 153117" src="https://github.com/user-attachments/assets/77f5f8b7-40c8-4a7b-98ee-f9f5a590651d" />

<img width="1917" height="970" alt="Screenshot 2026-11-30 152552" src="https://github.com/user-attachments/assets/d02e7ff4-d12d-4fca-ae82-dcfb806a0ed2" />


### 2.2 Password Cracking

After extracting the hashes, I used the Network Walks Password Cracker to test the PDF passwords against wordlists.

The first two PDF files were successfully matched using the built-in password list.

For the third PDF, the initial built-in list did not find a match. I then selected the provided JTR wordlist and successfully recovered the password.

This exercise demonstrated that a small dictionary may not contain every password and that testing with an appropriate wordlist can produce a different result.

**Screenshot placement:**
<img width="1917" height="971" alt="Screenshot 2026-11-30 152346" src="https://github.com/user-attachments/assets/4d0423ce-dedf-4255-84a9-34fda6a37daf" />

<img width="1912" height="968" alt="Screenshot 2026-11-30 152508" src="https://github.com/user-attachments/assets/b7f68eff-4131-4765-95b1-cc1f3077bad7" />

<img width="1917" height="970" alt="Screenshot 2026-11-30 153039" src="https://github.com/user-attachments/assets/14c75027-7c81-474f-b963-33ebebb48701" />

### 2.3 Keeping an Unlocked Copy

To continue the metadata analysis, I used QPDF to create an unlocked copy of the third PDF.

Command used:

```bash
qpdf --password='[REDACTED]' --decrypt patient_report_3.pdf report3_open.pdf
```

The command completed without displaying an error. I used the resulting `report3_open.pdf` file for the next stage.

## 3. Milestone 3 – Deep Reconnaissance

### 3.1 PDF Metadata Analysis

I used ExifTool to inspect the metadata stored in the unlocked PDF.

Command used:

```bash
exiftool report3_open.pdf
```

The output contained several useful metadata fields:

| Field | Observation |
|---|---|
| Author | `j.malik` |
| Comments | Reference to a database backup moved to `/old` |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Title | Pathology Report – E. Thompson |
| File Type | PDF |

The Comments field provided an important clue about a database backup stored in the `/old` directory. The Author field also provided a username-related reference for further analysis.

**Screenshot placement:**
<img width="1917" height="711" alt="Screenshot 2026-11-30 173150" src="https://github.com/user-attachments/assets/f90a594b-78a1-41a5-b478-d8bd2a4c9436" />


### 3.2 Identifying the Database Backup

Based on the metadata clue and the `/old` directory reference in the project solution, I identified the database backup file:

`mediroza_db_backup_2019.sql`

The file was downloaded using Wget.

Command used:

```bash
wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql
```

The download completed successfully.

**Observed output:**
- HTTP response: `200 OK`
- File size: `6346 bytes` (approximately 6.2 KB)
- File saved as: `mediroza_db_backup_2019.sql.1`

**Screenshot placement:**
<img width="1912" height="975" alt="Screenshot 2026-11-30 165852" src="https://github.com/user-attachments/assets/9f8fd22d-8318-43c7-aa5e-4824c53051ed" />


### 3.3 Examining the SQL Backup

The downloaded SQL file contained database information in SQL statement format.

I examined the file to locate the staff record associated with the metadata clue.

Command used:

```bash
grep -in "Jameel Malik" mediroza_db_backup_2019.sql
```

The search returned a matching staff record:

- Name: Jameel Malik
- Job Title: IT Systems Administrator
- Department: IT

The record's email username matched the `j.malik` value found in the PDF Author metadata.

This connected the metadata clue with the corresponding staff record and completed the investigation trail described in the project solution.

**Screenshot placement:**
<img width="1917" height="546" alt="Screenshot 2026-11-30 173204" src="https://github.com/user-attachments/assets/0c64b8a2-47aa-4f22-b2d4-243dc533950c" />


*Note: Confidential patient information and personal employee details from the database backup are not reproduced in this public repository.*

## 4. Key Observations

1. All three PDF files produced crackable password hashes.
2. The first two PDF passwords were recovered using the built-in wordlist.
3. The third PDF required the provided JTR wordlist.
4. PDF metadata contained information that pointed to an old database backup.
5. The SQL backup was downloadable and could be examined as a text-based database file.
6. The `j.malik` metadata value matched the username associated with a staff record in the SQL backup.

## 5. Security Risks Identified

| Finding | Potential Risk |
|---|---|
| Weak PDF passwords | Confidential documents may be accessed by guessing common passwords. |
| Sensitive PDF metadata | Internal information may reveal usernames or infrastructure details. |
| Exposed database backup | Confidential database information may become accessible without proper protection. |
| Publicly accessible old files | Forgotten files can remain exposed after website migrations. |

## 6. Recommendations

- Use strong, unique passwords for confidential PDF documents.
- Remove unnecessary metadata before distributing documents.
- Store database backups outside publicly accessible web directories.
- Disable directory listing on sensitive folders.
- Restrict access to backup files through proper server-side permissions.
- Regularly review old files and remove backups that are no longer required.

## 7. Conclusion

During this stage of the Week 4 project, I completed the PDF hash extraction and password-cracking exercises for all three sample reports. I then used QPDF and ExifTool to examine an unlocked PDF and identify a metadata clue.

Following that clue, I located and downloaded the SQL backup file and used a text search to connect the metadata username with a staff record.

This practical work helped me understand the importance of strong document passwords, secure metadata handling, and protecting database backups from public access.
