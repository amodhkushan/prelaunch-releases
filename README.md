<div align="center">

# Prelaunch Web Tester by Averro

**An all-in-one offline-capable desktop website diagnostics, pre-deployment auditing, and quality assurance suite for Windows.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/amodhkushan/prelaunch-releases/releases)
[![Latest Release](https://img.shields.io/github/v/release/amodhkushan/prelaunch-releases?style=for-the-badge&color=2ea44f)](https://github.com/amodhkushan/prelaunch-releases/releases/latest)
[![Runtime](https://img.shields.io/badge/Self--Contained-Zero%20External%20Dependencies-111827?style=for-the-badge)](#architecture--bundled-runtime)
[![Built By](https://img.shields.io/badge/Built%20By-Averro-FF5722?style=for-the-badge)](#about-averro)

[Download Latest Release (v1.0.0)](https://github.com/amodhkushan/prelaunch-releases/releases/latest) • [Installation Guide](#installation) • [Diagnostic Modules](#diagnostic-modules) • [System Requirements](#system-requirements)

</div>

---

## Overview

**Prelaunch Web Tester by Averro** is a standalone Windows desktop application built for web developers, QA engineers, agencies, and site owners to audit local development builds (`http://localhost/...`) and live staging/production websites before launch.

Rather than juggling multiple browser extensions, online checkers, and command-line scripts, Prelaunch runs a complete six-pillar technical audit in seconds, generates weighted health scores, and stores every test run locally in an embedded database so you can compare progress across builds.

> **Repository Notice:** This public repository serves as the official distribution and release hub for **Prelaunch Web Tester by Averro** Windows installers and release notes.

---

## Download

| Release | Platform | Architecture | Package Type | Download |
| :--- | :--- | :--- | :--- | :--- |
| **v1.0.0** | Windows 10 / 11 | 64-bit (`x64`) | Standalone NSIS Installer (`.exe`) | [Download from Releases](https://github.com/amodhkushan/prelaunch-releases/releases/latest) |

---

## Key Features

* **Six-Pillar Website Diagnostics:** Run targeted or full-suite audits covering **SEO**, **Performance**, **Security**, **Links**, **Accessibility**, and **Forms** in a single click.
* **Localhost & Staging Ready:** Directly inspect local development environments (`http://localhost/...`, `127.0.0.1`, XAMPP/WAMP/Docker stacks) as well as public staging and production URLs without external cloud scanners needing public internet access to your machine.
* **Weighted Overall Scoring:** Receive an instant `0–100` overall readiness score alongside granular per-category scores (`Pass`, `Warning`, and `Fail` indicators) and actionable remediation details.
* **Persistent Local Test History:** Every scan is automatically recorded in a local SQLite database with timestamps and scores, allowing one-click review of past runs from the sidebar.
* **Zero-Configuration Standalone Runtime:** Ships with its own embedded desktop shell and self-contained backend runtime—no separate PHP, XAMPP, Node.js, or database installation required on the target PC.

---

## Diagnostic Modules

| Module | What It Audits |
| :--- | :--- |
| **SEO** | `<title>` tag presence and length, `<meta name="description">`, `<h1>` structure, image `alt` coverage, canonical link tags, mobile viewport configuration, Open Graph metadata, `/robots.txt`, and `/sitemap.xml`. |
| **Performance** | Server response time (TTFB), total payload transfer size, asset weight distribution, compression headers, caching headers, and render-blocking resource checks. |
| **Security** | HTTPS enforcement, `Strict-Transport-Security` (HSTS), `Content-Security-Policy` (CSP), `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and mixed-content exposure. |
| **Links** | Internal and external anchor validation, HTTP status verification (`200`, `301/302`, `404`, `5xx`), broken link detection, and empty/malformed `href` attributes. |
| **Accessibility** | HTML `lang` attribute declaration, image `alt` text compliance, form control `<label>` associations, landmark structure, and semantic heading hierarchy. |
| **Forms** | Form `action` and `method` attributes, input `name`/`type` validity, CSRF token presence checks on state-changing forms, and required field/label hygiene. |

---

## System Requirements

* **Operating System:** Windows 10 (version 1809 or later) or Windows 11 (64-bit)
* **Processor:** Dual-core x64 processor (Intel Core i3 / AMD Ryzen 3 or newer recommended)
* **Memory (RAM):** 4 GB minimum (8 GB recommended for large multi-page/asset audits)
* **Storage:** ~250 MB free disk space for application installation and local SQLite history
* **Network:** Required only when auditing remote/staging URLs; local `localhost` audits work completely offline

---

## Installation

1. Download the latest Windows installer (`.exe`) from the [**Releases**](https://github.com/amodhkushan/prelaunch-releases/releases/latest) page.
2. Double-click the downloaded `.exe` file to launch the setup wizard.
3. *(Optional)* If **Windows Defender SmartScreen** displays *"Windows protected your PC"* because the community release binary is unsigned, click **More info** → **Run anyway**.
4. Follow the installer prompts to complete setup, then launch **Prelaunch Web Tester by Averro** from your Desktop shortcut or Windows Start Menu.

---

## Quick Start Guide

1. **Launch the Application:** Open **Prelaunch Web Tester by Averro** from your Desktop or Start Menu.
2. **Enter Target URL:** Type your local project URL (e.g., `http://localhost/my-project/`) or staging URL into the top test bar.
3. **Select Audit Categories:** Keep all six modules checked (**SEO**, **Performance**, **Security**, **Links**, **Accessibility**, **Forms**) or toggle specific categories for focused testing.
4. **Click `Run`:** Wait a few seconds while Prelaunch fetches, parses, and evaluates the target page.
5. **Review & Iterate:** Expand any category card in the diagnostics dashboard to inspect individual checks, fix issues in your codebase, and re-run to verify score improvements.

---

## Architecture & Bundled Runtime

Prelaunch Web Tester is engineered as a self-contained Windows desktop application:

* **Desktop Shell:** Electron desktop window with native Windows integration, custom taskbar/window branding, and isolated local execution.
* **Embedded Diagnostic Engine:** Bundled PHP 8.6 runtime spun up locally on an internal loopback port for fast HTML DOM parsing, HTTP inspection, and parallel check execution.
* **Local Storage:** Embedded SQLite database storing test history and diagnostic breakdowns locally on the user's machine—your scan history never leaves your PC.

---

## Changelog

### v1.0.0 — Initial Public Release
* Full six-module website diagnostics engine (**SEO**, **Performance**, **Security**, **Links**, **Accessibility**, **Forms**).
* Full-width Website Diagnostics Dashboard with expandable check breakdowns and weighted overall health scoring.
* Persistent local SQLite history sidebar with quick-reload for previous test runs.
* Official **Averro** desktop branding, custom Windows executable/taskbar iconography, and self-contained NSIS installer.

---

## Feedback & Issue Reporting

Found a bug, false positive in a diagnostic rule, or have a feature request for an upcoming version?

* Open an issue in this repository under the [**Issues**](https://github.com/amodhkushan/prelaunch-releases/issues) tab with:
  * Your Windows version and app release version (e.g., `v1.0.0`)
  * The type of target URL tested (`localhost` vs. live HTTPS domain)
  * Steps to reproduce or screenshots of the diagnostic output

---

## About Averro

**Prelaunch Web Tester** is designed, engineered, and maintained by **Averro**—building practical, developer-focused desktop tools, web utilities, and custom software solutions.

---

<div align="center">
<sub>© 2026 Averro. All rights reserved.</sub>
</div>
