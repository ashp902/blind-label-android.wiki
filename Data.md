# Overview

Our dataset is built specifically for food package text recognition, with the goal of enabling blind and low-vision users to access ingredient lists, nutrition facts, allergen warnings, expiry dates, and instructions through our application.

This dataset supports training our custom CNN + LSTM + CTC OCR model, which is designed from scratch and not adapted from any existing OCR system.

Dataset Summary

<img width="545" height="338" alt="image" src="https://github.com/user-attachments/assets/5f175f77-bffc-4dec-bbb8-f2ea896ddbff" />

This dataset enables robust text recognition across varied labeling styles found in grocery products.


# Types of Images Collected

We capture two images per product:

1. Front Image

Contains:

* Product name
* Branding
* High-level nutrition claims (e.g., “Protein 12g”)
* Large, prominent text

2. Back Image

Contains:

* Ingredient list
* Nutrition facts table
* Allergen warnings
* Expiry / Best Before date
* Usage and storage instructions

# Image Collection Conditions

To train a model that works in real-world grocery store environments, images were collected under diverse scenarios:

<img width="642" height="319" alt="image" src="https://github.com/user-attachments/assets/0380f95b-c0e2-4c53-a051-fe5702a527cf" />

These variations ensure robustness against typical scanning challenges.

# 4. Dataset Annotations

All label regions were manually annotated using our custom annotation workflow.

Each annotated record includes:
* Bounding box coordinates for text areas
* Ground truth text string
* Character-level segmentation for OCR training
* Metadata: lighting, rotation angle, glare presence, font size category

Annotation Tools Used:
* LabelImg for bounding boxes
* Custom script for sequence labeling
* Google Sheets for quality verification

# 5. Character Set
* our OCR model recognizes:
* Uppercase letters: A–Z
* Lowercase letters: a–z
* Digits: 0–9
* Symbols: : , . / ( ) - % * +
* Whitespace

6. Sample Dataset Images

Below are representative examples from our dataset (add images using GitHub drag-and-drop):

Figure A – Front panel (brand text + claims)

Figure B – Back panel (ingredients + nutrition facts)

Figure C – Curved surface bottle label

Figure D – High-glare packaging example

Figure E – Nutrition table (fine print text)


Dataset: https://drive.google.com/drive/folders/1SUb4OSoroUY5VE3v8Snm4gft_gY1-1FT?usp=sharing
Google Drive folder includes a README describing:
* Image sources
* Annotation format
* Labeling conventions
* Directory structure