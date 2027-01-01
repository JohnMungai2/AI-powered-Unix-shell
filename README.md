# AI-Powered Unix Shell

A Unix command line shell built from scratch in C++ using native POSIX system calls, paired with an embedded AI assistant that explains commands, summarizes files, identifies installed packages, and helps locate lost files.

![Language](https://img.shields.io/badge/Language-C%2B%2B17-blue)
![Build](https://img.shields.io/badge/Build-CMake-informational)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-lightgrey)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## What this project is

Every computer has a text based window called a shell. Developers use it to type commands, move through folders, run programs, and manage files. Standard terminals are very useful, but they can be hard to navigate. The goal of this project was to keep the power and utility of the built in terminal shell while making it easier to interact with

this project accomplishes that goal by 

Keeping a real shell - For people who already know the terminal well, it keeps all the classic features it still runs normal commands, opens programs, passes data between them, and manages your files and folders.

Adding a builtin AI helper - For beginners or anyone still learning, it can safely look at your files (without changing anything) to summarize what they do, help you search, and answer questions right inside the app.


## Architecture

This project uses a **loosely coupled** design, splitting the **user interface**, **shell engine**, **execution code**, and **AI helper** into separate parts. Each piece has one job, so changing one doesn't break the others.

### Why Separate Execution from the Engine?
* **Clear roles:** The engine decides *what* to do; the execution code handles *how* to do it.
* **Easier debugging:** If something breaks, it's obvious whether the issue is in reading the command or running it.
* **Safer testing:** You can test the engine without launching real programs or touching your files.
* **Easier updates:** You can change how commands run, or add another OS without rewriting the engine.

### Why Separate the AI Helper?
* **Fast and works offline:** Normal commands never wait on the internet, so the shell still works if Wi-Fi or the AI goes down.
* **Safer for your files:** The AI only gets a read only view, so it can't run commands, delete files, or change your setup.
* **Easy to swap models:** To switch AI providers later, you only edit `src/ai/` the rest of the code stays the same.
* **Cheaper, faster testing:** You can test shell features without paying for API calls or waiting on network responses.
* **Easier to read:** Anyone can work on the shell or tweak AI prompts without digging through unrelated files.

### Visual -

<img width="1438" height="452" alt="Screenshot 2026-12-31 at 6 18 25 PM" src="https://github.com/user-attachments/assets/6f7894e3-2c3d-46b9-b361-e7dbe44017e9" />


