# 🦙 Ollama — Install on Ubuntu, Fedora, Arch and openSUSE

**Ollama** runs large language models (Llama, Gemma, Qwen, DeepSeek…) **on your own computer**: one command to
download a model, a chat in the terminal, and a local HTTP API for other apps. No account is needed for local models,
and after the download they work offline.

*Written December 2026, Ollama 0.40.*

All commands, scripts and your own models: [cli-ollama](https://github.com/zimindev/cli-ollama)

**Jump to:** [Ubuntu](#-ubuntu) · [Fedora](#-fedora) · [Arch Linux](#-arch-linux) · [openSUSE](#-opensuse) ·
[First model](#-run-your-first-model) · [Qwen3 8B](#-install-qwen3-8b) · [Settings](#️-settings) · [Uninstall](#️-uninstall)

---

## ✅ What you need

* 64-bit Linux (`x86_64` or `arm64`) with systemd.
* Free disk space: from 1 GB for a tiny model to tens of GB for large ones.
* Memory: the model has to fit in RAM (or in GPU memory, which is much faster), with some room to spare.
* A GPU is **optional**. Without one, Ollama uses the CPU; start with small models.

### Which way to install?

| System | Recommended | Version in the distro (December 2026) |
| --- | --- | --- |
| **Ubuntu** | official script | — |
| **Fedora** | `dnf`, or the script for NVIDIA / the newest version | F45: 0.24 · F44: 0.12 · F43: 0.9 |
| **Arch Linux** | `pacman` | 0.40 |
| **openSUSE Tumbleweed** | `zypper`, or the script for NVIDIA CUDA | 0.40 |
| **openSUSE Leap** | official script | 16.1: 0.30 · 16.0: 0.3 · 15.6: 0.5 |

New models often need a recent Ollama, so an old distro package may refuse to run them.

> ⚠️ Use **one** way only. A distro package and the script on the same system give you two copies of Ollama
> and conflicting services. [Uninstall](#️-uninstall) the first before switching.

---

## 🟠 Ubuntu

```bash
sudo apt update
sudo apt install -y curl zstd pciutils
curl -fsSL https://ollama.com/install.sh | sh
```

Want to read the script before running it?

```bash
curl -fsSL https://ollama.com/install.sh -o install.sh
less install.sh
sh install.sh
```

The script installs Ollama to `/usr/local`, creates the `ollama` user, and enables and starts the service.

**NVIDIA:** install the driver **before** Ollama and reboot:

```bash
sudo ubuntu-drivers install
sudo reboot
```

**AMD:** the script detects the card and downloads the ROCm libraries itself.

---

## 🔵 Fedora

### Way 1: Fedora package (CPU, AMD, Intel)

```bash
sudo dnf install ollama
sudo systemctl enable --now ollama
```

GPU support is in the `ollama-rocm` (AMD) and `ollama-vulkan` (AMD, Intel, NVIDIA) packages. See what you have:

```bash
dnf list 'ollama*'
```

### Way 2: official script (NVIDIA CUDA or the newest version)

```bash
sudo dnf install -y curl zstd pciutils
curl -fsSL https://ollama.com/install.sh | sh
```

**NVIDIA:** install the driver from [RPM Fusion](https://rpmfusion.org/Howto/NVIDIA) **first**, reboot, and check that
`nvidia-smi` works. Otherwise the script tries to add NVIDIA's own repository, made for an old Fedora release.

---

## 🟣 Arch Linux

Pick **one** line for your hardware:

```bash
sudo pacman -Syu ollama            # CPU only
sudo pacman -Syu ollama-cuda       # NVIDIA: GTX 16xx / RTX 20xx and newer
sudo pacman -Syu ollama-rocm       # AMD with ROCm support
sudo pacman -Syu ollama-vulkan     # other GPUs: Intel, older AMD and NVIDIA
```

The GPU packages pull in `ollama` itself. `ollama-cuda` and `ollama-rocm` bring large dependencies (several GB).

```bash
sudo systemctl enable --now ollama
```

---

## 🟢 openSUSE

### Tumbleweed

```bash
sudo zypper refresh
sudo zypper install ollama
sudo zypper install ollama-vulkan     # optional: GPU through Vulkan
sudo zypper install ollama-rocm       # optional: AMD GPU through ROCm (instead of Vulkan)
sudo systemctl enable --now ollama
```

### Leap (and Tumbleweed with NVIDIA CUDA)

```bash
sudo zypper install curl zstd pciutils
curl -fsSL https://ollama.com/install.sh | sh
```

**NVIDIA:** the script does not install drivers on openSUSE. Follow
[SDB:NVIDIA drivers](https://en.opensuse.org/SDB:NVIDIA_drivers) first and reboot.

---

## 🔎 Check the installation

The same on every distro:

```bash
ollama --version
systemctl status ollama
curl http://localhost:11434/api/version
```

The last command should answer with something like `{"version":"0.40.21"}`.

---

## 🚀 Run your first model

```bash
ollama run llama3.2:3b
```

The first start downloads the model, then a chat opens. Type a question and press Enter; `/bye` exits.

Ask once, without the chat:

```bash
ollama run llama3.2:3b "Explain what a symlink is in two sentences"
```

### Which model?

| Model | Download | Good for |
| --- | --- | --- |
| `gemma3:1b` | 0.8 GB | weak laptops, a quick test |
| `llama3.2:3b` | 2.0 GB | general chat on the CPU |
| `gemma3:4b` | 3.4 GB | chat, understands images |
| `qwen2.5-coder:7b` | 4.7 GB | code |
| `qwen3:8b` | 5.2 GB | stronger general model, 8 GB GPU |
| `gemma3:12b` | 8.2 GB | better answers, 12 GB GPU or more |

All models: [ollama.com/library](https://ollama.com/library)

### Everyday commands

| Command | What it does |
| --- | --- |
| `ollama pull <model>` | download or update a model |
| `ollama list` | downloaded models and their size |
| `ollama ps` | loaded models, and whether they use the GPU or CPU |
| `ollama show <model>` | model details |
| `ollama stop <model>` | unload from memory |
| `ollama rm <model>` | delete from disk |

### API

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.2:3b",
  "messages": [{"role": "user", "content": "Hello!"}],
  "stream": false
}'
```

Apps made for the OpenAI API can use `http://localhost:11434/v1` as the base URL (any text as the API key).

---

## 🐉 Install Qwen3 8B

**`qwen3:8b`** is a good all-round model from Alibaba: chat, many languages, code, and a "thinking" mode.
License: Apache 2.0.

| | |
| --- | --- |
| Download / disk | 5.2 GB |
| Memory while running | about 6 GB **free** RAM or GPU memory (with the 4096-token context) |
| Comfortable computer | 16 GB RAM, or a GPU with 8 GB |

**1.** Check that Ollama is running and that you have enough free memory (the **available** column):

```bash
systemctl is-active ollama
free -h
```

**2.** Download the model:

```bash
ollama pull qwen3:8b
```

If the download breaks off, run the same command again; it continues where it stopped.

**3.** Check that it is there:

```bash
ollama list
```

```
NAME        ID              SIZE      MODIFIED
qwen3:8b    500a1f067a9f    5.2 GB    3 minutes ago
```

**4.** Start the chat (exit with `/bye`):

```bash
ollama run qwen3:8b
```

By default the model "thinks" before it answers. For faster answers turn that off:

```bash
ollama run qwen3:8b --think=false
```

**Not enough memory?** Take the smaller version, 2.5 GB: `ollama run qwen3:4b`

**Unload from memory / delete from disk:**

```bash
ollama stop qwen3:8b
ollama rm qwen3:8b
```

---

## 🎮 Is the GPU used?

While a model is loaded, run:

```bash
ollama ps
```

The **PROCESSOR** column shows `100% GPU`, `100% CPU`, or a split when the model does not fit in GPU memory.

| GPU | Needs |
| --- | --- |
| **NVIDIA** | driver 550 or newer (570+ for older cards, compute capability 5.0–6.2); check with `nvidia-smi` |
| **AMD** | a [card supported by ROCm](https://docs.ollama.com/gpu); otherwise Vulkan |
| **Intel and others** | Vulkan with the Mesa drivers |

---

## ⚙️ Settings

Ollama runs as a service, so variables from `~/.bashrc` do **not** reach it.

**Ubuntu, Fedora, Arch, and every script install:**

```bash
sudo systemctl edit ollama
```

Add the lines you need in the editor:

```ini
[Service]
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_KEEP_ALIVE=30m"
```

**openSUSE Tumbleweed package:** edit `/etc/sysconfig/ollama` instead; its values win over `systemctl edit`:

```bash
OLLAMA_CONTEXT_LENGTH=8192
OLLAMA_KEEP_ALIVE=30m
```

Apply and check:

```bash
sudo systemctl restart ollama
systemctl status ollama
```

| Variable | Meaning |
| --- | --- |
| `OLLAMA_HOST` | address and port, default `127.0.0.1:11434` |
| `OLLAMA_MODELS` | folder for models |
| `OLLAMA_CONTEXT_LENGTH` | how much text the model remembers; more = more memory |
| `OLLAMA_KEEP_ALIVE` | how long a model stays loaded after the last request |

### Where are the models?

| Install | Folder |
| --- | --- |
| Official script | `/usr/share/ollama/.ollama/models` |
| Fedora, Arch, openSUSE packages | inside `/var/lib/ollama` |

To keep them on another disk, create a folder owned by the service user and set `OLLAMA_MODELS=/mnt/data/ollama`:

```bash
sudo mkdir -p /mnt/data/ollama
sudo chown -R ollama:ollama /mnt/data/ollama
```

Don't use a folder in `/home`: the `ollama` user usually has no access there, and the Arch service blocks it completely.

### Access from other devices

Set `OLLAMA_HOST=0.0.0.0:11434`, restart, and open the port **only for your local network**
(replace `192.168.1.0/24` with yours).

Ubuntu (ufw):

```bash
sudo ufw allow from 192.168.1.0/24 to any port 11434 proto tcp
```

Fedora, openSUSE (firewalld):

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="11434" protocol="tcp" accept'
sudo firewall-cmd --reload
```

> ⚠️ The Ollama API has **no password**. Never open port 11434 to the internet; use a VPN or a reverse proxy with a login.

---

## 🔄 Update

| Install | Command |
| --- | --- |
| Official script | run it again: `curl -fsSL https://ollama.com/install.sh \| sh` |
| Fedora | `sudo dnf upgrade` |
| Arch Linux | `sudo pacman -Syu` |
| openSUSE Tumbleweed | `sudo zypper dup` |

Models stay in place. After a package update, run `sudo systemctl restart ollama`.

---

## 🗑️ Uninstall

**Distro package** (stop the service first):

```bash
sudo systemctl disable --now ollama
```

```bash
sudo dnf remove 'ollama*'                          # Fedora
sudo pacman -Rns $(pacman -Qq | grep '^ollama')    # Arch
sudo zypper remove 'ollama*'                       # openSUSE
```

**Official script:**

```bash
sudo systemctl disable --now ollama
sudo rm -f /etc/systemd/system/ollama.service
sudo rm -rf /etc/systemd/system/ollama.service.d
sudo systemctl daemon-reload
sudo rm -rf /usr/local/bin/ollama /usr/local/lib/ollama
```

**Downloaded models** (this deletes them for good; skip it if you plan to reinstall):

```bash
sudo rm -rf /var/lib/ollama          # distro package
sudo rm -rf /usr/share/ollama        # official script
```

---

## 🧩 Troubleshooting

Start with the log:

```bash
journalctl -u ollama -e
```

| Problem | Fix |
| --- | --- |
| `could not connect to ollama` | the service is not running: `sudo systemctl enable --now ollama` |
| `address already in use` | Ollama already runs as a service; don't start `ollama serve` as well |
| The script says **zstd** is required | install `zstd` with your package manager and run the script again |
| A model needs a newer version of Ollama | [update](#-update); on Fedora or Leap switch to the official script |
| `100% CPU` although there is a GPU | check the driver (`nvidia-smi`), install the GPU package for your distro, restart the service |
| NVIDIA GPU is lost after suspend | `sudo rmmod nvidia_uvm && sudo modprobe nvidia_uvm`, then restart the service |
| Very slow answers | the model is too big for GPU memory; take a smaller one |
| `permission denied` in the models folder | `sudo chown -R ollama:ollama <folder>` |

---

## 📚 More info

* Linux install: [docs.ollama.com/linux](https://docs.ollama.com/linux)
* GPU support: [docs.ollama.com/gpu](https://docs.ollama.com/gpu)
* FAQ and settings: [docs.ollama.com/faq](https://docs.ollama.com/faq)
* Models: [ollama.com/library](https://ollama.com/library)
* Source code: [github.com/ollama/ollama](https://github.com/ollama/ollama)
* Arch Wiki: [wiki.archlinux.org/title/Ollama](https://wiki.archlinux.org/title/Ollama)
