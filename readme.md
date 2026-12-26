# Cyber-Watchdog: Omega Protocol

A C++ command-line tool that compares a suspicious file with a baseline file and writes an HTML report.

![Cyber-Watchdog report](watchdog-image.png)

## What it does

- **Static checks:** entropy of the file and of four equal parts, file type from the first bytes, a Windows program with a false extension, and names of Windows functions that malware often uses.
- **Indicators:** finds IP addresses, URLs, e-mail addresses, and words that are typical for ransomware or virtual machine checks.
- **Similarity:** Jaccard index of the words, and Levenshtein distance of a simple block signature.
- **Report:** a score from 0 to 100 with its reasons, a chart and a hex dump of the first 512 bytes.

The files are only read. They are never started.

## Run it

Needs a C++11 compiler. Tested with GCC 4.9 on Windows.

```bash
git clone https://github.com/hassaanshakeel1/cyber-watchdog-omega.git
cd cyber-watchdog-omega
g++ -std=c++11 cyberwatchdog.cpp -o cyberwatchdog
./cyberwatchdog
```

Enter the path of the suspicious file, then the path of the baseline file. The report is `CyberWatchdog_Warfare.html`. It loads Chart.js, Vanilla-Tilt and fonts from the internet.

## Limits

- The rules are simple heuristics. Harmless files can get a high score: a ZIP file has high entropy, and a text can contain the word "recovery".
- The hash is DJB2. It shows a difference between two files, but it is not a cryptographic proof of integrity.
- This is a learning project, not a replacement for antivirus software.

## Authors

**Hassaan Shakeel**, BS Cyber Security, Air University, Multan Campus. [GitHub](https://github.com/hassaanshakeel1) | [LinkedIn](https://www.linkedin.com/in/hyehassaan)

**Ahmad Ali**, co-author of the code.

## Licence

[MIT](LICENSE)
