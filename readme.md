# 🛡️ ChronoBreaker: Zero-Click Mobile Exploitation Framework

**ChronoBreaker** is a Python-based toolkit designed to automate the orchestration, delivery, and post-exploitation activities of cutting-edge, zero-click attacks against mobile devices (primarily Android, but extensible).

It bridges the gap between low-level C/hardware exploits and high-level Python automation, allowing users to manage complex attack chains efficiently.

## 🚀 Features
*   **Vector Agnostic:** Supports different attack paths (Network, Physical/Kernel, Ambient).
*   **Automated Payload Delivery:** Uses Python's `requests` library for network-based pushing and `subprocess` for calling compiled native exploits.
*   **Post-Exploitation Recon:** Built-in modules for command execution (ADB/Shell).
*   **High Configurability:** All attack parameters (IPs, vectors, payload paths) are easily configurable.

## ⚙️ Prerequisites (Host Machine Requirements)
To run ChronoBreaker successfully, you must have the following installed on your attacking machine:
1.  **Python 3.8+**
2.  **Required Python Libraries:** Install via `pip install -r requirements.txt`
3.  **Native Tools (Crucial):**
    *   **ADB (Android Debug Bridge):** For Android targets.
    *   **Compiled Drivers/Binaries:** For kernel or hardware-level exploits (e.g., `./exploit_driver`).
    *   **Specialized SDKs:** Depending on the target (e.g., Bluetooth stack analyzers).

## 🛠️ Installation & Setup

1.  **Clone/Download:** Obtain the ChronoBreaker repository.
2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
