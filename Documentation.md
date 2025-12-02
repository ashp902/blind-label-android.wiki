## Section 1 – Execution Instructions

This section explains how to download, unzip, open, build, and run the Android application from the instructor’s Canvas environment.

### Screenshot 1.1 Files Uploaded to Canvas

Instruction:
Download the ZIP file submitted to Canvas (Project 2 → Results).
The screenshot must show your zip file inside Canvas.

FIGURE 1.1: (Insert your screenshot here)

### Screenshot 1.2 – Unzipped “temp” Directory

Instruction:
Unzip the file into a folder named temp, then show the directory structure.
This proves that the app builds from the submitted zip.

FIGURE 1.2: (Insert screenshot of temp folder)

### Screenshot 1.3 – Android Studio Opened with Project

Instruction:
Open Android Studio → “Open Project” → select the temp directory.

FIGURE 1.3: (Insert screenshot of Android Studio with your project open)

### Screenshot 1.4 – Running the Application

Instruction:
Run the project using:

Pixel 6 emulator OR

Your real device (USB debugging enabled)

If additional steps are required (permissions, settings, login), document them.

FIGURE 1.4: (Insert screenshot of app running)

***

## Section 2 – Code Description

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
