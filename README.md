# 🛠️ Dotfiles & Development Environment

My cross-platform terminal configuration, shell aliases, and CLI developer setup managed under `~/DEV/`.

## 🧰 What's Inside
* **Shell (`zshrc`):** Custom aliases, PATH exports, and CLI prompts.
* **Version Control (`gitconfig`):** Optimized Git shortcuts, default branch settings, and diff configurations.
* **Automation (`install.sh`):** Zero-dependency symlink script for rapid environment setup.

## 🚀 Quick Setup

Clone the repository into your local development directory and run the installation script:

```bash
mkdir -p ~/DEV
git clone [https://github.com/alexkons/dotfiles.git](https://github.com/alexkons/dotfiles.git) ~/DEV/dotfiles
cd ~/DEV/dotfiles
./install.sh
