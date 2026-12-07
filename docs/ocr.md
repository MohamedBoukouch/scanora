# OCR Engine

## 1. What is OCR?

OCR means **Optical Character Recognition**. It converts text visible in an image into machine-readable text.

The Scan Engine improves the page image. The OCR Engine reads the text on that page.

Example:

```text
Input image:
A photograph of a page containing:
"University Certificate"

OCR output:
{
  "text": "University Certificate",
  "language": "en"
}
```

## 2. OCR workflow

```text
Processed document image
          |
          v
Text detection
          |
          v
Text recognition
          |
          v
Text and bounding boxes
          |
          v
Reading order and normalization
          |
          v
Structured OCR result
```

### Text detection

Finds regions that appear to contain text and estimates their positions.

### Text recognition

Reads the characters inside each detected region and converts them into words.

### Layout and reading order

Groups recognized text into lines or blocks and estimates the order in which it should be read. Complex layouts, columns and tables may require additional processing.

### Confidence

OCR systems may return confidence values. These indicate model confidence, not guaranteed correctness.

## 3. OCR technology

Initial candidate: **PaddleOCR**.

Why evaluate it:
- Provides pretrained detection and recognition models.
- Supports multiple languages.
- Can be integrated into a Python backend.
- Returns text and location information.

Alternatives:
- Tesseract: open-source OCR engine.
- Google ML Kit Text Recognition: mobile-focused on-device option.

Before choosing a production model, test the exact languages and scripts required by Scanora, especially Arabic, French and mixed Arabic/French documents.

## 4. Example structured result

Illustrative response:

```json
{
  "success": true,
  "language": "en",
  "full_text": "University Certificate",
  "blocks": [
    {
      "text": "University Certificate",
      "confidence": 0.98,
      "bounding_box": [[120, 90], [900, 90], [900, 160], [120, 160]]
    }
  ]
}
```

A real implementation should also consider page number, line grouping, reading order and language/script metadata.

## 5. OCR and translation are different

- OCR extracts the text that appears in the image.
- Translation changes recognized text from one language into another.

Keep translation as a separate service. This makes it possible to correct OCR text before translating it.

## 6. Important challenges

- Arabic right-to-left text.
- Mixed Arabic, French and English.
- Diacritics and punctuation.
- Low-resolution or blurry scans.
- Tables, columns and forms.
- Stamps, handwriting and signatures.

Handwriting recognition is a separate and more difficult capability; ordinary printed-text OCR should be implemented first.

## 7. Testing

Build a small test set containing documents in each target language. Compare OCR output with manually verified text.

Useful metrics:
- **CER:** Character Error Rate.
- **WER:** Word Error Rate.
- Processing time.
- Detection and recognition success by language.

## 8. Useful resources

- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- Tesseract: https://github.com/tesseract-ocr/tesseract
- Google ML Kit: https://developers.google.com/ml-kit/vision/text-recognition

The selected OCR provider should remain behind a small interface so it can be replaced without rewriting the rest of Scanora.
