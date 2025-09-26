# Basic Network Scan with Nmap

**Task:** Basic Network Scanning with Nmap  
**Tool used:** Nmap / Zenmap  
**Date:** 26-09-2025  
**Files included:** nmap_scan_results.txt, zenmap_scan_screenshot1.png, zenmap_scan_screenshot2.png

## Steps performed
1. Installed Nmap/Zenmap on Windows 10.
2. Opened Zenmap and entered target: `localhost` (127.0.0.1).
3. Selected profile: `Regular scan` and clicked **Scan**.
4. Copied the output and saved it as `nmap_scan_results.txt`.
5. Captured screenshots of the Zenmap output.

## Commands used
- Scanned localhost using Zenmap GUI (Regular scan).
- Equivalent CLI command: `nmap localhost`

## Scan Results (summary)
- Example open ports found (replace with your actual results):
  - `22/tcp` — **SSH** (remote login)  
  - `80/tcp` — **HTTP** (web server)  
  - `443/tcp` — **HTTPS** (secure web)  
  - `135/tcp` — **msrpc** (Windows RPC)  
  - `445/tcp` — **microsoft-ds / SMB** (file sharing)

> **Important:** Open ports may be normal for a Windows machine (e.g., SMB). However, unnecessary open ports can be security risks and should be closed if not needed.

## Recommendations / Mitigations
- Close unused services or block ports using Windows Firewall or UFW (on Linux).  
- Keep services updated and patch regularly.  
- Restrict access to sensitive services (use firewall rules or VPN).

## Files
- `nmap_scan_results.txt` — raw scan output  
- `zenmap_scan_screenshot1.png` — screenshot 1  
- `zenmap_scan_screenshot2.png` — screenshot 2
