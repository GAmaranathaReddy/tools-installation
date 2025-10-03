# Installing Java (OpenJDK)

This guide provides instructions for installing Java (OpenJDK) on various operating systems.

## Windows

1.  **Download OpenJDK:**
    *   Go to the [Adoptium OpenJDK website](https://adoptium.net/).
    *   Choose the latest LTS (Long-Term Support) version for Windows x64.
    *   Download the `.msi` installer.

2.  **Run the Installer:**
    *   Double-click the downloaded `.msi` file to run the installer.
    *   Follow the on-screen instructions. The installer will automatically set the `JAVA_HOME` environment variable and add Java to your system's `PATH`.

3.  **Verify the Installation:**
    *   Open a new Command Prompt or PowerShell window.
    *   Run the following command to check the Java version:
        ```bash
        java -version
        ```
    *   You should see the installed OpenJDK version.

## macOS

1.  **Using Homebrew (Recommended):**
    *   If you don't have Homebrew installed, open Terminal and run:
        ```bash
        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
        ```
    *   Install OpenJDK using Homebrew:
        ```bash
        brew install openjdk
        ```

2.  **Manual Installation:**
    *   Download the `.pkg` installer from the [Adoptium OpenJDK website](https://adoptium.net/).
    *   Double-click the downloaded file and follow the installation instructions.

3.  **Verify the Installation:**
    *   Open a new Terminal window.
    *   Run the following command:
        ```bash
        java -version
        ```

## Linux

### Debian, Ubuntu, and derivatives

1.  **Update Package Index:**
    ```bash
    sudo apt update
    ```

2.  **Install OpenJDK:**
    *   To install the default OpenJDK version (usually the latest LTS):
        ```bash
        sudo apt install default-jdk
        ```
    *   To install a specific version (e.g., OpenJDK 17):
        ```bash
        sudo apt install openjdk-17-jdk
        ```

3.  **Verify the Installation:**
    ```bash
    java -version
    ```

### Fedora, CentOS, and RHEL

1.  **Update Package Index:**
    ```bash
    sudo dnf check-update
    ```

2.  **Install OpenJDK:**
    *   To install the latest OpenJDK version:
        ```bash
        sudo dnf install java-latest-openjdk
        ```
    *   To install a specific version (e.g., OpenJDK 17):
        ```bash
        sudo dnf install java-17-openjdk
        ```

3.  **Verify the Installation:**
    ```bash
    java -version
    ```