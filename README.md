# LinkGuard – Malicious Link Detection Tool for Linux

LinkGuard is a command-line security tool designed to **detect malicious or suspicious URLs** that attempt to steal sensitive data, access the camera/mic, perform phishing, use harmful JavaScript, or trigger unsafe redirects.

This tool uses **static analysis**, **dynamic browser-based analysis**, and **heuristic scoring** to classify links as:
- `safe`
- `suspicious`
- `likely-malicious`

LinkGuard is ideal for **cybersecurity students, penetration testers, developers, and Linux users** who want a quick way to evaluate potentially harmful links.

---

## 🚀 Features

### 🔍 Static Analysis
- Detects suspicious JavaScript patterns (eval, atob, cookie access, obfuscation)
- Detects WebRTC scripts (RTCPeerConnection, createOffer, ICE)
- Detects camera/microphone access attempts in code
- Detects iframe permissions (`allow="camera"`)
- Detects hidden fields, form-based data exfiltration
- Checks WHOIS domain age (new domains = more suspicious)
- Checks DNS resolution & IP characteristics
- Checks HTTPS usage & TLS certificate validity
- Flags suspicious TLDs (.xyz, .pw, .top, etc.)
- Flags shortened URLs (bit.ly, t.co, etc.)

### 🧪 Dynamic Analysis (Optional)
LinkGuard can use **Playwright (headless Chromium)** to:
- Detect actual calls to `navigator.mediaDevices.getUserMedia()`
- Detect permission requests for camera/microphone
- Intercept JS execution before the page loads (safe)
- Capture malicious browser behaviors normally invisible to static scanning

### 💡 Other Highlights
- JSON output mode
- Works with single URLs, files, or STDIN
- Designed specifically for Linux security workflows
- Can be integrated into automated scanners or shell scripts

---

## 📦 Installation (Linux)

### 1. Install system dependencies
```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv whois dnsutils
2. Clone the repository
bash
git clone https://github.com/<your-username>/linkguard.git
cd linkguard
3. Create virtual environment
bash
python3 -m venv venv
source venv/bin/activate
4. Install Python dependencies
bash
pip install --upgrade pip
pip install requests beautifulsoup4 tldextract python-whois dnspython
5. (Optional) Install Playwright for dynamic scanning
bash
pip install playwright
python -m playwright install
6. Make tool executable
bash
chmod +x linkguard.py
🛠 Usage
Scan a single URL
bash
./linkguard.py https://example.com
Scan using dynamic browser-based detection
bash
./linkguard.py --dynamic https://malicious-site.com
Scan a list of URLs
bash
./linkguard.py -f urls.txt
JSON output mode
bash
./linkguard.py --json https://testsite.com
Pipe input
bash
cat urls.txt | ./linkguard.py -
🧠 How It Works
1. Static Analysis
The tool downloads the webpage and inspects:

HTML tags

JavaScript content

Forms, hidden inputs

Redirects

URL structure

WHOIS & DNS details

2. Heuristic Scoring Engine
Each suspicious behavior adds a weighted score:

Camera access attempt → +6

External form action → +3

New-domain → +2

Suspicious JS → +2
etc.

Score determines classification.

3. Dynamic Analysis (Optional)
Uses Playwright to:

Load page in headless Chromium

Inject override script before page JS runs

Detect attempts to access camera/mic

Flag permission requests safely
(Your real hardware is never activated.)

📸 Screenshots (Add after uploading images)
scss
![LinkGuard Demo](screenshots/demo.png)
![Static Analysis Output](screenshots/static.png)
![Dynamic Camera Detection](screenshots/dynamic.png)
⚠️ Security Disclaimer
This tool is for educational and defensive cybersecurity use only.

Do not scan URLs without permission.

Run dynamic scans inside a sandbox or VM—dynamic mode executes remote JavaScript.

The tool provides heuristic detection, not a guaranteed malware verdict.

🧩 Project Structure
graphql
linkguard/
 ├── linkguard.py         # Main tool
 ├── README.md            # Documentation
 ├── requirements.txt     # Python dependencies (optional)
 ├── screenshots/         # Demo images (optional)
 └── tests/               # Sample URLs for testing (optional)
🧪 Example Output
Static Scan
makefile
Classification: suspicious (score 5)
Reasons: suspicious_js, young_domain, no_https
Dynamic Scan
yaml
Dynamic flags: { "camera_requested": true }
Classification: likely-malicious (score 12)
🤝 Contributing
Contributions are welcome!

Fork the repo

Create a feature branch

Commit changes

Open a Pull Request

Please follow standard Python best practices and submit clean, documented code.

📄 License
You can choose one:

MIT License (recommended):
swift
Permission is hereby granted, free of charge, to any person obtaining a copy...
Or you can use Apache 2.0 / GPL-3.0 — depending on your preference.
