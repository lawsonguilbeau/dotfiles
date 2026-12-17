# Lawson's Dotfiles

Lawson's Dotfiles is a personal Linux desktop and terminal configuration repository for a customized Hyprland workflow. It includes Neovim, tmux, Waybar, Rofi, Wpaperd, Hyprlock, Ghostty, Bat, Neofetch, Spicetify, and Git configuration.

## Project Overview & Screenshot/GIF

The configuration provides a consistent Tokyo Night desktop theme and productivity-focused terminal environment. It includes Hyprland window management, custom lock-screen layouts, Waybar status bars, tmux session persistence, modular Neovim plugins, and terminal utility themes.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0c9b8a21-4994-4640-86f1-b2337600097c" />

<!-- Screenshot/GIF placeholder: Add an image or GIF here in a future update. -->

## Tech Stack

- **Desktop environment:** Hyprland
- **Terminal:** Ghostty
- **Terminal multiplexer:** tmux
- **Editor:** Neovim with lazy.nvim
- **Shell:** zsh
- **Status bar:** Waybar
- **Launcher:** Rofi
- **Wallpaper manager:** Wpaperd
- **Lock screen:** Hyprlock
- **Configuration formats:** Lua, TOML, JSONC, CSS, RASI, tmux configuration
- **Node.js:** Not required for the dotfiles themselves
- **TypeScript:** Not used

## Prerequisites

- Linux with Hyprland
- zsh
- tmux
- Neovim
- Git
- A Nerd Font
- Optional components used by individual configurations:
  - Ghostty
  - Waybar
  - Rofi
  - Wpaperd
  - Hyprlock
  - Spicetify
  - Neofetch
  - Bat

## Getting Started

1. Back up any existing configuration files before installing:

   ```bash
   mkdir -p ~/dotfiles-backup
   cp -r ~/.config/{nvim,waybar,rofi,ghostty,wpaperd,hypr,hyprlock} ~/dotfiles-backup/
   cp ~/.tmux.conf ~/.gitconfig ~/dotfiles-backup/ 2>/dev/null
   ```

2. Clone the repository:

   ```bash
   git clone https://github.com/lawsonguilbeau/dotfiles.git ~/dotfiles
   ```

3. Link or copy the configuration directories you want to use:

   ```bash
   ln -sfn ~/dotfiles/nvim ~/.config/nvim
   ln -sfn ~/dotfiles/waybar ~/.config/waybar
   ln -sfn ~/dotfiles/rofi ~/.config/rofi
   ln -sfn ~/dotfiles/ghostty ~/.config/ghostty
   ln -sfn ~/dotfiles/wpaperd ~/.config/wpaperd
   ln -sfn ~/dotfiles/hypr ~/.config/hypr
   ln -sfn ~/dotfiles/hyprlock ~/.config/hyprlock
   ln -sfn ~/dotfiles/bat ~/.config/bat
   ln -sfn ~/dotfiles/neofetch ~/.config/neofetch
   ln -sfn ~/dotfiles/spicetify ~/.config/spicetify
   ```

4. Link the root-level terminal and Git configurations:

   ```bash
   ln -sfn ~/dotfiles/.tmux.conf ~/.tmux.conf
   ln -sfn ~/dotfiles/.gitconfig ~/.gitconfig
   ```

5. Reload tmux or start a new tmux session:

   ```bash
   tmux source-file ~/.tmux.conf
   ```
