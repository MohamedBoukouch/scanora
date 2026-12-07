# Computer Vision for Scanora

## 1. What is Computer Vision?

Computer Vision (CV) is the area of computing that helps software extract useful information from images.

In Scanora, CV is used to locate the paper, estimate its boundaries, correct its perspective and improve its visual appearance.

## 2. Main concepts

### Pixels and image dimensions

A digital image is a grid of pixels. Each pixel stores colour or intensity information. Width and height describe the number of pixels in each direction.

### Colour spaces

- **BGR/RGB:** colour channels used to represent an image.
- **Grayscale:** one intensity value per pixel; useful for edge detection.
- **HSV:** separates hue, saturation and value; sometimes useful for colour analysis.

OpenCV commonly loads colour images in BGR order.

### Noise and blur

Noise is unwanted variation in pixel values. Blur reduces sharp detail. Both can make document boundaries harder to detect.

## 3. Techniques used in the Scan Engine

| Technique | Purpose | Common OpenCV function |
|---|---|---|
| Grayscale conversion | Simplify image information | `cv2.cvtColor()` |
| Gaussian blur | Reduce small noise | `cv2.GaussianBlur()` |
| Edge detection | Find strong intensity changes | `cv2.Canny()` |
| Contour detection | Find connected boundaries | `cv2.findContours()` |
| Polygon approximation | Simplify a contour | `cv2.approxPolyDP()` |
| Perspective transform | Correct angled page geometry | `cv2.getPerspectiveTransform()` |
| Perspective warp | Generate the corrected view | `cv2.warpPerspective()` |
| Adaptive threshold | Create locally adjusted black/white output | `cv2.adaptiveThreshold()` |
| CLAHE | Improve local contrast | `cv2.createCLAHE()` |

## 4. How document detection works

A simple classical CV pipeline:

1. Convert the image to grayscale.
2. Blur it slightly to reduce noise.
3. Run Canny edge detection.
4. Find contours in the edge image.
5. Sort or score candidate contours.
6. Approximate each candidate as a polygon.
7. Look for a plausible four-sided shape.
8. Validate the corners before accepting it.

This approach works for many clear images but can fail with shadows, patterned backgrounds, curved pages, low contrast or partially hidden corners. It should be tested against varied images.

## 5. Perspective transformation

A document photographed at an angle may appear skewed. A perspective transform maps four source points to four destination points.

Conceptually:

```text
Source quadrilateral           Destination rectangle

   A -------- B                 A' -------- B'
    \          \                |            |
     \          \       ->      |            |
      D -------- C              D' -------- C'
```

The four source points must be consistently ordered. Incorrect point ordering can produce a rotated, crossed or distorted result.

## 6. Enhancement methods

- **Grayscale:** removes colour while retaining intensity detail.
- **Thresholding:** separates darker foreground from lighter background.
- **Adaptive thresholding:** calculates a threshold for local image regions; useful with uneven lighting.
- **Otsu thresholding:** estimates a global threshold from the image histogram.
- **CLAHE:** improves local contrast while limiting excessive amplification.
- **Denoising:** reduces unwanted variations.
- **Sharpening:** increases local edge contrast, but cannot reliably recover detail lost to severe blur.

Enhancement should be selectable and non-destructive. Always retain the original capture.

## 7. Evaluation

Test with:
- Flat, well-lit pages.
- Rotated and perspective-skewed pages.
- Shadows and uneven lighting.
- Low-light images.
- Busy or patterned backgrounds.
- Pages with low contrast.
- Partially occluded or curved pages.

Useful measurements include:
- Detection success rate.
- Corner-position error.
- Processing time.
- Image sharpness before and after processing.
- Human review of readability.

## 8. Learning resources

- OpenCV documentation: https://docs.opencv.org/
- OpenCV Python tutorials: https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html
- NumPy documentation: https://numpy.org/doc/

This document describes the techniques to learn and use; it does not imply that every technique is already implemented in Scanora.
