# photo-extractor
KYC Photo crop

**Open the tool:** https://manabjg.github.io/photo-extractor/

Extracts the customer's photograph from scanned customer-application-form PDFs:

- fixes upside-down and sideways scans
- skips photos printed on ID documents (voter ID, certificates, etc.)
- when the same photo is pasted on page 1 and on pages 2–3, keeps the clearest copy
- saves one JPG per PDF (named after the PDF) plus `photo_extraction_report.csv` with flags for anything worth a manual check

## Privacy

Everything runs inside your browser. PDFs are read and processed on your own computer and are **never uploaded** — this site only delivers the tool. The same `index.html` also works fully offline: download it and double-click it.

**Never commit PDFs, photos or reports to this repository** — it is public. `.gitignore` blocks the common file types as a safety net.

## Requirements

A recent Chrome or Edge. Saving directly into a folder needs Chrome/Edge 86+; other browsers get a ZIP download instead.

## Built with

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0)
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT)
- [YuNet face detector](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) (MIT)
- [SFace face recognizer](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface) (Apache-2.0), weights stored as 8-bit for size
