# Installing Visual Studio Code

This guide provides instructions for installing Visual Studio Code (VS Code) on various operating systems.

## Windows

1.  **Download VS Code:**
    *   Go to the [official VS Code website](https://code.visualstudio.com/download).
    *   Download the "System Installer" for 64-bit Windows.

2.  **Run the Installer:**
    *   Double-click the downloaded `.exe` file.
    *   Follow the on-screen instructions. It is recommended to keep the default settings, which include adding VS Code to the system's `PATH`.

3.  **Verify the Installation:**
    *   Open a new Command Prompt or PowerShell window.
    *   Run the following command:
        ```bash
        code --version
        ```
    *   This should open VS Code or print the version number.

## macOS

1.  **Download VS Code:**
    *   Go to the [official VS Code website](https://code.visualstudio.com/download).
    *   Download the "Universal" build for macOS.

2.  **Install:**
    *   Unzip the downloaded file.
    *   Drag the `Visual Studio Code.app` file to your `Applications` folder.

3.  **Add to PATH (Optional but Recommended):**
    *   Open VS Code.
    *   Open the Command Palette (`Cmd+Shift+P`).
    *   Type `shell command` and select "Shell Command: Install 'code' command in PATH".

4.  **Verify the Installation:**
    *   Open a new Terminal window.
    *   Run the following command:
        ```bash
        code --version
        ```

## Linux

### Debian, Ubuntu, and derivatives

1.  **Download and Install:**
    *   The easiest way is to use the `.deb` package.
    *   Download the 64-bit `.deb` package from the [VS Code website](https://code.visualstudio.com/download).
    *   Install it using the command line:
        ```bash
        sudo apt install ./<file>.deb
        ```
        (Replace `<file>.deb` with the actual filename).
    *   This will also install the necessary repository to get automatic updates.

### Fedora, CentOS, and RHEL

1.  **Download and Install:**
    *   Download the 64-bit `.rpm` package from the [VS Code website](https://code.visualstudio.com/download).
    *   Install it using the command line:
        ```bash
        sudo dnf install ./<file>.rpm
        ```
        (Replace `<file>.rpm` with the actual filename).
    *   This will also install the necessary repository for updates.

### Snap (for most distributions)

1.  **Install via Snap:**
    *   If you have Snap installed, you can install VS Code with a single command:
        ```bash
        sudo snap install --classic code
        ```

### Verify the Installation

*   Open a new terminal window and run:
    ```bash
    code --version
    ```