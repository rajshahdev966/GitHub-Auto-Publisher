# Privacy Policy for GitHub Auto Publisher

*Last Updated: June 2026*

Your privacy is extremely important to us. This Privacy Policy details how **GitHub Auto Publisher** handles your data, credentials, and code.

## 1. Data Collection & Processing
* **No Third-Party Servers**: GitHub Auto Publisher does **not** collect, store, transmit, or sell your personal data, tokens, or source code to any external or third-party servers.
* **Local Operation**: All file monitoring, Git operations (adding, committing, pushing), and API calls are executed directly on your local machine.
* **Direct GitHub Communication**: The extension communicates directly with the official GitHub API (`https://api.github.com/`) and standard Git remote protocols. There are no middleman servers.

## 2. Authentication and Credentials
* **VS Code Native Authentication**: We utilize the official VS Code built-in GitHub Authentication provider. 
* **Secure Token Handling**: The extension requests access tokens on-demand from VS Code. We do not write your access tokens to disk, plain text configuration files, or database servers.

## 3. Extension Settings and Local State
* **Settings Storage**: Configuration settings, such as your selected sync folder path, target branch, and auto-sync debounce timer, are stored locally within VS Code's standard configuration (`settings.json`).
* **Git Configurations**: Local Git settings (like the repository remote URL and fallback author identity details) are written directly into your local `.git/config` file within the selected folder.

## 4. Updates and Policy Changes
This privacy policy may be updated occasionally to align with future extension updates. All updates will be kept completely local and open-source.
