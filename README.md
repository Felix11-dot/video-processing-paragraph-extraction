   # Video Processing and Paragraph Extraction

Two classical image-processing pipelines built with **Python, OpenCV and NumPy** (no deep learning):

- **Task A:** turns raw clips into publish-ready videos: night detection and brightening, face blurring, picture-in-picture overlay, watermarking and an end screen.
- **Task B:** extracts paragraphs from scanned research papers in reading order using **histogram projection**, skipping tables and figures.

Built as a **group project** for *CSC2014 Digital Image Processing* at Sunway University.

---

## Task A: Video processing

Each of the four input videos goes through five sequential steps:

| # | Step | How it works |
|---|---|---|
| 1 | **Day/night detection and brightening** | Samples 15 evenly spaced frames, converts them to grayscale and averages the pixel intensity. Below a threshold of 100 (out of 255) the clip is "nighttime" and every frame gets +60 via the saturating `cv2.add()`, which clips at 255 instead of wrapping around. One decision per clip avoids brightness flicker. |
| 2 | **Face blurring** | Haar cascade face detection (`cv2.CascadeClassifier`) on every frame, then a 51×51 Gaussian blur pasted back over each detected face. |
| 3 | **Picture-in-picture overlay** | Resizes `talking.mp4` to 25% of the main video's width and places it top-left with a thin black border. |
| 4 | **Watermarking** | The watermark images are black except for the text, so adding them with `cv2.add()` brightens only the text pixels, with no alpha blending needed. The two watermarks alternate every 3 seconds. |
| 5 | **End screen** | Resizes every frame of `endscreen.mp4` to the main video's resolution and appends it. |

### Results

Brightness measured on the four sample videos used in the assignment:

| Video | Average brightness | Detected | Brightened |
|---|---|---|---|
| alley.mp4 | 106.52 | Daytime | No |
| office.mp4 | 134.61 | Daytime | No |
| traffic.mp4 | 74.38 | Nighttime | Yes |
| singapore.mp4 | 97.65 | Nighttime | Yes |

Exact values can vary slightly with your OpenCV version.

---

## Task B: Paragraph extraction

Input: 8 scanned paper pages with single, double or triple column layouts. Output: each paragraph saved as its own image, in reading order.

**Method**
1. Convert to grayscale and apply **Otsu thresholding**, so text becomes white (255) on black (0).
2. **Split the page into horizontal sections.** A blank gap of at least 30 px across the full width marks a layout change, for example a full-width table above two-column text.
3. **Vertical projection** (column-wise pixel sums) finds the empty gaps between columns.
4. **Horizontal projection** within each column gives one band per line of text. A gap noticeably larger than the median line gap (2.2×) starts a new paragraph.
5. Two filters remove non-text blocks:
   - **Table filter:** a row with a long unbroken run of ink means a ruled table border, so the block is skipped.
   - **Figure filter:** a block that is one solid band (no blank rows splitting it into separate lines) *and* is 25%+ ink is treated as a photo and skipped. Requiring both conditions avoids discarding short paragraphs.

**Paragraphs extracted per page:** 6, 8, 7, 7, 4, 8, 7, 7 for `001.png` to `008.png`.

---

## Getting started

### Requirements

Python 3.7+ and:

```bash
pip install opencv-python numpy
```

### Add the input data

The course videos and scanned papers aren't included in this repository. Place your own files like this:

```
TaskA/
├── TaskA_VideoProcessing.py
└── assets/
    ├── face_detector.xml         (included)
    ├── watermark1.png            (included)
    ├── watermark2.png            (included)
    ├── talking.mp4               <- add: overlay clip
    ├── endscreen.mp4             <- add: end-screen clip
    └── Recorded Videos (4)/      <- add: alley.mp4, office.mp4, traffic.mp4, singapore.mp4
TaskB/
├── TaskB_ParagraphExtraction.py
└── assets/
    └── Converted Paper (8)/      <- add: 001.png ... 008.png
```

You can use any videos or page scans; just update the file names near the top of each script.

### Run

Run each script from inside its own folder, so the relative `assets` paths resolve:

```bash
cd TaskA
python TaskA_VideoProcessing.py
```

Processed videos are saved to `TaskA/output_videos/` as `.avi` files. Processing runs silently for a few minutes per video.

```bash
cd TaskB
python TaskB_ParagraphExtraction.py
```

Paragraph images are saved to `TaskB/output_paragraphs/<paper>/`.

---

## Credits

- Group project for CSC2014 Digital Image Processing, Sunway University.
- `face_detector.xml` is OpenCV's frontal-face Haar cascade (Rainer Lienhart), distributed under the Intel License Agreement for OpenCV; the license text remains at the top of the file.

## Limitations

- Brightening uses a fixed threshold and a constant boost, not per-scene adaptation.
- Haar cascades can miss non-frontal or small faces and can produce false positives.
- Paragraph detection relies on clean whitespace, so heavily skewed scans or unusual layouts may need tuned thresholds (the constants at the top of `TaskB_ParagraphExtraction.py`).
