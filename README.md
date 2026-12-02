# nmapVisualizer

A single HTML file for reviewing Nmap results in the browser. Load a scan and you get a per-host breakdown, a service inventory across the whole scan, a diff against a second scan, and exports you can drop into notes or a report.

## Usage

1. Run Nmap and save the output in any of the supported formats:

   ```bash
   nmap -sC -sV -oA results 10.10.10.0/24
   ```

2. Open `nmapVisualizer.html` in a browser.
3. Drag in a file, pick one with the file picker, or paste the output into the text box and click **Parse**.

To try it without a scan, use one of the built-in demo datasets.

## Supported input

| Format   | Nmap flag | File extension |
|----------|-----------|----------------|
| XML      | `-oX`     | `.xml`         |
| Normal   | `-oN`     | `.nmap`, `.txt` |
| Grepable | `-oG`     | `.gnmap`       |

The format is detected automatically.

## Features

- **Hosts:** each host with its ports, services, versions, and OS guess, plus a port heatmap. Filter ports by open, filtered, or closed.
- **Analysis:** open services grouped by service and version, showing which hosts run each one.
- **Diff:** load a second scan to see which hosts and ports were added, removed, or changed.
- **Search:** match on IP, hostname, OS, port, port range (`1-1024`), service, version, or state. Quick filters for common ports and services.
- **Annotations:** add notes to a port and mark hosts as reviewed or exploited.
- **Export:** CSV, Markdown, an executive summary, or a single-host report. Copy to clipboard or download.

## Privacy

Parsing happens entirely in the browser. Scan data is never uploaded. Annotations are saved in the browser's `localStorage` under the key `nmap_ann`, so they persist between visits on the same machine. Clear site data to remove them.

The page loads its fonts from Google Fonts. If you need it fully offline, it still works without them and falls back to system fonts.

## License

MIT. See [LICENSE](LICENSE).
