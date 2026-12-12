![2012 National Gallery DC Crime: Digital Forensic Investigation](assets/banner.svg)

![CYB 445](https://img.shields.io/badge/CYB_445-3d5f6e?style=for-the-badge) ![4 Evidence Sources](https://img.shields.io/badge/4_Evidence_Sources-3d5f6e?style=for-the-badge) ![12 Evidence Items](https://img.shields.io/badge/12_Evidence_Items-3d5f6e?style=for-the-badge)

**Contents:** [Case](#case) · [Evidence](#evidence) · [Tools](#tools) · [Workflow](#workflow) · [Findings](#findings) · [Summary](#summary) · [Limitations](#limits) · [Conclusion](#conclusion)

<a name="case"></a>

![Case Background](assets/header-case.svg)

A digital forensic investigation of the **2012 National Gallery DC Crime** scenario, completed for *CYB 445: Digital Forensics and Incident Response*.

The case involves two linked crimes planned in July 2012: the **defacement of artwork** from Majavia on display at the National Gallery DC, and the **theft of valuable stamps** from the gallery.

| Person | Role in the scenario |
| --- | --- |
| **Carry** (alias *Cat*, `catsumtwelve`) | Local planner of the foreign-sponsored defacement plot |
| **Alex** | Overseas financier who recruited Carry |
| **Tracy** | Gallery employee who communicated with Carry |
| **Coral** | Recipient of the stamp insurance files, identity not confirmed |

<a name="evidence"></a>

![Evidence Sources](assets/header-evidence.svg)

| Source | Image | Seized |
| --- | --- | --- |
| Tracy's mobile phone | E01 + TAR extraction | July 15, 2012 |
| Carry's tablet | E01 | July 16, 2012 |
| Tracy's home computer (MacBook Air, HFS+) | `tracy-home-2012-07-16-final.E01` | July 16, 2012 |
| Tracy's external hard drive (ExFAT) | `tracy-external-2012-07-16-final.E01` | July 16, 2012 |

All original images were kept read-only throughout the investigation.

<a name="tools"></a>

![Tools](assets/header-tools.svg)

![Autopsy](https://img.shields.io/badge/Autopsy-3d5f6e?style=flat) ![FTK Imager 8.3](https://img.shields.io/badge/FTK_Imager-8.3-3d5f6e?style=flat) ![DMDE 4.5](https://img.shields.io/badge/DMDE-4.5-3d5f6e?style=flat)

| Tool | Used for |
| --- | --- |
| **Autopsy** | Examining the tablet and home computer images and their artifact categories |
| **FTK Imager** | Adding the images, verifying integrity (MD5 / SHA-1) and exporting RAW (dd) copies |
| **DMDE** | Identifying file systems, browsing folders, and recovering deleted files and emails |

<a name="workflow"></a>

![Investigation Workflow](assets/header-workflow.svg)

1. **Case setup** in the forensic tool for each evidence source.
2. **Integrity verification**: every image's computed MD5 was compared with its stored hash.
3. **Examination** of email, browser history, applications and file storage.
4. **Recovery** of deleted documents and email messages.
5. **Correlation** of evidence across devices to link the suspects.
6. **Documentation** of every step with screenshots.

<a name="findings"></a>

![Key Findings](assets/header-findings.svg)

### 1. Carry's tablet

Emails from Carry's `catsumtwelve` account show plans with Alex to bring operatives into the gallery with tools to deface Majavian artwork, and messages to Tracy offering money under a **flash mob** cover story to get security details and exhibit locations. Browser history shows research on the gallery's security and schedules, and steganography and encryption were used to hide communications.

<img src="images/01-autopsy-carry-tablet.jpeg" width="720" alt="Carry's tablet in Autopsy">

### 2. Tracy's home computer in Autopsy

Autopsy flagged encryption-related artifacts and file extension mismatches for further examination.

<img src="images/02-autopsy-artifact-types.png" width="480" alt="Autopsy artifact categories">

### 3. Evidence integrity

Both computer images were verified in FTK Imager. The computed MD5 matched the stored hash and no bad blocks were found.

| Image | MD5 | SHA-1 |
| --- | --- | --- |
| External drive | `1c68890ebeb70449fbb7fcf205740faa` | `1895a397241cd9e2d098c50b8886725bfb837b8c` |
| Home computer | `8e388fac32d4bcd7eb6d2f2cf95a73dc` | `1bb836cf672c4efcf1b51f127cfde8f700959c3d` |

<img src="images/03-ftk-verify-external.jpeg" width="400" alt="External drive MD5 verified"> <img src="images/04-ftk-verify-home.jpeg" width="400" alt="Home computer MD5 verified">

### 4. Deleted gallery documents on the external drive

The E01 opened directly showed only unallocated space, so a RAW copy was exported. DMDE then found a 14.1 GB ExFAT volume named *External*, and six deleted documents were recovered: gallery templates, `securityrotation.pdf` (a security staff duty schedule) and three stamp insurance files.

<img src="images/05-dmde-exfat-external.png" width="720" alt="DMDE finds the ExFAT volume">

<img src="images/08-recovered-documents.jpeg" width="560" alt="The six recovered documents">

### 5. Stamp insurance memorandum

The recovered memo lists three insured stamp lots worth **$84,000** in total: Lot 25 Armed Forces Reserve ($43,000), Lot 26 Stamp of Kazakstan2 ($29,000) and Lot 27 BradyCo ($12,000). Deleted copies were also found on the home computer.

<img src="images/09-stamp-insurance-memo.jpeg" width="520" alt="Recovered stamp insurance memo">

### 6. Tracy's home computer in DMDE

DMDE identified an 18.6 GB HFS+ volume named *MacBook Air HD* (Mac OS X). Sent emails were recovered from Tracy's Mail folder, and deleted files from Trash and Documents.

<img src="images/07-dmde-hfs-macbook.png" width="720" alt="DMDE finds the HFS+ volume">

### 7. Encrypted archive sent outside the gallery

`documents.zip` in the Trash holds a password-protected copy of *Stamp Insurance 2.pdf*. Email **411.emlx** (July 9, 2012) shows Tracy sending it to an outside Hotmail address with the subject *things*. Cross-checking her other emails shows that **Coral** is most likely a separate person, not Tracy's alias as first assumed.

<img src="images/10-encrypted-documents-zip.png" width="320" alt="documents.zip asks for a password"> <img src="images/11-email-411.png" width="480" alt="Email 411.emlx">

### 8. Tracy agrees to help Carry

Earlier emails (281 and 355.emlx) show financial pressure and Carry's first contact. In **443.emlx** (July 10, 2012) Tracy replies to Carry: *"I can definitely help get your tablet in."*

<img src="images/12-email-443.png" width="520" alt="Email 443.emlx">

<a name="summary"></a>

![Evidence Summary](assets/header-summary.svg)

| ID | Evidence | Source | Significance |
| --- | --- | --- | --- |
| E-01 | Emails between Carry and Alex | Carry's tablet | Coordination of the defacement plan |
| E-02 | Emails between Carry and Tracy | Carry's tablet | Museum information sought under a flash mob pretext |
| E-03 | National Gallery browser history | Carry's tablet | Prior research and preparation |
| E-04 | Steganographic and encrypted files | Carry's tablet | Possible concealment of communications |
| E-05 | Encryption-related artifacts | Tracy's home computer | Possibly concealed information |
| E-06 | File extension mismatches | Tracy's home computer | Files needing further investigation |
| E-07 | Deleted security schedule and insurance files | Tracy's external drive | Tracy held internal security and stamp information |
| E-08 | Stamp insurance memo (Lots 25–27, $84,000) | Tracy's home computer | Identifies the stamps and their value |
| E-09 | Password-protected `documents.zip` | Tracy's home computer | Insurance files archived and encrypted |
| E-10 | Email 411.emlx (July 9, 2012) | Tracy's home computer | Insurance files sent to an outside address |
| E-11 | Emails 281 and 355.emlx | Tracy's home computer | Financial pressure and first contact with Carry |
| E-12 | Email 443.emlx (July 10, 2012) | Tracy's home computer | Tracy agrees to help Carry bring in a tablet |

<a name="limits"></a>

![Limitations](assets/header-limits.svg)

- Specific findings from Tracy's phone were not confirmed.
- E-01 to E-04 are reported from the tablet analysis without artifact-level screenshots.
- `documents.zip` could not be opened with the candidate password tested.
- The identity of **Coral** and the owner of the receiving address remain unconfirmed.

<a name="conclusion"></a>

![Conclusion](assets/header-conclusion.svg)

The evidence links **Carry** to a foreign-backed plan to deface artwork at the National Gallery DC, and links **Tracy** to the planned stamp theft: she held deleted security and insurance documents, sent the encrypted insurance files to an outside address, and agreed to help Carry get a tablet past gallery security. On its own, this does not prove that Tracy knew the final goal.

The investigation shows the value of verified evidence, systematic examination, careful documentation and clear separation between confirmed and suspected findings.

![footer](assets/footer.svg)
