# Tamil OCR Scanner — Android source project

An Android starter application for offline OCR in Tamil, Sinhala and English. It supports image selection, camera preview capture, editable OCR output, copy, TXT export and DOCX export.

## 1. Add the three offline OCR language models

The trained-data models are not included in this ZIP because they are large binary files. Download the official Tesseract `tessdata_fast` models:

- Tamil: https://github.com/tesseract-ocr/tessdata_fast/raw/main/tam.traineddata
- Sinhala: https://github.com/tesseract-ocr/tessdata_fast/raw/main/sin.traineddata
- English: https://github.com/tesseract-ocr/tessdata_fast/raw/main/eng.traineddata

Put the files in this exact folder (create folders if missing):

`app/src/main/assets/tessdata/`

The final folder must contain:
- `tam.traineddata`
- `sin.traineddata`
- `eng.traineddata`

Do not put these files in `java/`. The source ZIP already includes the empty `assets/tessdata` directory.

## 2. Build on a computer with Android Studio

Requirements: Android Studio, JDK 17, Android SDK 35. Open the project folder, allow Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## 3. Build without Android Studio (GitHub Actions)

The ZIP includes `.github/workflows/build-apk.yml`.
1. Create a GitHub account and a new repository.
2. Upload the extracted project files to the repository, including the three `.traineddata` files in `app/src/main/assets/tessdata/`.
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** and choose **Run workflow**, or push to `main`.
5. When the workflow finishes, open its run and download the `TamilOCRScanner-debug-apk` artifact.
6. Extract the artifact ZIP on your Android phone and install `app-debug.apk`. Android may ask you to allow installs from that browser/file manager.

## 4. Use the app

1. Launch Tamil OCR Scanner.
2. Select an image from the gallery or take a camera preview photo.
3. Select Tamil, Sinhala, English, or a combined language mode.
4. Tap Extract text (offline).
5. Edit, copy, save TXT, or save DOCX.

## Notes
- OCR itself runs locally; the app does not request internet permission.
- Internet is needed for initial dependency/model downloads and cloud build only.
- Recognition accuracy depends on focus, lighting, orientation, print quality and language model. Handwriting may be less accurate.
- The camera action uses Android's preview capture contract, which may produce a reduced-resolution image. For best results, choose a full-resolution photo from Gallery.
- This source has not been compiled or tested on a physical Android device in this environment. Build and test the APK before relying on it.
