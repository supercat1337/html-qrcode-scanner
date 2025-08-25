# HTML QR Code Scanner

A lightweight, pure JavaScript QR code scanner that works with image files and clipboard paste. No external dependencies required - just a single HTML file!

![QR Code Scanner](https://img.shields.io/badge/QR-Scanner-green) ![Pure JavaScript](https://img.shields.io/badge/Pure-JavaScript-yellow) ![Lightweight](https://img.shields.io/badge/Lightweight-6KB-blue)

## 🌟 Live Demo

Try it out here: [https://supercat1337.github.io/html-qrcode-scanner/](https://supercat1337.github.io/html-qrcode-scanner/)

## ✨ Features

-   **Multiple Input Methods**:
    -   Drag & drop image files
    -   Click to select file
    -   Paste from clipboard (Ctrl+V)
-   **Smart QR Detection**: Automatically crops and displays only the QR code area
-   **Visual Feedback**: Shows detection boundaries with corner markers
-   **Copy & Clear**: Easy copy to clipboard and clear results functionality
-   **Responsive Design**: Works on desktop and mobile devices
-   **Zero Dependencies**: Pure JavaScript with jsQR library included

## 🚀 Quick Start

1. **Clone the repository**:

    ```bash
    git clone https://github.com/supercat1337/html-qrcode-scanner.git
    ```

2. **Open in browser**:
   Simply open `index.html` in your web browser or use a local server.

3. **Start scanning**:
    - Drag an image with QR code onto the drop area
    - Click to select an image file
    - Or paste an image from clipboard (Ctrl+V)

## 🛠️ How It Works

The scanner uses the excellent [jsQR](https://github.com/cozmo/jsQR) library to detect and decode QR codes from images. The process:

1. **Image Loading**: Images are loaded via FileReader API
2. **QR Detection**: jsQR analyzes the image data to find QR codes
3. **Smart Cropping**: Only the detected QR code area is displayed
4. **Visual Feedback**: Green boundary and red corner markers show detection area
5. **Text Extraction**: Decoded text is displayed in the results area

## 🎯 Usage Examples

-   Scan QR codes from screenshots
-   Read contact information from vCards
-   Open URLs encoded in QR codes
-   Copy Wi-Fi credentials from QR codes
-   Extract text from any QR code image

## 📋 Browser Support

| Browser         | Support         |
| --------------- | --------------- |
| Chrome          | ✅ Full support |
| Firefox         | ✅ Full support |
| Safari          | ✅ Full support |
| Edge            | ✅ Full support |
| Mobile Browsers | ✅ Full support |

## 🔧 Technical Details

-   **Library**: jsQR (6KB minified)
-   **Image Formats**: JPEG, PNG, GIF, BMP
-   **QR Standards**: All standard QR code versions
-   **Performance**: Fast client-side processing

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ **Star this repo if you found it useful!** ⭐

Made with ❤️ by [supercat1337](https://github.com/supercat1337)
