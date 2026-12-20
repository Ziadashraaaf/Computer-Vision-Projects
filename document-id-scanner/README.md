# 📄 Document & ID Scanner

Turn a phone photo of a document or ID card into a clean, straightened scan, then read its text with OCR (English + Arabic). Runs entirely in Google Colab, so nothing needs to be installed on your computer.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/document-id-scanner/blob/main/Document_ID_Scanner.ipynb)

## Features
- Automatic edge detection and perspective correction
- Image cleanup: color, grayscale, or black-and-white scan look
- Export as JPG and PDF
- OCR with [EasyOCR](https://github.com/JaidedAI/EasyOCR) (English + Arabic by default)
- Field extraction: dates, emails, phone numbers, long ID numbers, passport MRZ lines
- Egyptian 14-digit National ID decoding (birth date, governorate, gender)
- One-click ZIP download of all results

## Quick start
1. Click the **Open in Colab** badge above.
2. Run all cells (Runtime ▸ Run all). A GPU makes OCR faster but isn't required.
3. Upload a photo when prompted and download the results at the end.

## Settings
Edit the settings cell in the notebook:

| Setting | Default | Description |
|---|---|---|
| `LANGS` | `["en", "ar"]` | OCR languages (any EasyOCR language code) |
| `MODE` | `"color"` | `"color"`, `"gray"` or `"bw"` |

## Tips for better results
- Use a plain, dark background and even lighting.
- Keep the whole document in frame and avoid heavy shadows.
- Always verify extracted numbers and dates manually, because OCR is not perfect.

## Privacy
ID documents are sensitive. Colab runs on a temporary Google VM, so disconnect and delete the runtime when you finish. **Never commit real ID photos or scan outputs to this repository** (the included `.gitignore` helps prevent this).

## Run locally (optional)
```bash
pip install -r requirements.txt
jupyter notebook Document_ID_Scanner.ipynb
```
The notebook uses `google.colab` for uploads and downloads, so local use needs small changes to those cells.

## License
MIT, see [LICENSE](LICENSE).
