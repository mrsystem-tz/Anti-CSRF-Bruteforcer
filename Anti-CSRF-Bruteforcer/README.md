# 🛡️ Anti-CSRF Login Bruteforcer v1.0

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python%203-blue.svg" alt="Python3">
  <img src="https://img.shields.io/badge/Category-Red%20Team%20/%20Pentest-red.svg" alt="Category">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

An advanced command-line (CLI) automation tool designed to bypass Anti-CSRF tokens during authentication security assessments. Built specifically for security researchers and penetration testers evaluating web applications like DVWA (Dam Vulnerable Web Application).

---

## 👤 Author & Branding
* **Founder & CEO:** **MRSYSTEM_TZ**
* **Project Name:** Anti-CSRF Login Bruteforcer
* **Purpose:** Educational & Authorized Penetration Testing

---

## 🎯 Key Features
* **Dynamic Token Extraction:** Automatically parses HTML using `BeautifulSoup` to grab fresh `user_token` values for every single attempt.
* **Memory Efficient:** Uses Python iterators to read large wordlists (like RockYou) line-by-line without high RAM consumption.
* **Interactive CLI:** No code modification required. Prompts for target URL, username, and wordlist path at runtime.

## 🚀 Installation & Usage

### 1. Clone the Repository
```bash
git clone [https://github.com/mrsystem-tz/Anti-CSRF-Bruteforcer.git](https://github.com/mrsystem-tz/Anti-CSRF-Bruteforcer.git)
cd Anti-CSRF-Bruteforcer

2. Install Dependencies
pip3 install -r requirements.txt

3. Run the Tool
python3 bypass_anticrftoken.py 

🛠️ Requirements

beautifulsoup4
requests

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

⚠️ Disclaimer

This tool is developed strictly for educational and authorized security testing purposes. The author (MRSYSTEM_TZ) is not responsible for any misuse or damage caused by this program.

