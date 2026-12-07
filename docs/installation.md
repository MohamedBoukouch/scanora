# Installation and Development Setup

This guide prepares a local development environment for Scanora. The exact commands may need small adjustments for your operating system and selected package versions.

## 1. Prerequisites

Install:

- Flutter SDK and Dart.
- Android Studio or another supported Android toolchain.
- Python 3.10 or a version supported by the selected OCR release.
- Git.
- A code editor such as VS Code.

Check the installations:

```bash
flutter doctor
flutter --version
python --version
git --version
```

## 2. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/scanora-document-scanner.git
cd scanora
```

Replace `YOUR_USERNAME` with your GitHub username and adjust the repository URL if necessary.

## 3. Set up the Flutter app

If the Flutter project has already been created:

```bash
cd mobile
flutter pub get
flutter run
```

If it has not yet been created, from the repository root:

```bash
flutter create --org com.scanora --project-name scanora mobile
```

Then enter the mobile directory and run `flutter pub get`.

## 4. Set up the Python backend

From the repository root:

```bash
cd backend
python -m venv .venv
```

Activate the environment.

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies after creating `requirements.txt`:

```bash
pip install -r requirements.txt
```

A starter requirements file may contain:

```text
fastapi
uvicorn[standard]
python-multipart
opencv-python
numpy
pillow
pydantic
pytest
```

Add PaddleOCR and PDF libraries when their integration steps are reached. OCR packages can have additional runtime and platform requirements; follow their official installation instructions and pin tested versions.

## 5. Start the API

From the `backend` directory, after `app/main.py` exposes a FastAPI object named `app`:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Open the interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

## 6. Connect Flutter to the backend

The address depends on where Flutter is running:

- Android emulator: commonly `http://10.0.2.2:8000`
- iOS simulator: commonly `http://127.0.0.1:8000`
- Physical phone: use the development computer's reachable LAN IP and ensure both devices can communicate.

Do not hardcode a development address as the production API URL. Use environment-specific configuration.

## 7. Run tests

Backend:

```bash
pytest
```

Flutter:

```bash
cd mobile
flutter test
flutter analyze
```

## 8. Important security notes

- Do not commit `.env` files, passwords, API keys or signing keys.
- Do not commit private scans or personal documents.
- Validate uploaded file types, sizes and image dimensions.
- Use HTTPS and authentication before exposing a hosted API to real users.
- Configure temporary-file cleanup and access controls for stored scans.

## 9. Troubleshooting

### `flutter` command not found

Check that the Flutter SDK `bin` directory is included in your system PATH.

### Python package installation fails

Confirm that the virtual environment is active and that your Python version is compatible with the package versions.

### Flutter cannot reach the API

Check the API host and port, emulator networking, firewall settings and device connectivity. `localhost` inside an Android emulator refers to the emulator itself, not your computer.

### OpenCV cannot read an image

Check the file path, image format and whether the file is corrupted. Confirm that the image decoder supports the format.
