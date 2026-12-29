# Hi, I'm Vishwesh 👋

**Linux and shell scripting enthusiast from Mumbai, India 🇮🇳**

I like building small, practical command-line tools.

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## 🧑‍💻 About me

- 🔭 Building [**vishcmd**](https://github.com/vishweshmasurkar/vishcmd) and [**TorDrive**](https://github.com/vishweshmasurkar/tordrive)
- 🐧 Into Linux and shell scripting
- 🌱 Always learning and building more tools

## 🚀 Projects

### [vishcmd](https://github.com/vishweshmasurkar/vishcmd)

**Run commands from a text file, safely.**

vishcmd checks every line of your file *before* running anything. If a line has a problem, it shows the reason in red and runs nothing. When every line is green, the commands run in order.

- ✅ Catches syntax errors and missing commands before they run
- 🔁 Repeats jobs on a schedule with autorun, and keeps them across reboots (needs systemd)
- 🔄 Keeps git repos up to date with `getsyc`
- 🔐 Tells you when something needs `sudo`

#### Quick start

```bash
git clone https://github.com/vishweshmasurkar/vishcmd.git
cd vishcmd
./install.sh

vishcmd commands.txt
```

**Requirements:** Linux with Bash 4+. License: MIT.

### [TorDrive](https://github.com/vishweshmasurkar/tordrive)

**Share a folder over BitTorrent and open it on another computer as a drive. No server in the middle.**

- 🌐 Peer to peer: files travel directly between computers
- 🔒 Optional password encryption using the open [age](https://age-encryption.org) standard
- 💽 Mounts as a read-only drive in your file manager
- 🖥️ Runs on Linux, macOS and Windows

#### Quick start

```bash
git clone https://github.com/vishweshmasurkar/tordrive.git
cd tordrive
sh install.sh      # Linux and macOS
./target/release/tordrive
```

On Windows, run `powershell -ExecutionPolicy Bypass -File install.ps1` in the project folder, then start `target\release\tordrive.exe`.

**Built with:** Rust. License: Apache-2.0.

## 📫 Connect

Found a bug or have an idea? Open an issue on [vishcmd](https://github.com/vishweshmasurkar/vishcmd/issues) or [TorDrive](https://github.com/vishweshmasurkar/tordrive/issues). Feedback is welcome.

⭐ If these projects are useful to you, consider giving them a star.
