# SHELL

A command line interpreter that acts as a bridge between a user and an operating system's kernel, translating typed commands or scripts into system actions.

Shells are divided into two families based on their operating system environment: Unix/Linux shells and Windows shells.

## Types of Shells

### 1. SH (Bourne Shell)

The original Unix shell, created in 1979. Today, `/bin/sh` usually links to a faster, lightweight modern equivalent like `dash` for running system boot scripts.

- Lightweight and fast.
- Supports basic operations.

### 2. BASH (Bourne Again Shell)

The most common default shell across Linux distributions. It extends `sh` with features like command history, tab auto-completion, and robust scripting capabilities.

- Saves command history (`Ctrl + R`).
- Available on almost every Linux distribution.
- Basic tab completion: automatically completes file paths using the `Tab` key.
- Scripting power: adds arrays, integer math, brace expansion, and double-bracket conditional tests.

### 3. ZSH (Z Shell)

An extended shell featuring advanced auto-completion, spelling correction, and heavy customization via frameworks like Oh My Zsh. It is the default shell on macOS and is commonly used on Kali and Parrot security distributions.

- Advanced tab completion: interactive menus for files and command flags.
- Shared history: can share command history between sessions.
- Smart navigation and globbing.
- Heavy customization: supports themes, syntax highlighting, and live auto-suggestions.

### 4. DASH (Debian Almquist Shell)

A minimal, POSIX-compliant shell focused purely on speed and low memory usage. Ubuntu and Debian use it behind the scenes for fast execution of non-interactive system scripts.

## HOW THE SHELL WORKS

Think of the **shell as a waiter** and the **kernel as the kitchen**.

You (the user) don't walk into the kitchen and cook your own food—that would be dangerous and messy. Instead, you tell the waiter what you want, and the waiter passes that order to the kitchen.

### How It Works Step-by-Step

- **You give an order:** You type a command (like `ls` to see your files) into the terminal.
- **The shell translates it:** The shell interprets your command and, when necessary, requests operating system services through system calls.
- **The kernel does the work:** The kernel has direct control over hardware (hard drive, CPU, memory). It handles the requested operations and returns results.
- **You get your food:** The shell or the executed program takes the returned information and displays it on your screen.

## System Call Tracing: Observing Shell-to-Kernel Interaction Live with `strace`

1. **`execve("/usr/bin/ls", ...)`** — The shell asking the kernel to launch `ls`.
2. **`openat(AT_FDCWD, ".", ...)`** — `ls` asking the kernel to open the current folder.
3. **`getdents64(3, ...)`** — `ls` reading the directory entries (filenames) from the kernel.
4. **`write(1, "file1.txt file2.txt\n", ...)`** — `ls` sending the formatted text to standard output (`1`) to appear on your screen.

### Screenshot

![System Call Tracing using strace](screenshots/shell-strace.png)

*Figure: Observing system calls made by the `ls` command using `strace`.*

## Additional Concepts to Understand

### 1. Shell vs Terminal

These two terms are often used interchangeably, but they are different.

- **Terminal:** The interface where you type commands and view their output.
- **Shell:** The program that interprets and executes your commands.

Example: GNOME Terminal is a terminal emulator, while Bash is a shell.

### 2. Interactive vs Non-Interactive Shell

- **Interactive shell:** Accepts commands directly from a user through a terminal.
- **Non-interactive shell:** Executes commands from a script without requiring direct user interaction.

### 3. Shell Scripting

Shell scripting is the process of writing a series of shell commands into a file so that they can be executed automatically.

For example, instead of manually executing five commands one by one, you can write all five commands in a `.sh` file and execute them together.

### 4. Why Shell Scripting Matters in Cybersecurity

Shell scripting is an important skill for cybersecurity professionals because it helps with:

- **Automation:** Automating repetitive security tasks.
- **Log Analysis:** Searching and filtering system logs.
- **System Administration:** Managing users, permissions, processes, and services.
- **Reconnaissance:** Automating information collection in authorized environments.
- **Incident Response:** Collecting system information and investigating suspicious activities.
- **Security Monitoring:** Monitoring system activities and identifying unusual behaviour.

## Key Takeaway

The shell is more than just a command-line interface. It is a powerful environment that allows users to interact with the operating system, automate tasks, manage resources, and execute complex operations.

Understanding how shells work is the foundation for learning **Bash scripting**, which is an essential skill for Linux administration, system automation, and cybersecurity.
