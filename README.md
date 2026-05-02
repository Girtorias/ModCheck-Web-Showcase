# ModCheck Web

Security analysis platform for Minecraft mods — detects malware, suspicious behavior, and vulnerabilities in JAR files.

> Source code available upon request.

---

## What it does

ModCheck lets you upload any Minecraft mod (.jar) and runs a full security analysis on it:

- Scans for known malware signatures using YARA rules
- Executes the JAR in an isolated Docker sandbox and monitors its behavior
- Decompiles the bytecode and flags suspicious patterns
- Generates a risk score (0-100) and a downloadable PDF report
- Detects outbound HTTP requests made by the mod during execution

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Queue | Redis + RQ |
| Auth | JWT |
| Analysis | YARA, Docker sandbox, CFR decompiler |
| Real-time | WebSockets |
| Testing | Pytest, Hypothesis (35 property-based tests) |
| CI/CD | GitHub Actions |
| Infrastructure | Docker, Nginx |

---

## Screenshots

### Login
![Login](screenshots/01-login.png)

### Dashboard
![Dashboard](screenshots/02-dashboard.png)

### Upload
![Upload](screenshots/03-upload.png)

### Analysis Report — Malicious mod detected (85/100 risk score)
![Analysis Report](screenshots/06-analysis-report.png)

### HTTP Request Detection
![HTTP Detection](screenshots/07-http-detection.png)

### AI Assistant
![AI Assistant](screenshots/04-ai-assistant.png)

### Personalization
![Personalization](screenshots/05-personalization.png)

---

## Contact

Source code available upon request — danielbussines200@gmail.com
