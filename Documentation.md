# Section 1 – Execution Instructions

This section explains how to download, unzip, open, build, and run the Android application from the instructor’s Canvas environment.

### Screenshot 1.1 Files Uploaded to Canvas

Instruction:
Download the ZIP file submitted to Canvas (Project 2 → Results).
The screenshot must show your zip file inside Canvas.

<img width="704" height="69" alt="image" src="https://github.com/user-attachments/assets/5e0e59ba-7015-4543-bb63-a5575b250572" />


### Screenshot 1.2 – Unzipped “temp” Directory

Instruction:
Unzip the file into a folder named temp, then show the directory structure.
This proves that the app builds from the submitted zip.
<img width="717" height="359" alt="image" src="https://github.com/user-attachments/assets/8c14872c-1e67-4bcd-8da8-89d4437f3806" />

### Screenshot 1.3 – Android Studio Opened with Project

Instruction:
Open Android Studio → “Open Project” → select the temp directory.

<img width="3420" height="2224" alt="IMG_8042" src="https://github.com/user-attachments/assets/5908164e-13d5-4533-824f-1fb888e2d485" />

### Screenshot 1.4 – Running the Application

Instruction:
Run the project using:

Your real device (USB debugging enabled)

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/a694f76f-38e2-401a-858b-cfb8ec05daf4" />

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/7ac115dd-3bc8-4e78-b179-db25d7a77f7b" />

Results: 
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/6232912e-16fb-430c-9457-bdad47f75873" />

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/3c68297c-189f-46ea-9635-59e232182e85" />
***

# Section 2 – Code Description

Below is an overview of your project structure.
<img width="487" height="432" alt="image" src="https://github.com/user-attachments/assets/29445b3a-e05e-4c79-a77c-5ccdcc7f3282" />

app/src/main/java/com/example/blindlabel/ (Kotlin/Java source code)

All of the application logic lives in this package.
The exact filenames in your repo may vary, but the roles are as follows:

**MainActivity.kt**

* Launch screen of the app.
* Contains the main UI where the user can start a new scan.
* Handles navigation to the camera screen and settings (if any).

**CameraActivity.kt or CameraFragment.kt**

* Uses CameraX (or Camera API) to show a live camera preview.
* Captures an image of the food label when the user taps the “Scan” button.
* Sends the captured bitmap to the OCR/TFLite model for inference.

**OcrInterpreter.kt / OcrProcessor.kt**

* Loads the TensorFlow Lite model from app/src/main/ml/.
* Preprocesses the image (resize, normalize).
* Runs inference using the custom CNN–BiLSTM–CTC model.
* Returns the decoded text string (ingredients, nutrition table, etc.).

**ResultActivity.kt / ResultFragment.kt**

* Displays the extracted text and nutrition information.
* Shows large-font, high-contrast text for low-vision users.
* Triggers Text-to-Speech (TTS) to read out the results.

**AllergenChecker.kt / NutritionParser.kt / LabelParser.kt (if present)**

* Parses the raw OCR text into structured fields (ingredients, allergens, calories, etc.).
* Checks the parsed ingredients against the user’s allergy profile and generates warnings.

**PreferencesManager.kt / SettingsActivity.kt (if present)**

* Stores and retrieves user settings such as:
* Which sections to read (ingredients, nutrition, expiry).
* Speech rate and volume.
* Saved allergen profile.

**app/src/main/ml/ (Machine Learning Models)**

This folder contains the TensorFlow Lite model and any related files.

model.tflite

* Quantized TFLite version of our custom OCR network.
* Runs entirely on-device to detect and recognize food label text.
* Used by OcrInterpreter / OcrProcessor to generate predictions.
* Contains the character set or class labels used by the model.

4 app/src/main/res/ (Resources)

Standard Android resource folders:

layout/

*  XML layout files for each screen in the app:
*  activity_main.xml – main menu / home screen layout.
*  activity_camera.xml – camera preview + capture button.
*  activity_result.xml – text display + TTS controls.

values/

*  colors.xml, themes.xml, strings.xml for app styling and strings.

drawable/

*  App icon, logos, and any custom icons used in the UI.

**AndroidManifest.xml**

*  Declares application package: com.example.blindlabel.
*  Registers activities (e.g., MainActivity, CameraActivity).

Requests permissions:
*  CAMERA – for capturing images.
*  RECORD_AUDIO (if using voice input).
*  Sets MainActivity as the launcher activity.

**Gradle & Build Files**

*  build.gradle.kts (Module: app)

Declares dependencies:

*  CameraX
*  TensorFlow Lite
*  AndroidX libraries
*  Material Components
*  Enables view binding / compose if used.
*  settings.gradle.kts / root build.gradle.kts
*  Top-level Gradle configuration.
*  proguard-rules.pro
*  Rules for code shrinking / obfuscation when building a release APK.

# Section 3 – Testing

This section demonstrates the application running on an Android device/emulator.
Each screenshot corresponds to a required step in the grading rubric.

### Section 3.1 – Starting the Application
This screenshot must show:
The installed app icon on the device/emulator
AND
The initial launch screen after opening the app

### Section 3.2 – Use Step 1 (Camera + OCR Flow)
This section documents the core workflow:
1. Open app
1. Start scanning
1. Capture image
1. processing
1. Display or speak extracted results

screenshot 3.2a = screen shot of active image in your application

screenshot 3.2b = screen shot showing the results of application running on this image(s)

# Section 4 – Comments

* Camera preview and capture work correctly
* OCR model loads successfully and runs on-device
* Extracted text is displayed in a readable, large-font format
* Text-to-Speech (TTS) reads out ingredients, allergens, and nutrition data
* Fine-tuned Gemini/Qwen model responds to user questions when connected to the internet
* Basic navigation between screens is stable

The following issues are known and may be improved in future iterations:

* Highly curved surfaces may distort text and lower model confidence
* Glare/reflections sometimes lead to partial OCR detection
* Very small font sizes (<5pt) may be missed even with preprocessing
* Fine-tuned model requires an internet connection for enhanced Q&A features

Features Not Fully Implemented:
* Camera overlay bounding box currently static
* Allergen profile storage not persistent across sessions

Troubleshooting Notes:
* If the model fails to load, ensure the .tflite file is placed under: app/src/main/ml/ or app/src/main/assets/
* If CameraX crashes, verify permissions: android.permission.CAMERA
* If TTS is silent, check device audio and Google Text-to-Speech engine settings
* If Gemini/Qwen fails to respond, verify internet connection

This app has been tested on Pixel 6 Emulator (API 33) and Realme X2 Pro physical device.
OCR accuracy improves significantly when the label occupies 60–80% of the frame.
All core features required by the project rubric are implemented and functional.

# Section 5 – YouTube URL
