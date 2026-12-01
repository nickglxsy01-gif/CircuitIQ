# CircuitIQ – AI-Powered ESP32 Circuit Analysis & Intelligent Diagnostics

**CircuitIQ** is an AI-powered web platform designed to simplify electronics development, ESP32 prototyping, circuit analysis, and hardware troubleshooting. It brings circuit image analysis, embedded code debugging, and hardware diagnostics together in one place.

## 🚀 Project Overview

Working with electronic circuits can be challenging, especially when identifying incorrect wiring, debugging code, configuring GPIO pins, and troubleshooting hardware problems.

CircuitIQ aims to solve these challenges through an integrated platform that helps users analyze circuit images, detect potential code and connection issues, communicate with ESP32 hardware, and receive understandable troubleshooting suggestions.

## ✨ Key Features

### 1. AI Circuit Photo Checker
- Upload circuit images for analysis.
- Identify visible electronic components.
- Analyze potential wiring and connection mistakes.
- Provide suggestions for correcting detected issues.

### 2. Intelligent Code Analyzer
- Analyze ESP32 embedded code.
- Identify syntax and potential logical errors.
- Detect GPIO configuration mismatches.
- Explain errors and suggest improvements.
- Generate corrected code suggestions.

### 3. ESP32 Hardware Connectivity
- Connect ESP32 through USB serial communication.
- Communicate with the board using the Web Serial API.
- Receive serial output and firmware diagnostic responses.
- Display connection and diagnostic status.

### 4. Circuit Diagnostics
- Compare expected circuit behaviour with available diagnostic results.
- Help investigate possible wiring, GPIO, and communication problems.
- Support voltage and current diagnostics when compatible measurement hardware is connected.

### 5. Troubleshooting Assistance
- Explain detected issues in simple language.
- Suggest possible causes of circuit failures.
- Recommend corrective actions.
- Help users understand the relationship between code and hardware.

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| AI Integration | AI-based image and code analysis |
| Hardware | ESP32 Development Board |
| Embedded Programming | C/C++, Arduino Framework |
| Communication | USB Serial, Web Serial API |
| Compilation | Arduino CLI, ESP32 Arduino Core |
| Data Exchange | JSON |
| Development Tools | Visual Studio Code, PowerShell |
| Version Control | Git, GitHub |

*Adjust this list to match the technologies and dependencies actually present in the final source code.*

## 🔌 Hardware Requirements

- ESP32 development board
- USB data cable
- Breadboard
- Jumper wires
- LEDs and resistors
- Sensors and other compatible electronic components
- Suitable external voltage/current measurement hardware for electrical measurements

## 💻 Software Requirements

- Windows, Linux, or macOS
- Modern browser with Web Serial API support for browser-based serial connectivity
- Python (for backend services)
- Node.js and npm (for frontend development)
- Arduino CLI or Arduino IDE
- ESP32 Arduino board package

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/CircuitIQ.git
```

### 2. Navigate to the Project Folder

```bash
cd CircuitIQ
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Install Backend Dependencies

If the project includes a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

### 5. Start the Application

Use the startup commands defined in the project's configuration. For example:

```bash
npm run dev
```

Start the backend separately using the project's configured FastAPI entry point.

> **Note:** Exact commands and environment variables depend on the final repository structure. Check the project configuration and setup instructions before running.

## 📖 How to Use

1. Open the CircuitIQ web application.
2. Upload a circuit image to analyze its visible connections.
3. Open the Code Analyzer and submit your ESP32 code.
4. Review detected errors and suggested corrections.
5. Connect the ESP32 board using a USB data cable.
6. Select the serial port and establish communication.
7. Run supported firmware diagnostics.
8. Review available results and troubleshooting recommendations.

## 🎯 Problem We Solve

Traditional electronics development often requires separate tools for circuit inspection, code debugging, hardware communication, and troubleshooting.

CircuitIQ aims to bring these activities into one platform, reducing manual effort and helping students and developers understand and resolve electronics development problems.

## 🔮 Future Scope

- Support for Arduino, Raspberry Pi Pico, and other microcontrollers.
- Advanced component recognition and wiring verification.
- Real-time voltage and current monitoring.
- Sensor and communication protocol diagnostics.
- Circuit simulation and automatic diagram generation.
- Advanced AI-powered hardware fault detection.
- Improved expected-versus-actual circuit behaviour analysis.

## 👥 Target Audience

- Engineering students
- Electronics beginners
- IoT developers
- Embedded systems programmers
- Hardware prototyping enthusiasts
- Researchers and makers

## 🌟 Project Impact

CircuitIQ aims to make electronics development more accessible by combining AI-assisted analysis, embedded programming support, and hardware diagnostics. It can help users learn faster, troubleshoot more effectively, and develop ESP32-based prototypes with greater confidence.

## 🏷️ Project Information

- **Project Name:** CircuitIQ
- **Project Type:** AI + IoT + Embedded Systems + Web Development
- **Primary Hardware:** ESP32
- **Application Type:** Web-Based Platform
- **Purpose:** Intelligent Circuit Analysis and Hardware Troubleshooting

## 📄 License

This project is developed for educational, prototyping, and hackathon purposes. Add a suitable open-source license, such as MIT, if you intend to distribute the project under those terms.
