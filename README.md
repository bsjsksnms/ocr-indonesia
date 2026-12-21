# OCR Lokal Indonesia

Skill untuk membaca teks Indonesia dari gambar secara lokal dengan Tesseract, tanpa upload ke layanan luar.

Screenshots carry exact numbers: prices, statistics, table values. Reading them by eye invites transcription errors, and sending them to a cloud OCR service means your images leave your machine. This skill runs Tesseract locally with Indonesian plus English language data, tuned for the screenshots and scans Indonesian users actually share.

## The problem

- One misread digit in a statistic or price becomes a published mistake.
- Cloud OCR needs accounts, keys, and uploads; sensitive screenshots should not travel.
- Default OCR settings struggle with UI screenshots, where text is scattered instead of in neat paragraphs.

## How to use

Requirements: Tesseract 5 with `ind` and `eng` language data.

```bash
# Regular block of text (default page segmentation)
tesseract screenshot.png stdout -l ind+eng --psm 6

# Scattered UI text
tesseract screenshot.png stdout -l ind+eng --psm 11

# Single line
tesseract line.png stdout -l ind+eng --psm 7

# Full scanned page
tesseract page.png stdout -l ind+eng --psm 3
```

For scanned PDFs, render each page to an image first (for example with `pdftoppm`), then OCR page by page. If a PDF already contains a text layer, extract that instead of OCR-ing it.

Give your agent this skill and an image:

```text
Read the numbers in this screenshot exactly. Cross-check anything
that looks like 0/O or 1/l before reporting.
```

## Example

```text
Input: screenshot of a statistics table.
Output: rows transcribed with Indonesian thousand separators kept
as printed (1.329.711), flagged where a character was ambiguous.
```

## Limits and safety

- OCR is a cross-check for exact strings and numbers, not a replacement for looking at the image. Layout, color, icons, and context still need eyes (human or vision model).
- Classic confusions: 0 vs O, 1 vs l vs I, 5 vs S, and Indonesian formatting where dots separate thousands and commas mark decimals. Verify any number you plan to publish against the image or the primary source.
- Everything runs locally: no network, no uploads, no keys. Keep it that way for documents containing personal or financial data, and do not store transcribed copies you do not need.
- Small, stylized, or low-contrast text will degrade accuracy. Upscaling the image 2x often helps more than switching engines.

## License

MIT. See [LICENSE](LICENSE).
