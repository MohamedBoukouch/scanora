# Scan Engine

## 1. What is the Scan Engine?

The Scan Engine is the part of Scanora that transforms an ordinary camera photo into a cleaner, flat document scan.

**Input:** an image captured by the camera.

**Output:** a processed document image plus information about detection and image quality.

It does not read or understand the words on the page. Text recognition is the responsibility of the OCR Engine.

## 2. Processing pipeline

```text
Captured image
      |
      v
1. Image loading and validation
      |
      v
2. Preprocessing
      |
      v
3. Document candidate detection
      |
      v
4. Four-corner detection and validation
      |
      v
5. Perspective correction
      |
      v
6. Image enhancement
      |
      v
7. Quality assessment
      |
      v
Processed image + metadata
```

If a document cannot be detected reliably, the engine should return a clear status rather than pretending that a valid scan was produced.

## 3. Modules

### 3.1 Image loading and validation

- Read the uploaded image.
- Check that it is a supported image and can be decoded.
- Check image dimensions and file size.
- Handle orientation metadata where applicable.
- Reject empty or corrupted input.

### 3.2 Preprocessing

Prepare the image for document detection.

Possible operations:
- Resize a working copy to a manageable resolution.
- Convert to grayscale.
- Apply Gaussian blur to reduce small noise.
- Preserve the original high-resolution image for final processing.

### 3.3 Document detection

Find possible paper boundaries.

A basic OpenCV approach:
1. Detect edges with Canny.
2. Find contours.
3. Approximate contours with polygons.
4. Consider quadrilaterals as document candidates.
5. Score candidates using area, shape and geometry.

The largest contour is not always the document. Candidate selection should consider more than area.

### 3.4 Corner detection and validation

A detected document candidate should have four ordered corners:

1. Top-left
2. Top-right
3. Bottom-right
4. Bottom-left

Validate that the points form a plausible convex quadrilateral and that the corners are not duplicated or outside the image.

If the corners are uncertain, return a low-confidence result and allow manual adjustment in the app.

### 3.5 Perspective correction

A photo taken at an angle makes a rectangular page look like a trapezoid. Perspective correction maps the four detected corners to a rectangular output.

OpenCV functions commonly used:
- `cv2.getPerspectiveTransform()`
- `cv2.warpPerspective()`

The output dimensions should be estimated from the side lengths while preserving a sensible aspect ratio.

### 3.6 Image enhancement

Create one or more visual styles:
- Original colour
- Grayscale
- Black and white
- Enhanced colour

Potential techniques:
- Contrast and brightness adjustment
- CLAHE
- Adaptive thresholding
- Otsu thresholding
- Denoising
- Sharpening

No single filter works best for every document. Keep the original and let the user compare styles.

### 3.7 Quality assessment

Estimate whether the processed scan is usable.

Possible checks:
- Blur or sharpness
- Brightness
- Contrast
- Detection confidence
- Whether all corners are inside the image
- Whether the corrected output has valid dimensions

Quality scores are estimates, not guarantees that the document is readable.

## 4. Input and output contract

Example input fields:

```json
{
  "image": "uploaded image file",
  "enhancement": "auto"
}
```

Example response (illustrative):

```json
{
  "success": true,
  "status": "processed",
  "processed_image": "/files/scans/scan_001.jpg",
  "width": 1600,
  "height": 2200,
  "detection": {
    "detected": true,
    "confidence": 0.94,
    "corners": [[120, 80], [1450, 100], [1430, 2100], [100, 2080]]
  },
  "quality": {
    "usable": true,
    "warnings": []
  }
}
```

In a real API, the image should be returned through a download URL or file response, not embedded as a local server path that the mobile app cannot access. The exact contract should be implemented with Pydantic schemas.

## 5. Important distinction: live detection vs final processing

These are two different tasks:

- **Live detection:** process lower-resolution camera frames to show a document outline and help the user position the camera.
- **Final processing:** process the full-resolution captured photo to produce the best scan.

For an initial version, implement final processing first. Add real-time detection after the basic pipeline is reliable.

## 6. Failure cases

Return meaningful statuses for:
- Invalid or unreadable image.
- No document detected.
- Ambiguous or invalid corners.
- Perspective correction failure.
- Output image too small.
- Scan quality too low.

Do not silently return the original photo as if it were successfully corrected.

## 7. Suggested implementation order

1. Load and validate an image.
2. Convert to grayscale and preprocess.
3. Detect edges and contours.
4. Find and validate four corners.
5. Apply perspective correction.
6. Add enhancement modes.
7. Add quality checks.
8. Expose the pipeline through a FastAPI endpoint.
9. Write tests using varied sample images.
