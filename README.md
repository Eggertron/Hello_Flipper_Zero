[![Build Flipper Zero App](https://github.com/Eggertron/Hello_Flipper_Zero/actions/workflows/build.yaml/badge.svg)](https://github.com/Eggertron/Hello_Flipper_Zero/actions/workflows/build.yaml)

# Flipper Zero: Hello World App

A minimalist external application (FAP) example for the **Flipper Zero**. This project displays a basic "Hello, World!" message on the device's monochrome screen and safely handles user exit via the Back button.

It is structured to compile out-of-the-box locally using `ufbt` or automatically via the integrated GitHub Actions workflow matrix.

---

## 📂 Project Structure

```text
├── .github/
│   └── workflows/
│       └── build.yml       # Multi-channel CI build matrix workflow
├── hello_world.c           # Main application logic & canvas rendering
├── application.fam         # Application manifest metadata for the compiler
└── README.md               # Setup, compilation, and flashing instructions
```

---

## 🛠️ Local Development Setup

To compile and launch this application on your device from your local machine, you need **Python**, **Git**, and the **Micro Flipper Build Tool (uFBT)**.

### 1. Install Prerequisites
Make sure your Python environment is up to date, then install the uFBT package manager:
```bash
pip install --upgrade ufbt
```

### 2. Connect Your Device
1. Connect your Flipper Zero to your computer using a data-compatible USB-C cable.
2. **Crucial:** Close the `qFlipper` desktop application completely to prevent serial port lock conflicts.

### 3. Compile and Run
Navigate to the root folder of this repository in your terminal and execute:
```bash
ufbt launch
```
*This command automatically initializes the required SDK, compiles your code into a `.fap` binary, uploads it over the serial connection, and launches it live on your Flipper screen.*

---

## 🤖 Automated CI Build Pipeline

This repository uses **GitHub Actions** to guarantee firmware compatibility. On every code push or pull request to the `main` branch, the build matrix initiates independent parallel runner jobs to target all standard firmware SDK channels:

* `release` (Stable API target)
* `rc` (Release Candidate preview target)
* `dev` (Latest development bleeding-edge API target)

### Downloading Build Artifacts
1. Navigate to the **Actions** tab of this GitHub repository.
2. Select the most recent successful workflow execution run.
3. Scroll down to the **Artifacts** section at the bottom of the summary page.
4. Download the specific `.fap` zip target that matches your Flipper Zero's running firmware flavor (e.g., `hello-world-fap-release`).

---

## 💾 Manual Installation (Deployment)

If you downloaded the pre-compiled `.fap` application package from the GitHub Actions artifacts, deploy it to your device using these steps:

1. Extract the downloaded `hello-world-fap-<channel>.zip` archive.
2. Locate the compiled `hello_world.fap` file inside.
3. Launch the **qFlipper** desktop app or access the official web interface client.
4. Open the internal qFlipper File Manager and navigate to: **`SD Card/apps/Examples/`**
5. Drag and drop the `hello_world.fap` file directly into that directory.
6. Disconnect your Flipper Zero safely. On the physical device, navigate to **Applications** -> **Examples** -> **Hello World** to execute it!
7. 
