## 🚀 Robolab Desktop v1.0.0

The first official release of **Robolab Desktop** - a powerful block-based programming environment for robotics and electronics education.

### ✨ Features
- **Block-Based Programming**: Visual programming interface for Arduino, ESP32, Raspberry Pi Pico, and more
- **On-Demand Toolchain Downloads**: Board toolchains download only when needed, keeping the installer lightweight
- **Built-in Device Support**: Support for popular microcontrollers and robotics boards
- **Integrated Code Editor**: View and edit generated code alongside visual blocks
- **Serial Monitor**: Built-in serial communication for debugging

### 📦 Downloads

| Platform | File | Architecture |
|----------|------|--------------|
| **Windows** | `.exe` installer | x64, ia32 |
| **macOS** | `.7z` archive (extract & mount DMG) | arm64 (Apple Silicon) |
| **Linux** | `.deb` package | x64 |

### 📝 Installation Notes

#### Windows
- Run the installer and follow the prompts

#### Linux
- Install using: `sudo dpkg -i <filename>.deb`

#### macOS ⚠️ Important
The macOS app is not code-signed with an Apple Developer certificate. You may see a warning that says **"Robolab is damaged and can't be opened"**. This is a false positive from Gatekeeper.

**To fix this, run the following command in Terminal:**
```bash
sudo xattr -cr /Applications/Robolab.app
```

**Or before mounting the DMG:**
```bash
xattr -cr ~/Downloads/Robolab*.dmg
```

**Alternative:** Right-click the app and select **"Open"** instead of double-clicking to bypass Gatekeeper.

### 🔗 Resources
- Website: [robolablearn.com](https://www.robolablearn.com)
- Support: info@robolablearn.com

---
**Robolab Desktop** - Making robotics education accessible to everyone.
