<div align="center">

# Cyber Shadow Squad — SMS Bomber (BD)

**A Termux-ready command-line SMS dispatch & API testing utility tailored for Bangladeshi (`+880`) numbers.**

[![Team](https://img.shields.io/badge/Team-Cyber%20Shadow%20Squad-0f172a?style=for-the-badge)](https://github.com/cybershadowsquad)
[![Developer](https://img.shields.io/badge/Developer-Ahmed%20Riju-2563eb?style=for-the-badge)](#author--credits)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux-16a34a?style=for-the-badge)](#installation)
[![Python](https://img.shields.io/badge/Python-3.x-eab308?style=for-the-badge)](#prerequisites)
[![License](https://img.shields.io/badge/License-Educational%20%2F%20Authorized%20Use-dc2626?style=for-the-badge)](#disclaimer)

</div>

---

## Overview

`sms_bomb` is a lightweight CLI utility developed by **Ahmed Riju** under **Cyber Shadow Squad** for testing SMS gateway endpoints, rate-limiting behavior, and OTP delivery workflows against Bangladeshi mobile numbers in Termux.

### Key Features
- **BD Number Formatting:** Built around `+880` / `01XXXXXXXXX` local carrier conventions.
- **Termux Native:** Minimal dependency footprint designed for mobile terminal sessions.
- **Modular Endpoint Handling:** Easy to inspect, enable/disable, or maintain API targets in `main.py`.
- **Interactive CLI Flow:** Straightforward prompts for target entry, count, and request pacing.

---

## Prerequisites

- **Environment:** Android with [Termux](https://f-droid.org/packages/com.termux/) (or a standard Linux shell)
- **Runtime:** Python 3.x and `git`
- **Network:** Active internet connection

---

## Installation

Run the following commands inside **Termux**:

```bash
pkg update -y
pkg upgrade -y
pkg install git -y
pkg install python -y
git clone [https://github.com/cybershadowsquad/sms_bomb](https://github.com/cybershadowsquad/sms_bomb)
cd sms_bomb
python main.py
```

> **Note:** If your repository includes a `requirements.txt` file, install dependencies before launching:
> ```bash
> pip install -r requirements.txt
> ```

---

## Usage

1. Start the script from the repository root:
   ```bash
   python main.py
   ```
2. Enter the target Bangladeshi number in the format requested by the prompt (e.g., `01XXXXXXXXX` or `8801XXXXXXXXX` depending on your script's parser).
3. Configure the request count and delay/interval if prompted.
4. Monitor responses and stop execution anytime with `Ctrl + C`.

---

## Project Structure

```text
sms_bomb/
├── main.py              # Entry point, CLI prompts, and dispatch loop
└── README.md            # Project documentation
```

---

## Troubleshooting

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| `ModuleNotFoundError` | Missing Python packages | Run `pip install -r requirements.txt` or install the missing package |
| `git: command not found` | Git not installed in Termux | Run `pkg install git -y` |
| Frequent timeouts / `429` | Upstream rate limiting or carrier filtering | Increase delay between requests or verify endpoint availability |
| `pkg` lock error | Background Termux process | Restart Termux and re-run `pkg update -y` |

---

## Disclaimer

This repository is provided strictly for **educational purposes, authorized QA testing, and defensive research** (such as verifying OTP throttling and abuse controls on systems you own or have explicit permission to test). Do **not** use this tool for harassment, spam, denial-of-service, or unauthorized traffic. You are solely responsible for complying with applicable laws and carrier terms of service.

---

## Author & Credits

- **Team:** Cyber Shadow Squad (`github.com/cybershadowsquad`)
- **Developer:** Ahmed Riju
