# VulnShield

VulnShield is an early-stage security scanning project with:

- a Python API backend for running scans
- a React dashboard for launching scans and viewing results
- network and reporting utilities for lab-style testing

The project is currently a prototype. It includes working ideas for several checks, but the repository is not yet fully wired into a polished, production-ready scanner.

## Current Stack

- Backend: FastAPI-based Python service
- Frontend: React + Vite
- Scanning helpers: `requests`, `selenium`, `scrapy`, `nmap`

## What It Currently Tries To Do

VulnShield takes a target URL, crawls discovered pages, runs a set of basic checks, and returns summarized results to the dashboard.

The current scanner code focuses on:

- reflected XSS checks
- JavaScript-oriented XSS checks using Selenium
- basic SQL injection error checks
- local file inclusion and traversal checks
- open port discovery
- weak password probing against simple login flows
- network host discovery for lab environments

## Current Repository Layout

The repository is fairly flat right now:

- `main.py`: FastAPI app entrypoint
- `scan_api.py`: API routes for scans, PDF export, and system info
- `core.py`: main scan controller and vulnerability checks
- `vuln_checks.py`: Selenium-based XSS helper
- `crawler.py`: page discovery with Scrapy
- `network_scan.py`: subnet and host scanning helpers
- `report_generator.py`: report export support
- `App.jsx`, `WebScanner.jsx`, `LabScanner.jsx`, `SystemInfoDashboard.jsx`: frontend views

## Important Reality Check

This repository does not yet fully match the larger product description that has been discussed for VulnShield.

What is present today:

- basic XSS-related scanning logic
- SQLi/LFI-style checks
- network and reporting pieces
- a React dashboard concept

What is not fully implemented or verified yet:

- CSRF detection logic
- SSTI detection logic
- a stable end-to-end project structure
- confirmed production-grade scan accuracy
- dependency setup and run instructions that work out of the box

## Known Gaps

The codebase still needs cleanup before it can be treated as a dependable scanner:

- some imports expect a package layout that is not reflected in the current flat file structure
- frontend imports suggest a `components` directory that is not present in this checkout
- environment dependencies are not yet documented cleanly
- some checks are heuristic and should be treated as prototypes, not authoritative findings

## Goal

The long-term goal is to turn VulnShield into a practical web vulnerability scanner with:

- a usable developer CLI
- a clear web dashboard
- modular vulnerability checks
- better reporting and validation

## Status

Prototype in progress. The current code is a foundation, not a finished scanner.
