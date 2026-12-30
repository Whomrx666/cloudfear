# Cloudfear v3.2.0
![cloudfear preview](cloudfear.jpg)

<p align="center">
  <strong>Cloudflare Bypasser – Cyberpunk Neon Edition</strong><br>
  <em>"Piercing clouds to unveil the truth." – Mr.X</em>
</p>

## Introduction
**Cloudfear v3.2.0** is a multi-method Cloudflare bypasser and real IP discovery framework designed for ethical hackers, penetration testers, and bug bounty hunters. It discovers the origin/real IP behind Cloudflare protection by combining DNS resolution (`A`, `AAAA`, `CNAME`, `MX`), Cloudflare IP range filtering (API + built-in fallback), known cloud provider detection (Google Cloud, AWS, Azure, Akamai, Fastly), reverse DNS lookup, and optional direct HTTP/HTTPS origin validation with confidence scoring. Featuring a cyberpunk neon box-art terminal interface, multi-threaded scanning, online subdomain gathering (`crt.sh` & AlienVault OTX), and multi-format reporting (Normal, JSON, YAML, CSV), Cloudfear runs smoothly on **Termux (Android)**, Linux, Windows, and macOS—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Cloudfear.git
$ cd Cloudfear
$ python3 install.py
```

> **Note:** Cloudfear requires a wordlist file (default: `exploit.txt`) containing subdomain prefixes, one per line. You can pass custom wordlists using the `-w` flag multiple times.

## Run manually
```bash
$ python3 cloudfear.py
```

## Features
- **Multi-Method Real IP Detection** – Resolves `A`, `AAAA`, `CNAME`, and `MX` records, filters Cloudflare ranges, and identifies non-Cloudflare origin candidates.
- **Cloudflare IP Range Filtering** – Fetches official IPv4/IPv6 ranges from Cloudflare API with built-in offline fallback lists.
- **Known Cloud Provider Checker** – Filters out candidates belonging to Google Cloud, AWS, Azure, Akamai, and Fastly to prioritize true origin servers.
- **HTTP/HTTPS Origin Validation** – Optional `--validate` mode sends requests directly to candidate IPs with the target `Host` header to confirm active origin servers.
- **Confidence Scoring Engine** – Rates validated real IPs as `HIGH`, `MEDIUM`, `LOW`, or `NONE` based on reverse DNS match and server header hints (`nginx`, `apache`, `iis`, `lighttpd`, `caddy`, `openresty`, `gunicorn`).
- **Online Subdomain Gathering** – Optional `--online` mode pulls passive subdomains from `crt.sh` and AlienVault OTX.
- **Multi-Threaded Scanner** – Configurable thread workers (default `50`) using `ThreadPoolExecutor` with live `tqdm` progress bar.
- **Multiple Output Formats** – Export scan results as Normal (TXT), JSON, YAML, or CSV.
- **Reverse DNS Lookup** – Resolves PTR records for candidate real IPs.
- **Cyberpunk Box-Art UI** – Neon ANSI colors, `wcwidth`-aware box truncation, `NO_COLOR` standard support, and animated welcome screen.
- **Interactive & CLI Modes** – Provide a domain via argument or enter interactively with a neon boot animation.
- **Graceful Interrupt** – Clean `Ctrl+C` shutdown message and executor cleanup.

## Command-Line Usage
```bash
$ python3 cloudfear.py [OPTIONS] [domain]
```

### Options
| Flag | Description |
|------|-------------|
| `domain` | Target domain (positional, optional — prompts interactively if omitted) |
| `-w, --wordlist <FILE>` | Wordlist file path (can be passed multiple times; default: `exploit.txt`) |
| `-t, --threads <N>` | Number of concurrent threads (default: `50`) |
| `-o, --output <FILE>` | Save report to file |
| `-f, --format <FMT>` | Output format: `normal`, `json`, `yaml`, `csv` (default: `normal`) |
| `-v, --verbose` | Show `not_found` entries in output |
| `-q, --quiet` | Minimal output (suppresses banner and progress) |
| `--online` | Fetch additional subdomains from `crt.sh` and AlienVault OTX |
| `--validate` | HTTP/HTTPS-validate candidate real IPs (slower, higher accuracy) |
| `--only-real` | Only display results with real IP candidates |

### Examples
```bash
# Interactive mode
python3 cloudfear.py

# Basic scan against a target domain
python3 cloudfear.py example.com

# Scan with multiple wordlists and 100 threads
python3 cloudfear.py example.com -w subdomains.txt -w custom.txt -t 100

# Online gathering + HTTP origin validation + JSON export
python3 cloudfear.py example.com --online --validate -f json -o result.json

# Only show domains with real IP candidates (CSV report, verbose)
python3 cloudfear.py example.com --only-real --validate -v -f csv -o real_ips.csv

# Quiet mode with YAML output
python3 cloudfear.py example.com -q -f yaml -o report.yaml
```

## Scan Categories & Status
| Category | Description |
|----------|-------------|
| **⭐ CONFIRMED REAL IPs** | Origin IPs validated via direct HTTP/HTTPS response with matching `Host` header (with confidence badge) |
| **FOUND (Non-Cloudflare)** | Domains resolving to non-Cloudflare IPs (candidate origin IPs) |
| **CLOUDFLARE** | Domains where all resolved IPs belong to Cloudflare ranges |
| **NOT FOUND** | Domains with no `A`/`AAAA` records (shown with `-v`) |
| **ERRORS** | Resolution or validation errors encountered during scan |

## Instructions
1. **Install** dependencies using the commands above.
2. **Prepare wordlist** – Ensure `exploit.txt` or your custom subdomain list exists in the working directory.
3. **Run** `python3 cloudfear.py <domain>` or run without arguments to enter the domain via the interactive cyberpunk welcome screen.
4. **Choose options** – Add `--online` for passive subdomain sources, `--validate` for direct origin HTTP validation, and `-o`/`-f` to save the report.
5. **Review results** – Validated real IPs appear first in the green box-art callout with confidence level, HTTP status/server info, and reverse DNS.
6. **Export** – Use `-f json`, `-f yaml`, `-f csv`, or default `normal` text report.

## Observation
This tool is intended for **educational, research, and authorized security testing purposes only**. Discovering or accessing origin servers behind Cloudflare without explicit written permission from the domain owner is illegal and may violate Terms of Service and local laws. The author assumes **no responsibility** for any misuse, service disruption, damage, or legal consequences arising from the use of this tool. Always obtain proper authorization before conducting any security assessment.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Cloudfear-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>