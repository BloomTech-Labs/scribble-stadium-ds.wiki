TODO: Contribution Guide

# Getting data into the right format for Tesseract to process

Refer to the Tesseract GitHub repo: https://github.com/tesseract-ocr/tesstrain

### Provide ground truth

- Place ground truth consisting of line images and transcriptions in the folder `data/MODEL_NAME-ground-truth`. This list of files will be split into training and evaluation data, the ratio is defined by the `RATIO_TRAIN` variable.
- Images must be TIFF and have the extension `.tif` or PNG and have the extension `.png`, `.bin.png` or `.nrm.png`.
- Transcriptions must be single-line plain text and have the same name as the line image but with the image extension replaced by `.gt.txt`.
- The repository contains a ZIP archive with sample ground truth, see [ocrd-testset.zip](https://github.com/tesseract-ocr/tesstrain/blob/main/ocrd-testset.zip). Extract it to `./data/foo-ground-truth` and run make training.

NOTE: If you want to generate line images for transcription from a full page, see tips in [issue 7](https://github.com/tesseract-ocr/tesstrain/issues/7) and in particular [@shreeshrii's shell script](https://github.com/tesseract-ocr/tesstrain/issues/7#issuecomment-419714852).

# Transcription edge cases and creating `.gt.txt` files

- `.gt.txt` files should only contain characters as they appear in the corresponding image (one line/row only).
- `.gt.txt` files should match the image file character for character, including backwards letters and misspelled words where possible.

# File upload guidelines and edge cases

### What are the limitations of the Tesseract and how do we ensure the best possible outcome when processing image files?

- Sideways/perpendicular text cannot be processed by the OCR - Automatic rejection
![90](https://user-images.githubusercontent.com/79892558/155460927-8d856ddf-0d3c-44e5-8b0d-101afde69146.jpg)

- Watermarks will interfere with the OCR - Automatic rejection
![Image from iOS (15)](https://user-images.githubusercontent.com/79892558/155460756-5939ffa9-54e2-4fb7-87fa-9e1a7f81c9a0.jpg)