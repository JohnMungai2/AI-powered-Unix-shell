AI-Powered Unix Shell

A Unix command line shell built from scratch in C++ using native POSIX system calls, paired with an embedded AI assistant that explains commands, summarizes files, identifies installed packages, and helps locate lost files.

![Language](https://img.shields.io/badge/Language-C%2B%2B17-blue)
![Build](https://img.shields.io/badge/Build-CMake-informational)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-lightgrey)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

What Is This?

Every computer has a text based window called a shell. Developers use it to type commands, move through folders, run programs, and manage files. Standard terminals are very useful, but they can be hard to navigate. The goal of this project was to keep the power and utility of the built in terminal shell while making it easier to interact with

this project accomplishes that goal by 

Keeping a real shell - For people who already know the terminal well, it keeps all the classic features it still runs normal commands, opens programs, passes data between them, and manages your files and folders.

Adding a builtin AI helper - For beginners or anyone still learning, it can safely look at your files (without changing anything) to summarize what they do, help you search, and answer questions right inside the app..

```mermaid
flowchart LR
    UI["gui.cpp<br/>(Desktop window)"] -->|User types command| SE["ShellEngine.cpp<br/>(Main loop)"]
    SE -->|Displays output| UI

    subgraph Engine["src/engine/"]
        SE -->|1. Split text| IP["InputParser.cpp<br/>(Tokens & operators)"]
        SE <-->|2. Check/save state| SS["SessionState.cpp<br/>(Folder, env, history)"]
    end

    subgraph Exec["src/execution/"]
        BI["Builtins.cpp<br/>(cd, exit, export, history)"]
        PM["ProcessManager.cpp<br/>(External programs)"]
        IPC["IpcPipeline.cpp<br/>(Pipes & redirects)"]
        FS["FileSystemOps.cpp<br/>(Files & folders)"]
    end

    SE -->|Built-in command| BI
    SE -->|External program| PM
    SE -->|Pipes or redirects| IPC
    SE -->|File lookup| FS

    IPC -.->|Connects| PM
    BI -.->|Updates folder| SS
    Exec -.->|Command output| SE

    SE -->|AI question| AI["AIAssistant.cpp<br/>(Read-only helper)"]
    AI -->|Returns answer| UI
```


