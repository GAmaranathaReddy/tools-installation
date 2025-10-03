# Installing Python

This guide provides instructions for installing Python on various operating systems.

## Windows

1.  **Download Python:**
    *   Go to the [official Python website](https://www.python.org/downloads/windows/).
    *   Click on the "Latest Python 3 Release" button.
    *   On the release page, scroll down to the "Files" section and download the "Windows installer (64-bit)".

2.  **Run the Installer:**
    *   Double-click the downloaded `.exe` file.
    *   **Important:** Check the box that says "Add Python to PATH".
    *   Click "Install Now" and follow the on-screen instructions.

3.  **Verify the Installation:**
    *   Open a new Command Prompt or PowerShell window.
    *   Run the following commands to check the Python and pip versions:
        ```bash
        python --version
        pip --version
        ```

## macOS

1.  **Using Homebrew (Recommended):**
    *   If you don't have Homebrew installed, open Terminal and run:
        ```bash
        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
        ```
    *   Install Python using Homebrew:
        ```bash
        brew install python
        ```

2.  **Using the Official Installer:**
    *   Download the macOS installer from the [Python website](https://www.python.org/downloads/macos/).
    *   Run the downloaded `.pkg` file and follow the installation wizard.

3.  **Verify the Installation:**
    *   Open a new Terminal window.
    *   Run the following commands:
        ```bash
        python3 --version
        pip3 --version
        ```

## Linux

Most Linux distributions come with Python pre-installed. You can check the version using `python3 --version`. If it's not installed or you need a different version, follow the instructions for your distribution.

### Debian, Ubuntu, and derivatives

1.  **Update Package Index:**
    ```bash
    sudo apt update
    ```

2.  **Install Python:**
    ```bash
    sudo apt install python3 python3-pip
    ```

3.  **Verify the Installation:**
    ```bash
    python3 --version
    pip3 --version
    ```

### Fedora, CentOS, and RHEL

1.  **Update Package Index:**
    ```bash
    sudo dnf check-update
    ```

2.  **Install Python:**
    ```bash
    sudo dnf install python3
    ```

3.  **Verify the Installation:**
    ```bash
    python3 --version
    pip3 --version
    ```