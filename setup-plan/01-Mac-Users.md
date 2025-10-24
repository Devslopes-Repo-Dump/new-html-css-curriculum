# Setup Instructions for MacOS users

Hey Devslopes Student!

Welcome to the first step in the Devslopes Web Academy, where you will set up your computer for this exciting learning journey. Please ensure that you complete each installation in the specified order.

These instructions have been tested on various types of machines, but there may be instances where things don't work exactly as expected. Make sure to carefully read the descriptive terminal messages and, if needed, repeat the previous step. If the issue persists, take a screenshot of the terminal or the software error message and provide it to Devslopes mentors for assistance.

Note: Remember to press "enter" after copying and pasting the command into the terminal to run it.

## Table of contents

Here is a list of software you should have installed and configured before you begin the program to optimize your learning experience with Devslopes:

- [Homebrew](#homebrew)
  - [Instructions to install Homebrew](#instructions-to-install-homebrew)
  - [Test your Homebrew installation](#test-your-homebrew-installation)
- [Google Chrome Browser](#google-chrome-browser)
  - [Instructions to install Google Chrome Browser with Homebrew](#instructions-to-install-google-chrome-browser-with-homebrew)
- [Discord](#discord)
  - [Instructions to install Discord with Homebrew](#instructions-to-install-discord-with-homebrew)
- [Zoom](#zoom)
  - [Instructions to install Zoom with Homebrew](#instructions-to-install-zoom-with-homebrew)
- [Loom](#loom)
  - [Instructions to install Loom with Homebrew](#instructions-to-install-loom-with-homebrew)
- [VSCode IDE](#vscode-ide)
  - [Instructions to install VSCode IDE with Homebrew](#instructions-to-install-vscode-ide-with-homebrew)
  - [Instructions to set the tab default size to 2 spaces](#instructions-to-set-the-tab-default-size-to-2-spaces)
  - [Instructions to install the Prettier extension in VSCode](#instructions-to-install-the-prettier-extension-in-vscode)
  - [Instructions to make Prettier your default code formatting tool](#instructions-to-make-prettier-your-default-code-formatting-tool)
  - [Instructions for automatically formatting code when saving a file](#instructions-for-automatically-formatting-code-when-saving-a-file)
  - [Instructions to install the "Indent-rainbow" extension in VSCode](#instructions-to-install-the-indent-rainbow-extension-in-vscode)
  - [Instructions to install the "Auto close tag" extension in VSCode](#instructions-to-install-the-auto-close-tag-extension-in-vscode)
  - [Instructions to install the "Auto rename tag" extension in VSCode](#instructions-to-install-the-auto-rename-tag-extension-in-vscode)
- [Z Shell (ZSH)](#z-shell-zsh)
  - [Instructions to check your current default shell](#instructions-to-check-your-current-default-shell)
  - [Instructions to install Z Shell (ZSH)](#instructions-to-install-z-shell-zsh)
  - [Test your Z Shell (ZSH) installation](#test-your-z-shell-zsh-installation)
- [Node Version Manager (NVM)](#node-version-manager-nvm)
  - [Instructions to install Node Version Manager (NVM)](#instructions-to-install-node-version-manager-nvm)
  - [Test your Node Version Manager Installation](#test-your-node-version-manager-installation)
- [Node.js](#nodejs)
  - [Instructions to install Node.js with NVM](#instructions-to-install-nodejs-with-nvm)
  - [Test your Node.js installation](#test-your-nodejs-installation)
- [Node Package Manager (NPM)](#node-package-manager-npm)
  - [Test your NPM installation](#test-your-npm-installation)
- [GIT](#git)
  - [Instructions to configure GIT](#instructions-to-configure-git)
  - [Instructions to update GIT to the latest version](#instructions-to-update-git-to-the-latest-version)
    - [Test your GIT installation](#test-your-git-installation)
  - [Instructions to set the SSH key for GITHUB](#instructions-to-set-the-ssh-key-for-github)
    - [Test your SSH connection to Github](#test-your-ssh-connection-to-github)

## Homebrew

Homebrew is a package manager for macOS that allows users to easily install, update, and manage software packages and dependencies from the command line. It provides a simple and efficient way to install tools, libraries, and applications that are not included in the default macOS installation. With Homebrew, users can quickly set up their development environment by effortlessly installing and managing a wide range of software packages, making it a valuable tool for developers and power users on macOS. It simplifies the process of installing and updating software, ensuring that users have access to the latest versions and can easily manage their dependencies.

### Instructions to install Homebrew

1. Launch the MacOS Terminal application.
2. Run the command

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

3. Follow the terminal instruction to complete the installation.

### Test your Homebrew installation

Run the command `brew doctor` to check the status of Homebrew. Wait for the "Your system is ready to brew" message.

[Back to TOP](#table-of-contents)

---

## Google Chrome Browser

For beginners, the Google Chrome Browser is the optimal option as it offers the most comprehensive Web Developer experience. While other Webkit engine browsers like Brave or Opera will suffice, we highly recommend starting with Google Chrome to grasp the foundational concepts. Once proficient, you can explore other browsers and determine which suits you best.

### Instructions to install Google Chrome Browser with Homebrew

1. Launch the MacOS Terminal application.
2. Run the command `brew update` to update homebrew.
3. Run the command `brew install --cask google-chrome` to install the Google Chrome Browser.
4. Once the installation is complete launch Google Chrome by searching for it in the Launchpad.
5. Upon launching Chrome, you will be prompted to open the App. Click "Open".
6. Upon launching Chrome, you will be prompted to sign in with your Google account. You can choose to skip this step if you prefer.
7. Congratulations! You have successfully installed Google Chrome. Enjoy browsing the web with one of the most popular and feature-rich browsers available.
8. (Optional) Pin the app to the doc for quick access.

[Back to TOP](#table-of-contents)

---

## Discord

Discord is a popular communication platform designed for creating communities and fostering real-time interaction among users. It offers features like text chat, voice chat, and video chat, allowing individuals or groups to communicate with each other seamlessly. The Devslopes Web Academy community is using that messenger to communicate, schedule meetups and events, track student progress, and ensure the community stays informed about all the latest updates and changes in the frequently updated curriculum.

### Instructions to install Discord with Homebrew

1. Launch the MacOS Terminal application.
2. Run the command `brew update` to update homebrew.
3. Run the command `brew install --cask discord` to install Discord.
4. If prompted, enter the user password in the Terminal.
5. Once the installation is complete launch Discord by searching for it in the Launchpad.
6. Sign in with your login and password or click on the "Register" link to sign up.

[Back to TOP](#table-of-contents)

---

## Zoom

Zoom is a widely-used video conferencing platform that enables users to remotely connect and collaborate. With its user-friendly interface and comprehensive set of features, Zoom has become a preferred solution for businesses, schools, and individuals globally. Students are able to attend daily meetings, engage in webinars, and facilitate virtual events using functionalities such as screen sharing, text-based chat, and voice calls with Devslopes Web Academy mentors.

### Instructions to install Zoom with Homebrew

1. Launch the MacOS Terminal application.
2. Run the command `brew update` to update homebrew.
3. Run the command `brew install --cask zoom` to install Zoom.
4. If prompted, enter the user password in the Terminal.
5. Once the installation is complete launch Zoom by searching for it in the Launchpad.
6. Click the "Open" button if prompted to confirm the launch of the application.
7. Click on the "Sign Up" or "Sign In" button in the popup window that appears after the installation process.
8. Follow the prompts to complete the sign-up process.

[Back to TOP](#table-of-contents)

---

## Loom

Loom is a video messaging and screen recording platform that allows users to easily create and share videos. With Loom, students can quickly capture their screen, record their webcam, or create a combination of both to effectively communicate ideas, share tutorials, provide feedback or demonstrate the issue they struggle on for the Discord all-question posts.

### Instructions to install Loom with Homebrew

1. Launch the MacOS Terminal application.
2. Run the command `brew update` to update homebrew.
3. Run the command `brew install --cask loom` to install Loom.
4. If prompted, enter the user password in the Terminal.
5. Once the installation is complete launch Loom by searching for it in the Launchpad.
6. Click the "Open" button if prompted to confirm the launch of the application.
7. The Loom icon will appear on the right side of the top panel in MacOS. Click on the icon and sign in or create an account to start using Loom.
8. Follow the prompts to complete the sign-in or sign-up process.

[Back to TOP](#table-of-contents)

---

## VSCode IDE

VSCode, short for Visual Studio Code, is a popular Integrated Development Environment (IDE) developed by Microsoft. It has quickly become one of the top choices among developers and is particularly well-suited for web development using languages such as HTML, CSS, and JavaScript. Moreover, it is available for free, making it an accessible option for programmers.

### Instructions to install VSCode IDE with Homebrew

1. Launch the MacOS Terminal application.
2. Run the command `brew update` to update homebrew.
3. Run the command `brew install --cask visual-studio-code` to install the VSCode IDE.
4. Once the installation is complete launch VSCode by searching for it in the Launchpad.
5. Upon launching VSCode, you will be prompted to open the app. Click "Open".
6. (Optional) Pin the app to the doc for quick access.

### Instructions to set the tab default size to 2 spaces

1. Launch the VSCode application.
2. Press `Shift + Command + P` to open the Command Palette.
3. Enter "Settings" in the search field that appears after the caret symbol (>)
4. Select the option "Preferences: Open Settings (UI)" from the list of suggestions.
5. Enter "tab size" in the search field and set "2" in the "Editor: Tab Size" setting field.

### Instructions to install the Prettier extension in VSCode

1. Launch the VSCode application.
2. Open the "Extensions" sidebar by pressing `Shift + Command + X`.
3. Search for the "Prettier" extension, which should have over 35 million installations.
4. Click on the "Install" button to install the extension.

### Instructions to make Prettier your default code formatting tool

1. Launch the VSCode application.
2. Create a new folder and open it using the "Explorer -> Open Folder" option.
3. You will be prompted to trust the current location. Press "Trust the author".
4. Create three files: index.html, styles.css, and scripts.js.
5. For each file (active tab), follow these instructions:
6. Press `Shift + Command + P` to open the Command Palette.
7. Enter "format" in the search field that appears after the caret symbol (>)
8. Select the option "Format Document" from the list of suggestions.
9. Click on "Configure" when prompted.
10. In the dropdown menu, choose "Prettier" for formatting the document.

### Instructions for automatically formatting code when saving a file

1. Launch the VSCode application.
2. Press `Shift + Command + P` to open the Command Palette.
3. Enter "settings" in the search field that appears after the caret symbol (>)
4. Select the option "Preferences: Open Settings (UI)" from the list of suggestions.
5. In the Settings tab, type "format on save" in the search bar.
6. Enable the checkbox for "Editor: Format On Save" to automatically format your code when you save the file.
7. Close the Settings tab.

### Instructions to install the "Indent-rainbow" extension in VSCode

1. Launch the VSCode application.
2. Open the "Extensions" sidebar by pressing `Shift + Command + X`.
3. Search for the "indent-rainbow" extension, which has over 5 million installations.
4. Click on the "Install" button to install the extension.

### Instructions to install the "Auto close tag" extension in VSCode

1. Launch the VSCode application.
2. Open the "Extensions" sidebar (press `Shift + Command + X`).
3. Search for the "auto close tag" extension, which should have over 10 million installations.
4. Proceed to install the extension by clicking on the "Install" button.

### Instructions to install the "Auto rename tag" extension in VSCode

1. Launch the VSCode application.
2. Open the "Extensions" sidebar (press `Shift + Command + X`).
3. Search for the "auto rename tag" extension, which should have over 15 million installations.
4. Proceed to install the extension by clicking on the "Install" button.

[Back to TOP](#table-of-contents)

---

## Z Shell (ZSH)

ZSH, short for Z Shell, is an alternative shell to the widely used Bash shell in Unix-based operating systems. It offers a more powerful and customizable command-line experience with additional features such as advanced tab completion, spelling correction, plugin support, and extensive prompt customization options. ZSH also provides improved performance with optimizations and enhancements over the traditional Bash shell. With its user-friendly interface and extensive configurability, ZSH has become a popular choice among developers and power users for enhancing productivity and efficiency in the command-line environment.

### Instructions to check your current default shell

1. Launch the MacOS Terminal application.
2. Run the command `echo $SHELL` to check the path to default system shell.

> **Important** If the terminal output says **'/bin/zsh'** or **'/usr/local/bin/zsh'** SKIP the "Instructions to install Z Shell" step.

### Instructions to install Z Shell (ZSH)

1. Launch the MacOS Terminal application.
2. Run the command `brew install zsh` to install the latest Z Shell.
3. Follow the terminal instructions to complete the installation.
4. Run the command `echo /usr/local/bin/zsh | sudo tee -a /etc/shells`.
5. Run the command `chsh -s /usr/local/bin/zsh` to set zsh as a default shell.
6. Restart the terminal app.
7. Repeat the [Instructions to check your current default shell](#instructions-to-check-your-current-default-shell)

### Test your Z Shell (ZSH) installation

Run the command `zsh --version` to check the installed version of Z Shell (ZSH).

[Back to TOP](#table-of-contents)

---

## Node Version Manager (NVM)

Node Version Manager (NVM) is a tool that allows developers to easily install, manage, and switch between multiple versions of Node.js on a single machine. It provides a command-line interface to install Node.js versions from the official Node.js distribution, as well as other sources, and enables developers to quickly switch between different versions to ensure compatibility with their projects or to test their code against different Node.js versions. NVM simplifies the process of managing Node.js versions, making it easier for developers to work with different versions of Node.js and ensuring their projects are running on the appropriate runtime environment.

### Instructions to install Node Version Manager (NVM)

1. Launch the MacOS Terminal application.
2. Run the commands in the order:

```sh
cd ~
```

```sh
brew uninstall --force node
```

```sh
brew update
```

```sh
brew install nvm
```

3. Run the command `nano ~/.zshrc` to open the Z Shell configuration file in the NANO text editor.
4. Copy the following commands and paste into the configuration file.

```sh
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"
```

5. Press `Control + X` to exit the file, then press `Y` (for 'Yes') to save changes and then press `Enter` to choose the current file for the changes to apply.
6. Restart the MacOS Terminal application.

### Test your Node Version Manager Installation

1. Run the command `nvm --version` to check the installed version of NVM.
2. Run the command `nvm` to see the available arguments that can be used with nvm.

[Back to TOP](#table-of-contents)

---

## NodeJS

Node.js is an open-source, server-side JavaScript runtime environment that allows developers to build scalable and high-performance applications. It uses an event-driven, non-blocking I/O model that makes it lightweight and efficient, making it particularly well-suited for applications that require real-time communication and data-intensive tasks. Node.js enables developers to write server-side code using JavaScript, which reduces the complexity of having separate client-side and server-side languages. It has a vibrant ecosystem with a wide range of libraries and frameworks, which makes it a popular choice for web and network application development.

### Instructions to install Node.js with NVM

1. Launch the MacOS Terminal application.
2. Run the command `nvm install v18.17.1` to install the latest long term support version of Node.js.

#### Test your Node.js installation

1. Run the command `nvm list` to check the default version of Node.js is 18.17.1.
2. Run the command `node -v` to check the current version of Node.js is 18.17.1.

[Back to TOP](#table-of-contents)

---

## Node Package Manager (NPM)

Node Package Manager (NPM) is a package manager for the JavaScript programming language. It is bundled with the Node.js runtime and allows developers to easily install, manage, and share reusable JavaScript code packages. NPM provides a vast repository of over a million packages that developers can leverage in their projects, ranging from small utility libraries to full-fledged frameworks and tools. With NPM, developers can easily add new functionality to their applications, handle dependencies, and manage project dependencies efficiently. NPM has become an essential tool in the JavaScript ecosystem, enabling developers to streamline their workflows and build robust and scalable applications.

### Test your NPM installation

1. Make sure Node.js is installed ([Instructions to install Node.js with NVM](#instructions-to-install-nodejs-with-nvm)).
2. Launch the MacOS Terminal application.
3. Run the command `npm -v` to check the installed version of Node Package Manager (NPM)

[Back to TOP](#table-of-contents)

---

## GIT

GIT is a distributed version control system that allows developers to track changes, collaborate on projects, and manage source code effectively. It provides a way to keep a history of changes made to files, allowing developers to revert to previous versions if needed. GIT's decentralized architecture allows multiple developers to work on the same project simultaneously, independently making changes and merging them seamlessly. It also supports branching, which enables developers to work on separate features or experiments without affecting the main project, and later merge those branches back together. GIT has become an essential tool for software development, enabling teams to work collaboratively, track changes, and ensure code integrity.

GIT is already included in the Windows Subsystem for Linux (WSL), so there is no need for a separate installation. However, you may still need to configure GIT to work properly within the WSL environment and Github remote repos.

### Instructions to configure GIT

1. Create an account on [GitHub](https://github.com/signup).
2. Launch the MacOS Terminal application.
3. Run the command `git config --global user.name "John Doe"` to set the default user name.
4. Run the command `git config --global user.email name@domain.zone` to set the default email, which should match the email used during GitHub sign-up.
5. Run the command `git config user.name` to verify that the user name is set correctly.
6. Run the command `git config user.email` to verify that the user email is set correctly.

### Instructions to update GIT to the latest version

1. Launch the MacOS Terminal application.
2. Run the commands in order:

```sh
brew update
```

```sh
brew install git
```

```sh
export PATH=/usr/local/bin:$PATH
```

#### Test your GIT installation

1. Run the command `git --version` to check the installed version of Git.
2. Visit [https://git-scm.com](https://git-scm.com) to confirm that your Git version matches the latest available version.

### Instructions to set the SSH key for GITHUB

1. Launch the MacOS Terminal application.
2. Follow the [Generate new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac) instructions to generate a new SSH key. Be sure to omit the "Generating a new SSH key for a hardware security key" section.
3. Follow the [Add a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=mac&tool=webui) instructions to add a new SSH key to your GitHub account.

#### Test your SSH connection to Github

Run the command `ssh -T git@github.com` to test your connection to GitHub. Wait wor the message "Hi user.name! You've successfully authenticated, but GitHub does not provide shell access."

[Back to TOP](#table-of-contents)

---
