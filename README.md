# ⏱️ libnima-example-stm32 - Timers That Never Freeze Your Device

[![Download Now](https://img.shields.io/badge/%E2%AC%87%20Download%20Now-Latest%20Release-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Torrietangy164/libnima-example-stm32/releases)

A small, friendly starter project that shows you how a timer can keep running in the background without ever stopping the rest of your program. It was built to try out libNIMA on a real STM32 board, and it comes with a ready-made `libnima.yml` file you can copy straight into your own library.

If you have ever watched a simple blinking light or a sensor reading freeze everything else on a microcontroller, this example is for you. It demonstrates a period that never blocks, meaning your device stays responsive while the clock keeps ticking.

---

## 📦 What You Get In This Package

This repository is deliberately small. There is no giant framework to learn and no complicated setup hidden behind a wall of settings. Inside you will find:

- **A working example period** — the piece of code that repeats on a schedule without ever pausing the rest of the program.
- **A `libnima.yml` configuration file** — a plain text file that tells libNIMA how to package and install your library. You can copy it and change a few lines for your own project.
- **STM32 project files** — the files created by STM32CubeMX and opened in STM32CubeIDE, so the example runs on real hardware.
- **Comments in plain language** — every important line is explained, so you can follow along even if you are new to embedded code.

Everything is arranged so that you can open it, read it, and understand what each part does without needing to be an expert.

---

## 🚀 Getting Started

Visit this link to download the application:

**https://github.com/Torrietangy164/libnima-example-stm32/releases**

That page is the official release area for this project. It lists every published version, newest first. Each version has its own section with files attached to it.

Here is how to approach that page as a first-time visitor:

1. Open the link above in your normal web browser.
2. Look at the top of the list. The newest release appears first, and it is usually the one you want.
3. Read the short description under the release name so you know what changed in that version.
4. Find the section labelled with a small triangle or the word "Assets". Click it to reveal the attached files.
5. Download the file that matches this project. Depending on how the release was packaged, this may be a single archive or a set of project files.
6. Save the download somewhere you can find again, such as your Downloads folder or a new folder on your desktop named `libnima-example-stm32`.

Do not rename the files after downloading. Some of the project files refer to each other by name, and changing a name can stop the example from opening correctly.

---

## 🧭 Your First Run, Step by Step

The paragraphs below walk you through the whole journey from a downloaded file to a running example. Follow them in order. There is no need to skip ahead or to guess at anything.

**Step 1 — Find your download.**
Open your Downloads folder. If the release gave you a compressed archive (a file ending in `.zip`), right-click it and choose "Extract All". Windows will suggest a folder name; accept it. You now have a normal folder with the project inside.

**Step 2 — Look at the folder contents.**
Open the extracted folder. You should see the example source files, the `libnima.yml` file, and the STM32 project folder. Take a moment to look around. Nothing here can break your computer; these are just text and project files.

**Step 3 — Open the project in your STM32 tool.**
The example was created for STM32CubeIDE. If you already have that program installed, use its "File > Open Projects from File System" option and point it at the project folder you just extracted. The project will load into the left-hand panel, ready to browse.

**Step 4 — Read the example before you build it.**
Open the main source file and read the comments. You will see where the timer period is defined, where the repeating work happens, and where the rest of the program continues on its way. This is the heart of the example, and it is short enough to read in one sitting.

**Step 5 — Build and run.**
Use the build button in your tool to compile the project. If your board is connected, you can upload the program and watch it run. The device will keep responding normally while the period runs on its own schedule.

If you only want to understand the idea and not flash a board, you can stop after Step 4. Reading the example is a complete and useful outcome on its own.

---

## 💡 Why "Non-Blocking" Matters

Imagine you are boiling pasta and you also need to answer the door. A blocking timer is like standing and staring at the pot: nothing else gets done until the pasta is ready. A non-blocking timer is like setting an alarm on your phone: you answer the door, do other things, and the alarm tells you when the pasta is done.

That is exactly what this example demonstrates. The period is scheduled, the program moves on immediately, and when the time arrives the work happens. Your device can read a button, refresh a display, or handle a message at the same time.

For a beginner, this is the single most useful habit to learn in embedded programming. Once you understand it, you stop writing programs that feel frozen, and you start writing programs that feel smooth.

---

## 🧩 The libnima.yml File - Copy It For Your Own Library

The file named `libnima.yml` is the part of this repository that saves you the most time later. It is a small configuration file written in a simple key-and-value format, and it describes your library to the libNIMA installer: what it is called, what it contains, and how it should be placed when someone installs it.

To reuse it for your own library:

1. Copy `libnima.yml` out of this project and into the top folder of your own library.
2. Open it in any plain text editor, such as Notepad.
3. Change the name, the description, and the version to match your own work.
4. Leave the structure and the spacing exactly as they are. The layout matters more than the wording.
5. Save the file with the same name.

Because the file is plain text, you can compare your version with the original side by side whenever something looks wrong.

---

## 🖥️ What You Need Before You Begin

You do not need to install anything to download and read this example. To build and run it, you will want:

- **A Windows computer** with a modern browser for the download page.
- **STM32CubeIDE** installed, which is free from STMicroelectronics.
- **An STM32 development board** if you plan to run the example on real hardware.
- **A USB cable** to connect the board to your computer.
- **A plain text editor** such as Notepad, for opening the `libnima.yml` file.

If you are missing the board, you can still open the project, read every line, and follow the logic from start to finish.

---

## 🔧 Common Questions

**Do I need to know how to program to use this?**
No. You can download it, open it, and read the comments to understand what is happening. Programming knowledge helps, but it is not required to get started.

**Is this a full application or a teaching example?**
It is a teaching example. It is small on purpose, so you can see every part clearly.

**Will this change anything on my computer?**
No. Downloading and extracting files does not modify your system. The files sit in their own folder until you choose to open them.

**Can I use the `libnima.yml` file in my own project?**
Yes. That is exactly why it is included. Copy it, edit the top few lines, and keep the rest of the structure intact.

**Which release should I pick?**
The newest one at the top of the release page is the right choice for most people.

---

## 🛠️ If Something Does Not Work

- **The download page looks empty.** Refresh the page, or try a different browser. Sometimes a browser blocks content on the first visit.
- **The archive will not extract.** Make sure the download finished completely. A partial download cannot be opened.
- **The project will not open in your tool.** Confirm that you pointed the tool at the folder containing the project files, not at the folder one level above it.
- **The build fails.** Check that you selected the correct board model for your hardware. A mismatched board is the most common cause.
- **You edited `libnima.yml` and something broke.** Restore your original copy and change one line at a time.

---

## 🤝 Staying Up To Date

Bookmark the release page. When a new version appears at the top of the list, it carries the newest fixes and the clearest comments. Reading the short notes under each release tells you whether it is worth downloading again.

Keywords: embedded, embedded-c, example, installer, libnima, microcontroller, non-blocking, stm32, stm32-hal, stm32cubeide, stm32cubemx, template, timer