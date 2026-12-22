# Networks and Systems Security — E-Portfolio

## Some choices I made and why

| Choice | Reason |
|---|---|
| Hosting on GitHub | Weekly work is code-heavy; GitHub keeps code, documentation, and evidence in one place, and I already use it heavily. |
| Documentation as README.md | Easiest to read alongside the code — no need to download a separate PDF. |
| Jupyter Notebooks for the labs | The output is captured inline when the notebook runs, so evidence of execution is baked in — no screenshots to maintain. |
| A single venv at the repo root | Every week runs against the same `requirements.txt`, so a fresh clone reproduces every lab with one `pip install`. |

## How to run

Use Python 3.12 or newer. At the repo root, create and activate a virtual environment:

```bash
python -m venv .venv
./.venv/Scripts/Activate.ps1   # Windows PowerShell
# or
source .venv/bin/activate      # macOS / Linux
```

Install the dependencies (this includes `ipykernel`, which VSCode needs to execute the `.ipynb` notebooks):

```bash
pip install -r requirements.txt
```

Open the relevant `.ipynb` in VSCode with the `.venv` kernel selected to run the notebooks.

---

## Week 1 — Introduction to Computer Security

Installed VSCode and set up Python. Filled out the introduction-to-Python notebook and, during the seminar, answered a series of cybersecurity questions to test existing knowledge.

- Introduction notebook: [`week1/`](week1/)
- Seminar materials: [`week1/NSSec_W01_Workshop.pdf`](week1/NSSec_W01_Workshop.pdf)
- Lecture slides: [`week1/1 - WK01 (1).pdf`](week1/1%20-%20WK01%20(1).pdf)

## Week 2 — Network Security Fundamentals

Learned how to encrypt and securely transfer messages between processes over a socket. The receiver generates an RSA keypair, exchanges a symmetric AES key with the sender, and decrypts the message. Keys are regenerated locally with `generate_keys.py` — they are **not** committed, so anyone cloning the repo can reproduce the demo from scratch.

- Sender: [`week2/lab_code/sender.py`](week2/lab_code/sender.py)
- Sender terminal : ![`week2\lab_code\sender.png`](week2\lab_code\sender.png)
- Receiver: [`week2/lab_code/receiver.py`](week2/lab_code/receiver.py)
- Receiver terminal: ![`week2/lab_code/receiver.png`](week2/lab_code/receiver.png)
- Key generator: [`week2/lab_code/generate_keys.py`](week2/lab_code/generate_keys.py)
- Seminar materials: [`week2/NSSec_W02_Sem.pdf`](week2/NSSec_W02_Sem.pdf)

To run:

```bash
cd week2/lab_code
python generate_keys.py    # once — creates private_key.pem / public_key.pem
python receiver.py         # terminal 1
python sender.py           # terminal 2
```

## Week 3 — Authentication & Access Control

Explored password strength analysis, password hashing (MD5 / SHA-256 vs bcrypt), salt & pepper, TOTP-based 2FA, brute-force simulation, and a complete authentication system.

| Section | Notebook |
|---|---|
| 1. Password strength analysis | [`week3/strength_analysis.ipynb`](week3/strength_analysis.ipynb) |
| 2. Hashing (MD5, SHA-256, bcrypt) | [`week3/hashing.ipynb`](week3/hashing.ipynb) |
| 3. Salt & pepper | [`week3/salt_pepper.ipynb`](week3/salt_pepper.ipynb) |
| 4. 2FA with TOTP | [`week3/2fa_totp.ipynb`](week3/2fa_totp.ipynb) |
| 5. Brute-force simulation | [`week3/bruteforce.ipynb`](week3/bruteforce.ipynb) |
| 6. Complete authentication system | [`week3/complete_system.ipynb`](week3/complete_system.ipynb) |

- Seminar materials: [`week3/NSSec_W03_Sem.pdf`](week3/NSSec_W03_Sem.pdf)
- Quiz proof: [`week3/quiz.pdf`](week3/quiz.pdf)

## Week 4 — Malicious Software

Built a trusted file-hash baseline, flagged tampering by comparing later scans
against it, scanned sample scripts for malicious signature patterns, simulated
worm propagation across a mock network, and assembled a small outbound-traffic
monitor as a countermeasure prototype.

| Section | Notebook |
|---|---|
| 1. File integrity checker | [`week4/integrity_checker.ipynb`](week4/integrity_checker.ipynb) |
| 2. Detecting suspicious changes | [`week4/change_detector.ipynb`](week4/change_detector.ipynb) |
| 3. Signature-based malware detection | [`week4/signature_scanner.ipynb`](week4/signature_scanner.ipynb) |
| 4. Worm propagation simulation | [`week4/worm_simulation.ipynb`](week4/worm_simulation.ipynb) |
| 5. Countermeasure design | [`week4/monitoring_prototype.ipynb`](week4/monitoring_prototype.ipynb) |

- Seminar materials: [`week4/NSSec_WK04_Sem.pdf`](week4/NSSec_WK04_Sem.pdf)
- Quiz proof: [`week4/quiz.pdf`](week4/quiz.pdf)

## Week 5 — Web Security & Vulnerabilities

Scanned deliberately vulnerable web applications for common web vulnerabilities.
Wapiti was run against Google Gruyere, with the raw scanner output kept for
reference. OWASP Juice Shop was used as a second target to inspect the same
classes of issues manually. Findings and notes are in the notebooks.

| Section | Notebook |
|---|---|
| 1. Wapiti scan (Google Gruyere) | [`week5/wapiti_scan.ipynb`](week5/wapiti_scan.ipynb) |
| 2. Juice Shop testing | [`week5/juice.ipynb`](week5/juice.ipynb) |

- Seminar materials: [`week5/NSSec_W05_Sem.pdf`](week5/NSSec_W05_Sem.pdf)
- Wapiti output: [`week5/wapiti_output/`](week5/wapiti_output/)
- Juice Shop screenshot: [`week5/juice-shop.png`](week5/juice-shop.png)

## Week 6 — Penetration testing

Explored the reconnaissance and scanning phases of a penetration test: passive whois/IP lookup, black-box HTTP header inspection, a pure-Python port scanner, and service detection via `python-nmap`. All active scanning was confined to localhost or a public informational domain, in line with the workshop's ethical scoping rules.

| Section | Notebook |
|---|---|
| 1. Passive reconnaissance | [`week6/whois_lookup.ipynb`](week6/whois_lookup.ipynb) |
| 2. Black-box recon | [`week6/blackbox_recon.ipynb`](week6/blackbox_recon.ipynb) |
| 3. Port scanner | [`week6/port_scanner.ipynb`](week6/port_scanner.ipynb) |
| 4. Nmap service detection | [`week6/nmap_scan.ipynb`](week6/nmap_scan.ipynb) |

- Seminar materials: [`week6/NSSec_W06_Sem.pdf`](week6/NSSec_W06_Sem.pdf)

## Week 7 —  IoT & Cloud Security

Week 7 lab quiz : [`week7/week7_quiz.png`](week7/week7_quiz.png)

## Week 8 — Reverse Engineering

Static analysis of a benign Windows Portable Executable (Microsoft Sysinternals Procmon.exe). The sample is never executed; every step is static. The workflow covers cryptographic hashes as IOCs, printable string extraction, PE header and import inspection, YARA rule matching, and an integrated triage pipeline.

| Section | Notebook |
|---|---|
| 1. Hash calculation | [`week8/hashes.ipynb`](week8/hashes.ipynb) |
| 2. String extraction | [`week8/string_extraction.ipynb`](week8/string_extraction.ipynb) |
| 3. PE header inspection | [`week8/pe_inspection.ipynb`](week8/pe_inspection.ipynb) |
| 4. YARA analysis | [`week8/yara_analysis.ipynb`](week8/yara_analysis.ipynb) |
| 5. Integrated triage | [`week8/integrated_triage.ipynb`](week8/integrated_triage.ipynb) |

- Seminar materials: [`week8/NSSec_W08_Sem.pdf`](week8/NSSec_W08_Sem.pdf)
- Sample download: [Sysinternals Process Monitor](https://learn.microsoft.com/sysinternals/downloads/procmon)

## Week 9 — Gen AI Security

Deployed a small LLM locally with Ollama and tested the major generative AI threat
categories from the lecture: prompt injection, data poisoning, model inversion, and
model extraction. The tests were repeated against a second model to compare
behaviour, and the final notebook proposes mitigation strategies based on the
observed results. All inference ran locally, so no data left the machine.

| Section | Notebook |
|---|---|
| 1. Local model setup | [`week9/deploy_local.ipynb`](week9/deploy_local.ipynb) |
| 2. Threat categories | [`week9/threat_categories.ipynb`](week9/threat_categories.ipynb) |
| 3. Model comparison | [`week9/model_comparison.ipynb`](week9/model_comparison.ipynb) |
| 4. Defence proposals | [`week9/defences.ipynb`](week9/defences.ipynb) |

- Seminar materials: [`week9/NSSec_W09_Sem.pdf`](week9/NSSec_W09_Sem.pdf)


---

## Reflection

The full write-up lives at the repo root:

- [`reflections.docx`](reflections.docx)
- [`reflections.pdf`](reflections.pdf)