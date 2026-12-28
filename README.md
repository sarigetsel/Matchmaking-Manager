<div align="center">

<img src="images/icon.png" width="88" alt="Matchmaking Manager icon">

# Matchmaking Manager

**An encrypted, fully offline Windows app for matchmakers**

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-14245a)
![Electron](https://img.shields.io/badge/Electron-14245a?logo=electron&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-14245a?logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-14245a?logo=javascript&logoColor=white)
![AES-256-GCM](https://img.shields.io/badge/Encryption-AES--256--GCM-ff5468)
![Source: private](https://img.shields.io/badge/Source-private-ff5468)

[Videos](#videos) · [Features](#features) · [Architecture](#architecture) · [Engineering](#engineering-highlights) · [Contact](#contact) · [עברית](README.he.md)

</div>

Matchmakers often work with paper notes, spreadsheets and memory. I built this app to give them one organized list of candidates, suggest suitable matches with reasons, and follow every proposal from the first idea to the result.

The information is very personal, so privacy shaped the whole design: there is no server, and the candidate list stays encrypted on the matchmaker's own computer.

> [!IMPORTANT]
> **There is no source code here, on purpose.** This is a commercial product that I sell, so its code is protected and kept in a private repository. This page shows what the app does and how it is built. I am happy to give a live demo or walk through the code in a call.

## Videos

Click a preview to play the full video with sound. The interface is in Hebrew, and all the people shown are fictional.

### App tour (1:04)

[![App tour preview](images/app-tour.gif)](https://sarigetsel.github.io/portfolio/assets/video/matchmaking-tour.mp4)

A walk through the real app, screen by screen:

- signing in, and the built-in guided tour that explains every button
- the dashboard, with the strongest suggestions and the status of open proposals
- the candidate list with search and filters, and a full candidate profile
- smart matches: the score, the reasons behind it, and the matching settings
- tracking proposals, from a new idea to a successful match
- pasting a résumé that fills in the form, and importing a list from Excel
- the security and backup screen

**[▶ Play the app tour](https://sarigetsel.github.io/portfolio/assets/video/matchmaking-tour.mp4)** · [video file](videos/app-tour.mp4)

### Promo video (0:49)

[![Promo video preview](images/promo.gif)](https://sarigetsel.github.io/portfolio/assets/video/matchmaking-promo.mp4)

The short version, made for matchmakers. It starts with the problem (names on notes, phone numbers in Excel, forgotten proposals) and shows how the app solves it: everything at a glance, one-click import, automatic matches and strong privacy. It ends with the two-week free trial.

**[▶ Play the promo](https://sarigetsel.github.io/portfolio/assets/video/matchmaking-promo.mp4)** · [video file](videos/promo.mp4)

## Features

| | |
|---|---|
| **Matches with reasons** | Every pair gets a score, with the reasons for and against it in plain words |
| **Adjustable rules** | Use the automatic rules, or decide what matters and what rules a pair out |
| **Résumé to form** | Paste a free-text résumé and the form fills itself in, with the filled fields marked for review |
| **Excel import** | Recognizes the columns, warns about people already on the list, and can be undone |
| **Proposal tracking** | Follows each proposal through its stages and reminds about ones that got stuck |
| **Backup and recovery** | Automatic encrypted backups, and a personal recovery key for a forgotten password or a new computer |

### Matches, with the reasons in words

![Smart matches with scores and reasons](images/matches.png)

### Dashboard

![Dashboard with top suggestions and proposal status](images/dashboard.png)

### From a pasted résumé to a filled form

| Paste | Review and save |
|---|---|
| ![Pasting a résumé](images/resume-paste.png) | ![The form, filled in automatically](images/resume-filled.png) |

<details>
<summary><b>Excel import screen</b></summary>

![Excel import with column mapping and duplicate handling](images/excel-import.png)

</details>

## Architecture

```mermaid
flowchart LR
  UI["Sandboxed interface<br/>screens, matching, résumé parsing"]
  Bridge["Preload bridge<br/>fixed list of operations"]
  Main["Main process<br/>encryption, files, licensing"]
  Disk[("Encrypted files<br/>and backups")]
  UI <--> Bridge <--> Main <--> Disk
```

The interface has no direct access to files or to Node.js. It can only request operations from a fixed list, and the main process checks where each request came from and whether the license is valid.

**At a glance:** about 7,300 lines of JavaScript with no UI framework, 85 automated tests, and one bundled library (PDF.js, for reading PDF résumés).

## Engineering highlights

### Encryption and keys
- Data is encrypted with **AES-256-GCM** under a random data key.
- That key is wrapped twice: with the password (**scrypt**, plus Windows DPAPI to tie it to the computer), and with a 120-bit recovery key that also works on a new computer.
- Repeated wrong passwords trigger a growing delay.
- The app locks when Windows locks, when the computer sleeps, and after 15 minutes without use.

### Saving without losing data
- Each save goes to a temporary file, is flushed to disk, and only then replaces the previous one.
- The app keeps 30 daily and 12 monthly backups. If the main file is damaged, it opens the next valid copy.

### A matching engine that explains itself
- Pairs are checked in both directions. Half of each factor's score comes from the less satisfied side, because a match has to work for both people.
- Some rules exclude a pair, while softer differences only lower its score.
- The weights adapt to the matchmaker's decisions, within fixed limits. It is a transparent calculation, not a black box.

### Reading messy, real-world input
- The Hebrew résumé parser handles free text, Word and PDF, including Hebrew years, abbreviations and brackets reversed by PDF copying.
- `.xlsx` files are read with my own reader on top of Node's `zlib`, with protection against zip bombs.

### Licensing without a server
- An activation code is an **Ed25519** signature tied to one computer. The app contains only the public key.
- Trial codes carry a signed end date, and turning the clock back does not extend them.

### Electron hardening
- Sandbox and context isolation are on, and Node.js is off in the interface.
- A strict Content Security Policy is in place, and navigation, pop-ups and browser permissions are blocked.

## Trade-offs I chose

- **No cloud, so no sync.** Privacy came first. Moving to another computer takes an encrypted backup and the recovery key.
- **Local license checks.** They work offline but, like any check that runs on the user's machine, cannot fully prevent tampering.

## Contact

**Sara Getzel**

- Demo, purchase or a code walkthrough: [secure.software.il@gmail.com](mailto:secure.software.il@gmail.com)
- More of my projects: [portfolio](https://sarigetsel.github.io/portfolio/)

---

© 2026 Sara Getzel. All rights reserved. The videos, images and text here may not be copied or reused without permission.
