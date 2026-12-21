---
name: ocr-lokal-indonesia
description: Read Indonesian text from images locally with Tesseract (ind+eng), tuned for screenshots and scans. Use when exact numbers or wording must be transcribed without uploading the image anywhere.
---

# OCR Lokal Indonesia

Engine: Tesseract 5, languages `ind+eng`, fully local.

## Choosing page segmentation

- `--psm 6` default for a uniform block of text.
- `--psm 11` for scattered UI screenshots.
- `--psm 7` for a single line.
- `--psm 3` for a full scanned page.

```bash
tesseract <image> stdout -l ind+eng --psm 6
```

Scanned PDF: render pages to images first (`pdftoppm`), OCR each page. PDF with a text layer: extract the text directly, skip OCR.

## Workflow

1. Run OCR with the psm that matches the image type. If output is garbled, retry another psm and an upscaled (2x) copy before giving up.
2. Cross-check ambiguous characters against the image itself: 0/O, 1/l/I, 5/S.
3. Preserve Indonesian number formatting as printed: dots for thousands, comma for decimals. Do not silently convert.
4. Report the transcription, and flag every spot that was uncertain instead of guessing.

## Safety

- Local only: no network calls, uploads, accounts, or keys.
- Do not OCR documents containing credentials or personal data into any external service; even locally, transcribe only what is needed and avoid keeping copies.
- OCR supports exact transcription; it does not replace reading the image for layout and context.
