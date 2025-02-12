# Installing Calibre and Using the Automated Script

## Introduction
Calibre is a powerful and open-source eBook management software that allows users to organize, convert, and edit eBooks. This guide provides two ways to install Calibre:
1. **Manual Installation**: Installing Calibre using package managers.
2. **Automated Installation**: Using a Bash script to check for Calibre and install it if necessary.

---

## 1. Manual Installation

### Debian/Ubuntu-based Systems:
Run the following command to install Calibre:

```bash
sudo apt update && sudo apt install -y calibre
```

### Arch Linux / Manjaro:
For Arch-based distributions, use `pacman`:

```bash
sudo pacman -Syu --noconfirm calibre
```

### macOS:
For macOS users, install Calibre using Homebrew:

```bash
brew install --cask calibre
```

If Homebrew is not installed, you can install it by following the instructions at [Homebrew's official website](https://brew.sh/).

### Windows:
Download and install Calibre from the official site: [Calibre Downloads](https://calibre-ebook.com/download)

---

## 2. Automated Installation Script
Instead of manually installing Calibre, you can use the following Bash script to check for Calibre and install it automatically based on your OS.

### Installation Script:
Save the following script as `install-calibre.sh`:

```bash
#!/bin/bash

# Function to check if a command exists
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Check if Calibre is already installed
if command_exists calibre; then
    echo "Calibre is already installed: $(calibre --version)"
    exit 0
fi

echo "Calibre is not installed. Attempting to install it..."

# Detect the package manager and install Calibre
if [[ -f /etc/debian_version ]]; then
    # Debian-based (Ubuntu, Debian)
    sudo apt update && sudo apt install -y calibre
elif [[ -f /etc/arch-release ]]; then
    # Arch Linux
    sudo pacman -Syu --noconfirm calibre
elif [[ "$(uname)" == "Darwin" ]]; then
    # macOS
    if command_exists brew; then
        brew install --cask calibre
    else
        echo "Homebrew is not installed. Please install Homebrew first: https://brew.sh/"
        exit 1
    fi
else
    echo "Unsupported operating system. Please install Calibre manually: https://calibre-ebook.com/download"
    exit 1
fi

# Verify if the installation was successful
if command_exists calibre; then
    echo "Calibre successfully installed: $(calibre --version)"
else
    echo "Calibre installation failed. Please try installing it manually."
    exit 1
fi
```

### Running the Script
To execute the script, follow these steps:

1. Make the script executable:
   ```bash
   chmod +x install-calibre.sh
   ```

2. Run the script:
   ```bash
   ./install-calibre.sh
   ```

The script will check if Calibre is installed and install it using the appropriate package manager.

---

## Conclusion
This guide provides both a manual and an automated way to install Calibre on Linux and macOS. The automated script ensures that installation is handled efficiently, reducing the need for manual intervention.
