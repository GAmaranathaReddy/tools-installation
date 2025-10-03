# Installing Spring Tool Suite 4 (STS)

This guide provides instructions for installing Spring Tool Suite 4 on various operating systems. STS 4 is available as a standalone Eclipse-based IDE or as an extension for Visual Studio Code.

---

### Option 1: Standalone IDE

This is the traditional, full-featured Integrated Development Environment.

#### Windows

1.  **Download STS:**
    *   Go to the [official Spring Tools website](https://spring.io/tools).
    *   Find the "Spring Tools 4 for Eclipse" section.
    *   Download the Windows `x86_64` version. It will be a `.jar` or self-extracting `.jar` file.

2.  **Install:**
    *   If you downloaded a self-extracting `.jar`, double-click it to extract the contents.
    *   If you have a plain `.jar`, you may need to run `java -jar <filename>.jar` from the command line.
    *   This will create a folder (e.g., `sts-4.x.x.RELEASE`). Move this folder to a permanent location, like `C:\Program Files` or your user directory.

3.  **Run:**
    *   Inside the extracted folder, find `SpringToolSuite4.exe` and double-click it to launch.
    *   You can create a shortcut to this executable on your Desktop or Start Menu.

#### macOS

1.  **Download STS:**
    *   Go to the [official Spring Tools website](https://spring.io/tools).
    *   Find the "Spring Tools 4 for Eclipse" section.
    *   Download the macOS version (either `x86_64` for Intel or `aarch64` for Apple Silicon). It will be a `.dmg` file.

2.  **Install:**
    *   Double-click the downloaded `.dmg` file to mount it.
    *   A new window will open. Drag the `SpringToolSuite4.app` icon into your `Applications` folder.

3.  **Run:**
    *   Open your `Applications` folder and double-click `SpringToolSuite4.app`.

#### Linux

1.  **Download STS:**
    *   Go to the [official Spring Tools website](https://spring.io/tools).
    *   Find the "Spring Tools 4 for Eclipse" section.
    *   Download the Linux `x86_64` version. It will be a `.tar.gz` file.

2.  **Install:**
    *   Open a terminal and navigate to your `Downloads` directory.
    *   Extract the archive:
        ```bash
        tar -xvf spring-tool-suite-4-*.tar.gz
        ```
    *   Move the extracted folder (e.g., `sts-4.x.x.RELEASE`) to a suitable location, like `/opt` or `~/apps`.
        ```bash
        sudo mv sts-4.*.RELEASE /opt/sts
        ```

3.  **Run:**
    *   Navigate to the installation directory and run the executable:
        ```bash
        /opt/sts/SpringToolSuite4
        ```
    *   You can create a `.desktop` file for easier access from your application launcher.

---

### Option 2: VS Code Extension

If you already use Visual Studio Code, you can install the Spring Tools extension.

1.  **Open VS Code.**
2.  **Go to the Extensions view** (`Ctrl+Shift+X` or `Cmd+Shift+X`).
3.  **Search for "Spring Boot Extension Pack"** published by VMware.
4.  **Click "Install"**. This pack includes all the necessary tools for Spring development in VS Code.
5.  You can now create and manage Spring Boot projects directly within VS Code.