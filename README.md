# Pentest_Crawler
Recon tool to crawl a website and flag interesting links based on keywords, extensions, and robots.txt.
# Python Security Crawler

A simple but effective Python script for performing initial web reconnaissance. This tool crawls a target website to discover potentially sensitive files, directories, and exposed links that could be useful during a security assessment.

## Features

This crawler is designed to automate common recon tasks:

* **Recursive Crawling:** Spiders all pages on the same domain starting from a given URL.
* **`robots.txt` Parsing:** Automatically fetches and parses `robots.txt` to find `Disallow` entries.
* **Keyword Hunting:** Flags URLs containing sensitive keywords (e.g., `admin`, `login`, `portal`, `backup`).
* **Extension Hunting:** Flags links to potentially sensitive files (e.g., `.sql`, `.bak`, `.env`, `.log`, `.zip`).
* **Comment Discovery:** Scans HTML comments for hidden or commented-out URLs.
* **Directory Listing Detection:** Identifies open directory listings.

## Usage

This script is intended for ethical hacking and authorized security testing purposes only.

### 1. Setup

First, clone the repository and install the required packages:

```bash
pip install -r requirements.txt
