# 📸 Screenshot to Text - Microsoft Edge Extension

A lightweight Microsoft Edge extension that converts
selected screenshot areas into editable text using OCR.

The extension displays extracted text in a floating
popup without opening a new browser tab.

## ✨ Features

- Select a rectangular screenshot area
- Extract English text using OCR
- Floating popup on the same webpage
- Edit extracted text
- Copy text to clipboard
- Download extracted text as TXT
- Offline OCR processing
- No account or API key required

## 🛠️ Technologies

- HTML5
- CSS3
- JavaScript
- Microsoft Edge Extension API
- Manifest V3
- Tesseract.js
- WebAssembly

## 🚀 Installation

1. Download the repository as a ZIP file.
2. Extract the ZIP file.
3. Open Microsoft Edge.
4. Navigate to edge://extensions
5. Enable Developer mode.
6. Click Load unpacked.
7. Select the extracted folder containing manifest.json.
8. Pin the extension to your toolbar.

## 📖 How to Use

1. Open a webpage containing text.
2. Click the extension icon.
3. Drag your mouse to select the desired area.
4. Release the mouse button.
5. The extracted text appears in a floating popup.
6. Edit, copy, or download the text.

## 🔒 Privacy

- Screenshot processing happens locally.
- No screenshots are uploaded to an OCR server.
- Screenshots are temporarily held in browser memory.
- No automatic OCR history is maintained.
- Text files are saved only when requested.

## 🌐 Supported Languages

Currently supported:
- English

## ⚠️ Limitations

- Only the visible webpage area can be captured.
- Some restricted browser pages are unsupported.
- Recognition accuracy depends on image quality.
- Simultaneous screenshot captures may not be reliable.

## 📦 Version

Version 1.0.0

## 📌 Future Improvements

- Bangla OCR support
- Multiple language selection
- Keyboard shortcuts
- Improved OCR accuracy
- More popup customization

## 🙏 Acknowledgments

This project uses Tesseract.js and its OCR dependencies.

Please retain the licenses and notices required by
the included third-party libraries and language models.

## 🤖 AI Development Assistant

Microsoft Copilot (Microsoft)

Assisted with extension development and code generation.
Helped integrate Tesseract.js OCR.
Assisted with the floating popup interface.
Provided technical guidance.

Microsoft Copilot was used as an AI development assistant. This project is not officially affiliated with or endorsed by Microsoft.
