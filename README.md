# 🗂️ WinFsp

**Windows File System Proxy**  
*FUSE for Windows*

Create your own file systems on Windows as simple user-mode programs — no kernel programming required.

🌐 [winfsp.dev](https://winfsp.dev)  
📦 [GitHub Repository](https://github.com/winfsp/winfsp)

---

### ✨ What is WinFsp?

WinFsp is a powerful platform that lets developers build custom file systems (Windows drives) completely in user mode.  
It works similarly to **FUSE** on Linux and other UNIX-like systems.

You can present almost any storage or data source as a regular Windows drive that any application can access through the standard Windows file APIs.

---

### 🚀 Key Benefits

| Feature              | Description                                      |
|----------------------|--------------------------------------------------|
| 🧠 Easy Development  | Write file systems without kernel knowledge      |
| 🛡️ High Stability    | No known kernel crashes or resource leaks        |
| ⚡ Excellent Performance | Often matches or exceeds NTFS performance     |
| ✅ NTFS Compatibility| Strong focus on correctness and compatibility    |
| 🖥️ Wide Support      | Windows 7 → Windows 11 (x86, x64, ARM64)         |
| 🔌 Flexible APIs     | Native, FUSE2, FUSE3 and .NET support            |
| 🐚 Shell Integration | Works smoothly with Windows Explorer             |

---

### 🛠️ Why Use WinFsp?

- Develop custom file systems much faster and safer
- Avoid the complexity and risks of kernel-mode drivers
- Create virtual drives backed by anything (cloud, databases, archives, network, memory, etc.)
- High performance and production-ready stability
- Used by many open-source and commercial projects worldwide

---

### 📥 Installation

1. Download the latest installer from the [Releases page](https://github.com/winfsp/winfsp/releases/latest)
2. Run the installer
3. Select the **Developer** option to get headers, libraries and the MEMFS sample

You can also install it via Chocolatey:
```bash
choco install winfsp


🧪 Quick Test (MEMFS)After installation you can quickly test WinFsp:Bashnet use X: \\memfs64\test
X:
echo Hello from WinFsp > hello.txt
dir
type hello.txt
net use X: /delete
