# Hi, I'm Vishwesh 👋

**Linux and shell scripting enthusiast from Mumbai, India 🇮🇳**

I like building small, practical command-line tools.

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## 🧑‍💻 About me

- 🔭 Building [**vishcmd**](https://github.com/vishweshmasurkar/vishcmd), [**TorDrive**](https://github.com/vishweshmasurkar/tordrive) and [**GITTOR**](https://github.com/vishweshmasurkar/GITTOR)
- 🐧 Into Linux and shell scripting
- 🌱 Always learning and building more tools

## 🚀 Projects

### [vishcmd](https://github.com/vishweshmasurkar/vishcmd)

**Run commands from a text file, safely.**

vishcmd checks every line of your file *before* running anything. If a line has a problem, it shows the reason in red and runs nothing. When every line is green, the commands run in order.

- ✅ Catches syntax errors and missing commands before they run
- ⏱️ Runs jobs on a schedule, once after a delay, at login, or in a new terminal window
- ♻️ Keeps a program running through reboots and crashes with `kpalive`
- 🔄 Keeps git repos up to date with `getsyc`
- 🔐 Tells you when something may need `sudo`

#### Quick start

```bash
git clone https://github.com/vishweshmasurkar/vishcmd.git
cd vishcmd
./install.sh

vishcmd commands.txt                    # check, then run
vishcmd autorun i 1h commands.txt       # repeat every hour
vishcmd kpalive qbittorrent             # keep a program running
```

**Requirements:** Linux with Bash 4+ (scheduled repeats and `kpalive` need systemd). License: MIT.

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

### [GITTOR](https://github.com/vishweshmasurkar/GITTOR)

**Decentralised code hosting over BitTorrent, with issues and pull requests.**

- 🔗 One permanent link that always points to your newest publish
- ✍️ Records signed with your key and stored in the DHT
- 🌐 Built-in local web view with `gittor web`
- 🖥️ Installers for Linux, macOS and Windows
- ℹ️ Anyone with a link can read the repository, and someone must stay online to seed it

#### Quick start

```bash
# from source (needs git, 7-Zip, aria2 and Rust)
git clone https://github.com/vishweshmasurkar/GITTOR.git
cd GITTOR
cargo install --path . --locked

gittor publish <repo>        # prints the permanent link and a snapshot link
gittor seed <repo>           # keep running to share it
gittor clone <link> <dir>
```

**Built with:** Rust. License: Apache-2.0.

## 📫 Connect

Found a bug or have an idea? Open an issue on [vishcmd](https://github.com/vishweshmasurkar/vishcmd/issues), [TorDrive](https://github.com/vishweshmasurkar/tordrive/issues) or [GITTOR](https://github.com/vishweshmasurkar/GITTOR/issues). Feedback is welcome.

⭐ If these projects are useful to you, consider giving them a star.
