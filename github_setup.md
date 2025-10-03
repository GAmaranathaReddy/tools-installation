# Setting Up Git and GitHub

This guide covers installing Git, configuring it, and connecting to your GitHub account.

---

## 1. Installing Git

First, you need to install Git on your system.

### Windows

1.  **Download Git:**
    *   Go to the [official Git website](https://git-scm.com/download/win).
    *   The download for the latest 64-bit version should start automatically.

2.  **Run the Installer:**
    *   Double-click the downloaded `.exe` file.
    *   Follow the on-screen instructions. For most users, the default settings are fine. Ensure that "Git from the command line and also from 3rd-party software" is selected to make Git available in Command Prompt and PowerShell.

3.  **Verify the Installation:**
    *   Open a new Command Prompt or PowerShell and run:
        ```bash
        git --version
        ```

### macOS

1.  **Using Homebrew (Recommended):**
    *   If you have Homebrew, install Git via the terminal:
        ```bash
        brew install git
        ```
    *   If you don't have Homebrew, installing the Xcode Command Line Tools will also install Git. Open Terminal and run:
        ```bash
        xcode-select --install
        ```

2.  **Verify the Installation:**
    *   Open a new Terminal and run:
        ```bash
        git --version
        ```

### Linux

#### Debian, Ubuntu, and derivatives
```bash
sudo apt update
sudo apt install git
```

#### Fedora, CentOS, and RHEL
```bash
sudo dnf install git
```

#### Verify the Installation
```bash
git --version
```

---

## 2. Configuring Git

After installing Git, you must configure your identity. This information is used in every commit you make.

Open a terminal or command prompt and run the following commands, replacing the placeholder text with your information:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

## 3. Connecting to GitHub with SSH (Recommended)

Using SSH is more secure and convenient than using HTTPS with a password or token.

### Step 1: Check for Existing SSH Keys

First, check if you already have an SSH key.

```bash
ls -al ~/.ssh
```

If you see files named `id_rsa.pub`, `id_ed25519.pub`, or `id_ecdsa.pub`, you already have a key and can skip to Step 3.

### Step 2: Generate a New SSH Key

If you don't have a key, generate one. The Ed25519 algorithm is recommended.

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```

*   When prompted to "Enter a file in which to save the key," press Enter to accept the default location.
*   You will be asked to enter a passphrase. This is an optional but highly recommended security step.

### Step 3: Add Your SSH Key to the ssh-agent

Ensure the ssh-agent is running and add your key.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
(If you used a different key name, replace `id_ed25519` accordingly).

### Step 4: Add the SSH Key to Your GitHub Account

1.  **Copy the public key** to your clipboard.
    *   **macOS:**
        ```bash
        pbcopy < ~/.ssh/id_ed25519.pub
        ```
    *   **Linux (requires xclip):**
        ```bash
        sudo apt install xclip # or sudo dnf install xclip
        xclip -sel clip < ~/.ssh/id_ed25519.pub
        ```
    *   **Windows:**
        ```bash
        cat ~/.ssh/id_ed25519.pub | clip
        ```
    *   Alternatively, you can open the `.pub` file in a text editor and copy its contents manually.

2.  **Go to GitHub:**
    *   Log in to your GitHub account.
    *   Click your profile picture in the top-right corner and go to **Settings**.
    *   In the left sidebar, click **SSH and GPG keys**.
    *   Click **New SSH key**.
    *   Give it a descriptive **Title** (e.g., "My Work Laptop").
    *   Paste the copied key into the **Key** field.
    *   Click **Add SSH key**.

### Step 5: Test the Connection

Verify that your connection is successful.

```bash
ssh -T git@github.com
```

You may see a warning about the authenticity of the host. Type `yes` to continue. If successful, you will see a message like:
`Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.`