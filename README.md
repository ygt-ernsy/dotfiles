# dotfiles

Personal Hyprland desktop configuration.

## Dependencies

### Core desktop (Hyprland)
- Hyprland **with Lua config support**
- `hyprsplit` — build/load via `hyprpm` (needs `g++`, `make`, `pkg-config`, Hyprland headers, `pixman`, `libdrm`)
- `hypridle`, `hyprlock`, `hyprshot`, `wlopm`
- `waypaper` + a wallpaper backend (`hyprpaper` or `swaybg`)
- `kitty` (default terminal), `foot` (Mango/secondary)
- `dolphin`, `lxqt-policykit-agent`, `qt6ct`, `kvantum` / `kvantummanager`
- `cliphist`, `wl-clipboard` (`wl-paste`, `wl-copy`), `brightnessctl`
- `wireplumber`/PipeWire (`wpctl`), `playerctl`, `pavucontrol`
- `NetworkManager` (`nmtui`), BlueZ/`bluetooth`, `power-profiles-daemon` (`powerprofilesctl`)
- `dbus`, systemd user session, `xdg-desktop-portal-hyprland`, `xdg-desktop-portal-gtk`
- `python3` (Waybar scripts), `jq` (theme script VSCode support)

### Launcher / bar
- `rofi`, `walker`, `elephant`, `waybar`
- Optional: `waybar-module-pacman-updates`

### Shell
- `zsh`, `oh-my-zsh`, `powerlevel10k`, `zsh-autosuggestions`, `zsh-syntax-highlighting`
- `fzf`, `fnm`
- Optional aliases: `yay`, `openconnect`

### tmux
- `tmux`, `tpm`, `tmux-smooth-scroll`
- Create `~/Projects` (used by `tmux-sessionizer`)

### Neovim
- Recent `neovim` (needs `vim.lsp.config`), `git`
- `gcc`/`make` (Treesitter, fzf-native, LuaSnip), `curl`/`wget`, `unzip`, `tar`
- `clang-format`
- `nodejs`/`npm` (for Mason/pyright)
- Java 21 OpenJDK at `/usr/lib/jvm/java-21-openjdk` if using the Java config
- LSPs via Mason: `lua_ls`, `pyright`, `stylua`, `qmlls`

### Fonts / themes
- `JetBrainsMono Nerd Font`, `Symbols Nerd Font Mono`
- GTK themes: `catppuccin-mocha-blue-standard+default`, `Nordic`, `Rosepine-BL-LB-Dark`, `Tokyonight-Dark`, `adw-gtk3-dark`
- Kvantum themes: `catppuccin-mocha-blue`, `Nordic-Darker-Solid`, `rose-pine-iris`, `Kvantum-Tokyo-Night`, `KvLibadwaitaDark`
- Icon theme `Tela-purple-dark`; cursor theme `Bibata-Modern-Classic`
- `glib2` / `gsettings`

### Mango alternative compositor (optional)
- `mangowc`, `grim`, `slurp`, `wl-clip-persist`, `bpytop`

### Misc
- `fastfetch`
- Optional: `spoofdpi` (untracked systemd service), `~/.zshrc.secrets` for API keys
