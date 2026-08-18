# Recto

Pull an article off the web and set it properly, then print it to PDF.

Recto fetches a URL through a CORS proxy chain, strips navigation, advertising
and share chrome with a Readability-style scorer, and re-typesets what's left
as real printed matter — justified, hyphenated Georgia (or Palatino, Hoefler,
Baskerville, Charter, Times, Optima) with drop caps, small-cap lead-ins,
smart quotes, and a colophon. Output goes through the browser's own
print-to-PDF, so the result is selectable text, not a screenshot.

**Use it:** open `index.html` (or the Pages URL), paste a URL, press
*Fetch & set*, then *Print to PDF*. In the print dialog set margins to
**Default** and turn **Headers and footers** off.

If a site blocks the proxies, Recto falls back to the Jina reader service;
failing that, paste the text yourself.

One file, no build, no dependencies.
