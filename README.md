# Maestro Mobile Automation Testing Demo

A simple mobile automation testing project using **Maestro** to demonstrate end-to-end testing on the Wikipedia Android application.

## 🚀 About

This project showcases how to automate a basic user journey in a native Android application using Maestro.

The automated scenario covers:

* Launch the application
* Skip onboarding screens
* Navigate to the Search page
* Search for **"Indonesia"**
* Verify the search result is displayed
* Open the selected article

This project is intended as a learning reference and portfolio demonstrating mobile UI automation with Maestro.

---

## 🛠 Tech Stack

* Maestro
* Android Emulator / Physical Android Device
* Android Debug Bridge (ADB)

---

## 📁 Project Structure

```text
.
├── Wikipedia Test.yaml
└── README.md
```

---

## 📋 Test Scenario

| Step | Action                       |
| ---- | ---------------------------- |
| 1    | Launch Wikipedia app         |
| 2    | Skip onboarding screens      |
| 3    | Open Search                  |
| 4    | Enter keyword "Indonesia"    |
| 5    | Verify search result appears |
| 6    | Open the article             |

---

## ▶️ Prerequisites

Before running the test, make sure you have:

* Maestro installed
* Android Studio
* Android Emulator or physical Android device
* ADB available in your PATH
* Wikipedia Android application installed

Verify your device:

```bash
adb devices
```

Verify Maestro installation:

```bash
maestro --version
```

---

## ▶️ Run Test

Execute the flow with:

```bash
maestro test "Wikipedia Test.yaml"
```

Or run every flow inside a folder:

```bash
maestro test .
```

---

## 📄 Sample Flow

```yaml
appId: org.wikipedia
---
- launchApp:
    clearState: true
- tapOn: "Forward"
- tapOn: "Forward"
- tapOn: "Forward"
- tapOn: "Skip"
- tapOn:
    id: "navigation_bar_item_content_container"
    index: 2
- tapOn:
    text: "Search Wikipedia"
    index: 1
- inputText: "Indonesia"
- assertVisible: "Country in Southeast Asia and Oceania"
- tapOn: "Country in Southeast Asia and Oceania"
```

---

## ✅ Expected Result

The automation should successfully:

* Launch the application
* Complete the onboarding process
* Search for **Indonesia**
* Display the expected search result
* Open the corresponding Wikipedia article

---

## 🎯 Purpose

This repository demonstrates:

* Mobile UI automation using Maestro
* End-to-end user flow testing
* Element interaction
* Text assertion
* Mobile application navigation

It serves as a simple reference for QA Engineers who are getting started with Maestro mobile automation.

---

## 👨‍💻 Author

**Muhamad Suryana**

QA Engineer | Manual & Automation Testing

🌐 Portfolio: https://www.msuryana.site
💼 GitHub: https://github.com/suryana-code
