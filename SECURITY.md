# Security Policy

Polaris Marpelle is a single self-contained HTML file that runs entirely offline in your browser.

- **No network access:** the game makes zero network requests. A strict Content-Security-Policy (`default-src 'none'`) blocks external resources; the font is embedded as data.
- **No data collection:** no analytics, no tracking, no accounts. The only stored data is your language, theme and sound preference in `localStorage` on your own device.
- **No third-party code:** all HTML, CSS and JavaScript are in `index.html`; there are no external libraries, CDNs or outbound links.

## Reporting a vulnerability

If you find a security issue, please open an issue in the project repository describing the problem and how to reproduce it. Please do not include personal data in the report.
