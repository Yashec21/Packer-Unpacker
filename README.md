<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:020617,35:1E3A8A,70:0891B2,100:22D3EE&text=PACKER%20UNPACKER&fontColor=FFFFFF&fontSize=50&fontAlignY=35&desc=Pack.%20Store.%20Extract.%20Simplify.&descSize=20&descAlignY=58&animation=fadeIn" alt="Packer Unpacker Banner"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2500&pause=1000&color=22D3EE&center=true&vCenter=true&width=850&lines=Combine+Multiple+Files+Into+One;Extract+Original+Files+Seamlessly;Java+File+Handling+%26+OOP;Desktop-Based+File+Management+Utility" alt="Animated Project Highlights"/>

<br/>

![Java](https://img.shields.io/badge/JAVA-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/JAVA_SWING-2563EB?style=for-the-badge)
![File IO](https://img.shields.io/badge/FILE_I%2FO-0891B2?style=for-the-badge)
![OOP](https://img.shields.io/badge/OOP-7C3AED?style=for-the-badge)

![Application](https://img.shields.io/badge/Application-Desktop-16A34A?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Modular-0EA5E9?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Java-ED8B00?style=flat-square)

<br/>

[![Source Code](https://img.shields.io/badge/EXPLORE_SOURCE_CODE-181717?style=for-the-badge&logo=github)](./src/)
[![Screenshots](https://img.shields.io/badge/VIEW_SCREENSHOTS-0891B2?style=for-the-badge)](#application-gallery)
[![Run](https://img.shields.io/badge/RUN_APPLICATION-16A34A?style=for-the-badge)](#getting-started)

---

[Overview](#overview) •
[Features](#features) •
[Architecture](#system-architecture) •
[Workflow](#application-workflow) •
[Gallery](#application-gallery) •
[Installation](#getting-started)

</div>

---

## Overview

**Packer-Unpacker** is a Java-based desktop file management
application that combines multiple files into a single packed
file and extracts the original files whenever required.

The project demonstrates practical implementation of Java
File I/O, Object-Oriented Programming, exception handling
and graphical application development.

<div align="center">

| Core Classes | Main Operations | Interface | Data Handling |
| :---: | :---: | :---: | :---: |
| **3** | **2** | **GUI** | **Java I/O** |

</div>

---

## Features

<div align="center">

### Choose an Operation

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

### 📦 File Packing

Combine multiple files into a
single packed file.

Original Files → Packed File

[![Explore Packing](https://img.shields.io/badge/EXPLORE-PACKING-2563EB?style=for-the-badge)](#packing-operation)

</td>

<td width="50%" align="center" valign="top">

### 📂 File Unpacking

Extract individual original files
from a packed file.

Packed File → Original Files

[![Explore Unpacking](https://img.shields.io/badge/EXPLORE-UNPACKING-16A34A?style=for-the-badge)](#unpacking-operation)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖥️ Graphical User Interface

User-friendly desktop interface for
performing packing and unpacking operations.

</td>

<td width="50%" valign="top">

### 🧩 Modular Architecture

Independent classes for file packing,
file extraction and GUI functionality.

</td>
</tr>
</table>

---

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[PackerUnpackerGUI]

    B --> C{Select Operation}

    C -->|Packing| D[Packer.java]
    C -->|Unpacking| E[Unpacker.java]

    D --> F[Read File Information and Data]
    F --> G[Create Packed File]

    E --> H[Read Packed File]
    H --> I[Extract Original Files]

    style A fill:#0f172a,color:#fff
    style B fill:#7c3aed,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#0891b2,color:#fff
    style G fill:#16a34a,color:#fff
    style I fill:#16a34a,color:#fff
```

### Explore Application Components

<details>
<summary><b>📦 Packer.java — File Packing Engine</b></summary>

<br/>

### Responsibilities

- Read the input files.
- Process file information and contents.
- Combine file data into one packed file.
- Perform file writing operations.

**[Explore Packer Source Code →](./src/Packer.java)**

</details>

<details>
<summary><b>📂 Unpacker.java — File Extraction Engine</b></summary>

<br/>

### Responsibilities

- Read the packed file.
- Process stored file information.
- Recover individual file contents.
- Recreate the original files.

**[Explore Unpacker Source Code →](./src/Unpacker.java)**

</details>

<details>
<summary><b>🖥️ PackerUnpackerGUI.java — Presentation Layer</b></summary>

<br/>

### Responsibilities

- Provide the graphical user interface.
- Accept user input.
- Handle user actions.
- Connect the GUI with packing and unpacking operations.

**[Explore GUI Source Code →](./src/PackerUnpackerGUI.java)**

</details>

---

## Application Workflow

### Packing Operation

```mermaid
flowchart LR
    A[File 1] --> D[Packer]
    B[File 2] --> D
    C[File 3] --> D
    D --> E[Packed File]

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#7c3aed,color:#fff
    style E fill:#16a34a,color:#fff
```

<details>
<summary><b>▶ View Step-by-Step Packing Process</b></summary>

<br/>

1. The user provides the input files.
2. The GUI invokes the Packer component.
3. The Packer reads file information and contents.
4. The information and file data are written into one packed file.
5. The packing operation produces a single output file.

### Conceptual Example

```text
Input Files
├── Notes.txt
├── Document.pdf
└── Image.png
        │
        ▼
   File Packing
        │
        ▼
    Packed File
```

</details>

---

### Unpacking Operation

```mermaid
flowchart LR
    A[Packed File] --> B[Unpacker]
    B --> C[File 1]
    B --> D[File 2]
    B --> E[File 3]

    style A fill:#7c3aed,color:#fff
    style B fill:#0891b2,color:#fff
    style C fill:#16a34a,color:#fff
    style D fill:#16a34a,color:#fff
    style E fill:#16a34a,color:#fff
```

<details>
<summary><b>▶ View Step-by-Step Unpacking Process</b></summary>

<br/>

1. The user provides the packed file.
2. The GUI invokes the Unpacker component.
3. The application reads the stored file information.
4. Individual file contents are extracted.
5. The original files are recreated.

### Conceptual Example

```text
    Packed File
         │
         ▼
   File Unpacking
         │
         ▼
Extracted Files
├── Notes.txt
├── Document.pdf
└── Image.png
```

</details>

---

## Application Gallery

> Click on the screenshots to view them in full size.

<div align="center">

### 🖥️ Main Application Interface

<a href="./screenshots/main-gui.png">
<img width="85%" src="./screenshots/main-gui.png" alt="Packer Unpacker Main GUI"/>
</a>

</div>

<table>
<tr>
<td width="50%" align="center">

### 📦 Packing Interface

<a href="./screenshots/packing.png">
<img width="100%" src="./screenshots/packing.png" alt="Packing Operation"/>
</a>

</td>

<td width="50%" align="center">

### 📂 Unpacking Interface

<a href="./screenshots/unpacking.png">
<img width="100%" src="./screenshots/unpacking.png" alt="Unpacking Operation"/>
</a>

</td>
</tr>
</table>

<div align="center">

[![Gallery](https://img.shields.io/badge/VIEW_ALL_SCREENSHOTS-0891B2?style=for-the-badge)](./screenshots/)

</div>

---

## 🧠 Engineering Concepts

<details>
<summary><b>📁 Java File Handling</b></summary>

<br/>

Java File I/O is used to perform:

- File reading
- File writing
- Processing file contents
- Storing file information
- Extracting original file data

</details>

<details>
<summary><b>🧩 Object-Oriented Programming</b></summary>

<br/>

| Concept | Project Implementation |
| :--- | :--- |
| Classes & Objects | Independent application components |
| Encapsulation | Organizing data and operations within classes |
| Abstraction | Hiding implementation details behind user operations |
| Modularity | Separate packing, unpacking and GUI logic |

</details>

<details>
<summary><b>🖥️ Java GUI Development</b></summary>

<br/>

- Graphical desktop interface
- User input handling
- Event-driven programming
- Interaction between the interface and application logic

</details>

<details>
<summary><b>🛡️ Exception Handling</b></summary>

<br/>

File operations can fail due to unavailable files,
invalid paths or input/output errors.

Exception handling helps manage errors during
file processing and application execution.

</details>

<details>
<summary><b>💡 Packing vs Compression</b></summary>

<br/>

| Packing | Compression |
| :--- | :--- |
| Combines multiple files | Reduces the amount of data required |
| Organizes files into one container | Uses compression algorithms |
| Does not necessarily reduce file size | Aims to reduce storage requirements |

The current project implements file packing and unpacking.
Compression and encryption are planned enhancements.

</details>

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,vscode,idea,git,github&theme=dark" alt="Development Technologies"/>

</div>

| Technology | Purpose |
| :--- | :--- |
| Java | Core application development |
| Java Swing | Graphical desktop interface |
| Java File I/O | File reading and writing |
| OOP | Modular application design |
| Exception Handling | File operation error management |
| Git & GitHub | Version control |

---

## 📁 Source Code Explorer

| Component | Responsibility | Source |
| :--- | :--- | :---: |
| Packer.java | File packing | [View Code](./src/Packer.java) |
| Unpacker.java | File extraction | [View Code](./src/Unpacker.java) |
| PackerUnpackerGUI.java | Graphical interface | [View Code](./src/PackerUnpackerGUI.java) |
| Screenshots | Application visuals | [Explore](./screenshots/) |

<details>
<summary><b>📂 View Complete Repository Structure</b></summary>

<br/>

```text
Packer-Unpacker/
│
├── src/
│   ├── Packer.java
│   ├── Unpacker.java
│   └── PackerUnpackerGUI.java
│
├── screenshots/
│   ├── main-gui.png
│   ├── packing.png
│   └── unpacking.png
│
├── README.md
└── .gitignore
```

</details>

---

## Getting Started

<details open>
<summary><b>🚀 Installation & Execution Guide</b></summary>

<br/>

### Prerequisites

![Java JDK](https://img.shields.io/badge/REQUIRED-JAVA_JDK-ED8B00?style=flat-square)
![Git](https://img.shields.io/badge/OPTIONAL-GIT-F05032?style=flat-square)

### Step 1 — Verify Java Installation

```bash
java -version
javac -version
```

### Step 2 — Clone Repository

```bash
git clone https://github.com/Yashec21/Packer-Unpacker.git
```

### Step 3 — Navigate to the Project

```bash
cd Packer-Unpacker
```

### Step 4 — Compile

```bash
javac -d out src/*.java
```

### Step 5 — Launch Application

```bash
java -cp out PackerUnpackerGUI
```

These commands assume the Java source files are inside `src`
and do not contain package declarations.

</details>

---

## 🎯 Learning Outcomes

- Java desktop application development
- File handling and Java I/O
- Object-Oriented Programming
- Event-driven GUI development
- Exception handling
- Modular software architecture
- Practical problem-solving

---

## 🚀 Development Roadmap

```mermaid
flowchart LR
    A[File Packing and Unpacking]
    A --> B[Improved GUI]
    B --> C[Progress Tracking]
    C --> D[Compression]
    D --> E[Optional Encryption]

    style A fill:#16a34a,color:#fff
    style B fill:#334155,color:#fff
    style C fill:#334155,color:#fff
    style D fill:#334155,color:#fff
    style E fill:#7c3aed,color:#fff
```

<details>
<summary><b>📋 View Development Checklist</b></summary>

<br/>

### Implemented Features

- [x] File packing
- [x] File unpacking
- [x] Graphical user interface
- [x] Java File I/O
- [x] Modular class architecture

### Future Enhancements

- [ ] Modern GUI design
- [ ] Progress indicators
- [ ] Improved input validation
- [ ] File compression
- [ ] Optional file encryption
- [ ] Improved exception handling

</details>

---

## 👨‍💻 Developer

<div align="center">

<img src="https://github.com/Yashec21.png?size=120" width="100" alt="Yash Patil"/>

### Yash Patil

**Computer Science & Engineering (Data Science)**

Aspiring Java Backend Developer | Software Engineer

[![GitHub](https://img.shields.io/badge/GitHub-View_Profile-181717?style=for-the-badge&logo=github)](https://github.com/Yashec21)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yashpatilec/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-0891B2?style=for-the-badge)](https://yashec21.github.io)

---

**Pack Efficiently. Extract Seamlessly. Engineer Practically.**

⭐ If you find this project useful, consider giving it a star.

[![Back to Top](https://img.shields.io/badge/↑_BACK_TO_TOP-0F172A?style=for-the-badge)](#overview)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=140&section=footer&color=0:22D3EE,50:1E3A8A,100:020617" alt="Footer"/>

</div>
