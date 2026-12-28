# ⚡ AppImage Fixer Pro (No-FUSE Ultimate Edition)
![Linux](https://img.shields.io/badge/platform-Linux-blue?style=for-the-badge&logo=linux)
![Rust](https://img.shields.io/badge/built_with-Rust-orange?style=for-the-badge&logo=rust)
![License](https://img.shields.io/badge/license-GPL--3.0-green?style=for-the-badge)
![AppImage](https://img.shields.io/badge/distro-AppImage-red?style=for-the-badge)

• Strategic Recommendation: Frames Lubuntu as the primary native development environment for guaranteed stability.
• Technical Breakdown: Bullet points highlighting the streamlined configuration, low resource footprint, and its ability to revive older hardware with zero lag.
• Veteran Insight: Concludes with an engaging nod to the fun of managing multiple Linux environments.


> A high-performance, FUSE-free AppImage patching, checking, and launching utility built with a **Rust backend engine** and a **PyQt6 Dark Neon GUI**.

---

## ✨ Key Features

- **FUSE-Free Execution Pipeline**: Automatically extracts, strips bundled glibc `verneeds`, patches ELF dependencies, and test-runs AppImages so they run seamlessly on systems without FUSE support.
- **Frameless Dark Neon GUI**: High-end metallic gradient 3D glowing buttons, smooth custom window controls (minimize, maximize, close), and rich dark-mode aesthetics.
- **Live Execution Console**: Real-time logging of fix operations, checks, and app launches with zero UI freezing (multi-threaded architecture).
- **Installed Fixed Apps Manager**: Inspect all fixed apps in `~/.local/share/fixed-apps` and launch them with a single click.
- **Hardware Efficient**: Extremely lightweight resource usage with optimized Rust performance.

---

## 🛠️ How to Use

1. **Download / Run the AppImage**:
   ```bash
   chmod +x AppImageFixerPro-x86_64.AppImage
   ./AppImageFixerPro-x86_64.AppImage
   ```

2. **Operations & Console Tab**:
   - **Fix All AppImages**: Automatically scans and fixes all AppImages in `~/Documents/APPIMAGE` and mounted disks.
   - **Fix Custom Folder**: Select any custom directory or individual AppImage file to fix.
   - **Check AppImages**: Verify health and execution status of all fixed AppImages.
   - **List Fixed Apps**: Display all fixed applications.

3. **Installed Fixed Apps Tab**:
   - View all fixed applications, launch them instantly, or open their installation folder.

---

## 💻 Development & Building (Offline Mode)

Built with zero internet access using local cargo registry cache:
```bash
# Format code
cargo fmt

# Build release binary
cargo build --release --offline

# Run security vulnerability audit
cargo audit -n --stale

# Linting
cargo clippy --offline
```

---

## 🌐 Contact & Repository
Visit the [GitHub Repository & Repositories](https://github.com/RithiMangal?tab=repositories) for updates, issues, and contributions.
