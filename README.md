# nmapVisualizer

A single HTML file for triaging Nmap results in the browser. Load a scan and you get per-host breakdowns, CVE and misconfiguration findings ranked by severity, hosts grouped by service, a diff against an earlier scan, and exports for notes and reports.

## Usage

1. Run Nmap. XML output keeps the most detail (CPEs, NSE script output):

   ```bash
   nmap -sV -sC --script vulners -oA results 10.10.10.0/24
   ```

2. Open `nmapVisualizer.html` in a browser.
3. Drag in a file, pick one with the file picker, or paste the output into the text box and click **Parse**.

To try it without a scan, load one of the demo datasets. "XML with NSE vuln scripts" shows the CVE features.

## Supported input

| Format   | Nmap flag | File extension | Keeps NSE output |
|----------|-----------|----------------|------------------|
| XML      | `-oX`     | `.xml`         | Yes |
| Normal   | `-oN`     | `.nmap`, `.txt` | Yes |
| Grepable | `-oG`     | `.gnmap`       | No |

The format is detected automatically.

## How CVE mapping works

Findings come from three places, and each one is labeled with how it was found:

| Basis | Where it comes from | How much to trust it |
|-------|---------------------|----------------------|
| **Confirmed** | An NSE script tested the service and reported `VULNERABLE` (for example `smb-vuln-ms17-010`, `ssl-heartbleed`, `http-vuln-*`), or a script showed a misconfiguration (`ftp-anon`, `smb2-security-mode`, `ssl-enum-ciphers`, `mysql-empty-password`, and others). | High |
| **Version match** | The detected product version falls inside a known affected range, either from Nmap's `vulners` script or from the built-in signature list. | Medium. Linux distros often backport fixes without changing the version string, so the tool flags Debian, Ubuntu, RHEL and similar banners. |
| **Possible** | Only the OS guess and an open port suggest it (for example BlueKeep on a Windows 7 host with 3389 open). | Low. Verify with a targeted check. These never raise a host above MEDIUM. |

Port-level **exposure** notes (Telnet, Redis, Docker API, and so on) are shown separately and do not imply a CVE.

Version comparison handles OpenSSH patch levels (`9.3p1` vs `9.3p2`), OpenSSL letter releases (`1.0.1f`), and pre-release tags. When a script confirms an issue, any weaker guess for the same issue is dropped. Each CVE links to its NVD page.

For the best results, include `--script vulners` (needs `-sV`) and any relevant `vuln` category scripts in your scan.

## Views

- **Hosts:** each host with its ports, services, versions, MAC vendor and OS guess. Click a port to expand its findings, CPEs and full NSE output.
- **Findings:** every finding grouped by issue, sorted by severity and CVSS, with the affected hosts and a remediation note. Filter by minimum severity and by basis.
- **Analysis:** hosts grouped by service (web, SMB, SSH, RDP, LDAP, databases, and more) with one-click copy of each target list, plus risk by host, common ports and a service inventory sorted by worst CVSS.
- **Diff:** load a baseline scan to see new, removed and changed ports and hosts, plus findings that appeared or were resolved since the baseline.
- **Search:** match on IP, hostname, MAC vendor, port, port range (`1-1024`), service, version, CPE, or CVE ID (`cve-2021-41773`).
- **Annotations:** add notes to hosts and ports and mark ports as reviewed or validated. Saved in your browser.

## Exports

Findings CSV, ports CSV, Markdown report, summary, per-host report, target lists by service (web services as URLs, others as `ip:port`), and JSON of the parsed scan with findings. Exports cover the selected host, or all hosts when none is selected.

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `/` or `s` | Focus search |
| `j` / `k` | Next / previous host |
| `a` | Show all hosts |
| `1` `2` `3` `4` | Hosts / Findings / Analysis / Diff |
| `e` | Export |
| `Esc` | Close or clear |
| `?` | Show shortcuts |

## Privacy and safety

Parsing happens entirely in the browser. Scan data is never uploaded. All scan content (banners, hostnames, script output) is escaped before display, so a hostile service banner cannot run script in the page. CSV exports guard against spreadsheet formula injection.

Annotations are saved in the browser's `localStorage` under the key `nmap_ann`. Clear site data to remove them. The page loads its fonts from Google Fonts and falls back to system fonts when offline.

## Limitations

- The built-in signature list covers a focused set of high-impact, commonly found issues. It is not a vulnerability database. Use `--script vulners` for broad coverage.
- Version matching cannot see backported patches or configuration that removes exposure (for example a disabled module).

## License

MIT. See [LICENSE](LICENSE).
