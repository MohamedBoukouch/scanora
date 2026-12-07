# Scanora — System Architecture

## 1. Purpose

Scanora turns photos of paper documents into clean digital scans. The mobile application handles the user experience, while the Python backend performs image processing, text recognition and PDF operations.

## 2. High-level architecture

```text
┌─────────────────────────────┐
│       Flutter Mobile        │
│ Camera · Preview · Editing  │
│ Documents · Settings        │
└──────────────┬──────────────┘
               │ HTTP / JSON
               │ image upload
┌──────────────▼──────────────┐
│       Python / FastAPI      │
│ API routes · Validation     │
│ Workflow orchestration      │
└───────┬──────────┬──────────┘
        │          │
┌───────▼──────┐ ┌─▼───────────┐
│ Scan Engine  │ │ OCR Engine  │
│ OpenCV       │ │ PaddleOCR   │
└───────┬──────┘ └─┬───────────┘
        │          │
        └────┬─────┘
             │
      ┌──────▼─────────┐
      │ Document Engine│
      │ PDF generation │
      └──────┬─────────┘
             │
      ┌──────▼─────────┐
      │ Result / Files │
      │ Image · OCR · PDF
      └────────────────┘
```

## 3. Main components

### Flutter mobile app

Responsible for:
- Taking photos using the device camera.
- Showing document-detection and scan previews.
- Letting users adjust corners and choose filters.
- Sending images to the backend when server processing is enabled.
- Displaying OCR text and PDF results.
- Managing the user-facing document library.

### FastAPI backend

Responsible for:
- Exposing HTTP endpoints.
- Validating uploaded files and request parameters.
- Calling the correct processing engine.
- Returning consistent responses and useful errors.

FastAPI is the API layer; it is not the computer-vision algorithm itself.

### Scan Engine

Receives an image and attempts to locate the paper, correct its perspective, enhance its appearance and assess scan quality. See [scan_engine.md](scan_engine.md).

### OCR Engine

Receives a processed image and recognizes text, including its position and confidence. See [ocr.md](ocr.md).

### Document Engine

Creates PDF files from processed pages. It can later support merging, splitting, compression and searchable PDFs.

## 4. Typical scan workflow

1. The user captures a document in Flutter.
2. Flutter uploads the image to the scan endpoint.
3. FastAPI validates the image and calls the Scan Engine.
4. The Scan Engine returns the processed image and scan metadata.
5. The OCR Engine can recognize text from the processed image.
6. The Document Engine can create a PDF from the page image and OCR information.
7. The backend returns result references and metadata to Flutter.
8. Flutter displays the result and lets the user save or share it.

## 5. Suggested backend folder structure

```text
backend/
├── app/
│   ├── main.py
│   ├── api/
│   │   ├── scanner.py
│   │   ├── ocr.py
│   │   └── documents.py
│   ├── scan_engine/
│   ├── ocr_engine/
│   ├── document_engine/
│   └── utils/
├── tests/
├── storage/
├── requirements.txt
└── README.md
```

## 6. Important design decisions

- Keep scanning, OCR and PDF generation as separate modules.
- Keep API routes thin: processing logic belongs in the engines.
- Preserve the original image; create a separate processed image.
- Use clear input and output models so modules can be replaced independently.
- Limit upload size and validate file type and image dimensions.
- Do not commit real user scans, secrets or API keys to GitHub.

## 7. Processing location

The first version described here uses a Python backend reached through an API. This means images are uploaded to the backend for processing. It requires network connectivity and suitable server hosting.

Offline processing on the phone is a separate deployment goal and would require packaging compatible processing libraries and OCR models with the mobile application.
